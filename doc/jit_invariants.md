# JIT コンパイラの不変条件（Invariants）

*monoruby と ZJIT の比較*

---

## Slide 1: タイトル

**JIT コンパイラの不変条件（Invariants）**

*monoruby と ZJIT の比較*

- JIT コンパイラが「安全に最適化コードを実行し続けるための前提条件」
- 前提が崩れた瞬間に何が起きるか
- monoruby と CRuby/ZJIT の設計比較

---

## Slide 2: JIT 不変条件とは

**JIT コンパイラは「現時点の世界」を仮定してコードを生成する**

```ruby
# JIT がコンパイルした時点での仮定
def add(a, b)
  a + b        # a, b は Integer → addq rax, rsi  (1命令)
end
```

JIT が生成するのは**その仮定が成り立つ間だけ有効なコード**

---

**不変条件（Invariant）= 「このコードを実行し続けてよい前提」**

| 前提 | 崩れる例 |
|------|---------|
| `a` は Integer | `a` に String が渡される |
| `Integer#+` は再定義されていない | `class Integer; def +(x); "!" end; end` |
| メソッド解決結果が変わっていない | モジュール include でメソッドが変わる |
| 定数値が変わっていない | `MAX = 100` を再代入 |

**→ 前提が崩れたとき、JIT はどう検知し、どう対処するか？**

---

## Slide 3: monoruby の不変条件一覧

**8種類の不変条件**

| # | 不変条件 | 何を守るか |
|---|---------|----------|
| 1 | `GuardClass` | レシーバの型（Integer/Float/nil/…） |
| 2 | `GuardClassVersion` | メソッド解決結果（クラス変更の検知） |
| 3 | `CheckBOP` | 基本演算子の再定義がないこと |
| 4 | `GuardConstVersion` | インライン化した定数の値 |
| 5 | `GuardConstBaseClass` | 定数参照の基底クラス |
| 6 | `GuardArrayTy` | Array オブジェクトの型 |
| 7 | `GuardCapture` | ループ変数がヒープキャプチャされていないこと |
| 8 | `GuardFrozen` | オブジェクトが frozen でないこと |

**チェックのタイミング（3層）**

```
コンパイル時  →  メソッドエントリ時  →  JITコード実行中（ランタイムガード）
```

---

## Slide 4: GuardClass — 型ガード

**レシーバの型を Value のタグビットで直接検査**

```
Value の下位 3 bit でディスパッチ:
  ???????1  → Fixnum   (bit 0 = 1)
  ??????10  → Flonum   (bits 1:0 = 10)
  ??????00  → ヒープオブジェクト (RValue*)
  その他    → nil/true/false/Symbol
```

**生成される x86-64 ガードコード** (`guard.rs`):

```asm
; Integer ガードの例
testq rdi, 0x1          ; bit 0 チェック
jz    deopt_label       ; 0 なら Integer でない → deopt
```

**違反時の対処**: `recompile_and_deopt`

```
カウンタをデクリメント → 0 になったら再コンパイル → インタープリタへ deopt
```

- カウント: `COUNT_DEOPT_RECOMPILE = 10`
- 10回 deopt するまでは再コンパイルしない（頻度の低い型変化に過反応しない）

---

## Slide 5: GuardClassVersion — メソッド解決ガード

**クラス定義の変更（メソッド追加・include 等）を検知**

```rust
// 全クラス変更を一つのグローバルカウンタで追跡
class_version: u32   // クラス定義のたびにインクリメント
```

**生成されるガードコード:**

```asm
; JITコード内の埋め込みチェック
cmpl [rip + cached_version], (current_class_version)
jne  recompile_label
```

**違反時の対処 — 2段階リカバリ:**

```
class_version 変化を検知
        ↓
update_inline_cache() を呼ぶ
  → キャッシュ内の全 (レシーバクラス, メソッド名) → FuncId を再解決
        ↓
  FuncId 変化なし?          FuncId 変わった?
        ↓                         ↓
  バージョン番号だけ更新    JITコードを無効化 → 再コンパイル
  (JITコードはそのまま継続)
```

- **コスト最小化**: 単なるモジュール include でメソッドが変わらないケースは再コンパイル不要

---

## Slide 6: CheckBOP — 基本演算子再定義ガード

**BOP (Basic OPeration) = Integer#+, String#==, Array#[] 等の組み込み演算**

JIT は BOP を**メソッド呼び出しなしの機械語**に最適化する:

```ruby
a + b   # Integer#+
```

```asm
; JIT が生成するコード（メソッド呼び出しゼロ）
subb  rax, 1          ; Fixnum タグを除去
addq  rax, rsi        ; 直接加算
jo    overflow_label  ; オーバーフロー確認
```

**問題**: `Integer#+` を再定義したとき既存の JIT コードは間違った結果を返す！

```ruby
class Integer
  def +(other) = "patched!"   # BOP 再定義
end

add(1, 2)  # JIT コードは "3" を返す → 本来 "patched!" であるべき
```

**対処: 即時退避（Immediate Eviction）**

```
BOP 再定義 → set_bop_redefine()
    ↓
bop_redefined_flags = !0  (全 BOP フラグ立て)
    ↓
immediate_eviction(cfp)  ← コールスタックを走査
    ↓
実行中の全 JIT フレームのリターンアドレスを deopt に書き換え
    ↓
JITコードを無効化 → 以後はインタープリタで実行
```

---

## Slide 7: BOP 再定義が危険な理由（具体例）

**通常の最適化なしコード（インタープリタ）:**

```ruby
1 + 2
# → Integer#+ のメソッドルックアップ
#   → 現時点の実装を呼び出す
#   → 再定義後は "patched!" を返す ✓
```

**JIT 最適化コード:**

```asm
; コンパイル時: Integer#+ = 「普通の足し算」と決め打ち
subb  rax, 1      ; Fixnum tag removal
addq  rax, rsi    ; raw ADD instruction
```

```ruby
# BOP 再定義後にこの JIT コードが実行されると:
1 + 2  # → addq 実行 → 3  (誤り！"patched!" であるべき)
```

**なぜ型ガードでは防げないか:**

```
GuardClass: 「a は Integer か？」 → ✓ Integer のまま
GuardClassVersion: 「クラスのバージョンは？」 → ✓ 変わった（検知できる）
```

ただし GuardClassVersion はチェックに到達する前に `addq` を実行してしまうフレームが
**コールスタック上に残っている** ため、BOP のみ「即時退避」が必要。

---

## Slide 8: GuardConstVersion / GuardConstBaseClass

**定数のインライン化**

```ruby
MAX = 1000

def check(x)
  x < MAX   # MAX = 1000 をインライン化
end
```

JIT は定数値を直接 JIT コードに埋め込む:

```asm
cmpq rax, 1000    ; MAX の値をハードコード
```

**GuardConstVersion** — グローバル定数バージョンカウンタ

```rust
const_version: u32   // 定数代入のたびにインクリメント
```

```asm
cmpl [rip + cached_const_version], (current_const_version)
jne  deopt_label
```

**GuardConstBaseClass** — 定数の参照元クラスが変わっていないか

```ruby
module M
  LIMIT = 100
end

class A
  include M
  def foo = LIMIT   # A::LIMIT → M::LIMIT の解決結果をキャッシュ
end
```

モジュールの include/prepend でルックアップチェーンが変わったとき検知。

---

## Slide 9: その他の不変条件

**GuardArrayTy** — Array 内部表現ガード

```ruby
arr[0]   # Array の内部型（shared/embed/等）が変わっていないか確認
```

特殊な Array 状態（frozen, shared buffer 等）への最適化を保護。

---

**GuardCapture** — ループ変数ヒープキャプチャガード

```ruby
i = 0
loop { i += 1 }   # ループ JIT: i がヒープキャプチャされていないことを確認
```

ループ JIT はローカル変数がスタック上にあることを前提に最適化。
`Proc` や `lambda` がローカル変数を捕捉するとヒープに移動 → ガード失敗。

---

**GuardFrozen** — Frozen ガード

```ruby
str = "hello"
str << " world"   # str が frozen でないことを確認
```

```asm
testl [rdi + frozen_offset], FROZEN_FLAG
jnz   deopt_label
```

---

## Slide 10: チェックのタイミング

```
┌─────────────────────────────────────────────────────────────┐
│  Layer 1: コンパイル時                                        │
│    - BOP フラグ確認 (bop_redefined_flags)                    │
│    - すでに BOP 再定義済みなら最適化コードを生成しない          │
└─────────────────────────────────────────────────────────────┘
                         ↓
┌─────────────────────────────────────────────────────────────┐
│  Layer 2: メソッドエントリ時（クラスガードスタブ）               │
│    - self のクラスチェック                                     │
│    - クラスが一致 → JIT コードへジャンプ                       │
│    - クラスが不一致 → コンパイル&パッチスタブへ                 │
└─────────────────────────────────────────────────────────────┘
                         ↓
┌─────────────────────────────────────────────────────────────┐
│  Layer 3: JIT コード実行中（ランタイムガード）                  │
│                                                              │
│  GuardClass         → 各命令の直前                           │
│  GuardClassVersion  → メソッド呼び出し前                      │
│  CheckBOP           → BOP を使う命令の直前                   │
│  GuardConstVersion  → 定数参照の直前                         │
│  GuardFrozen        → 破壊的操作の直前                       │
└─────────────────────────────────────────────────────────────┘
```

---

## Slide 11: 違反への対処メカニズム

**4種類の対処方法**

**① deopt（脱最適化）**

```
ガード失敗 → カウンタ確認 → インタープリタへフォールバック
```

対象: GuardClass, GuardArrayTy, GuardCapture, GuardFrozen

**② recompile + deopt**

```
ガード失敗 → カウンタが 0 になったら再コンパイル → deopt
```

対象: GuardClassVersion (FuncId 変化あり), GuardConstVersion

**③ バージョン更新のみ（軽量リカバリ）**

```
class_version 変化 → FuncId を再検証 → 同じなら version ラベルだけ更新
```

対象: GuardClassVersion (FuncId 変化なし) — 再コンパイル不要

**④ 即時退避（Immediate Eviction）**

```
BOP 再定義 → 実行中の全 JIT フレームを即座に deopt
→ JIT コード無効化 → 以後インタープリタで実行
```

対象: CheckBOP — 正確性のため即時対応が必須

---

## Slide 12: ZJIT の不変条件管理

**ZJIT の特徴: CME（Callable Method Entry）単位の追跡**

```rust
// zjit/src/invariants.rs
struct Invariants {
    cme_to_patch_points: HashMap<*const rb_callable_method_entry_t,
                                 HashSet<PatchPoint>>,
    ...
}
```

**コンパイル時: NOP スレッドを埋め込む**

```
JIT コード生成時:
  PatchPoint IR → pad_patch_point() → NOP × N バイト (sled)
                                    + pos_marker() でアドレス記録
                                    + track_cme_assumption() でマッピング登録
```

**メソッド再定義時: NOP → JMP に書き換え**

```
rb_add_method()
    → vm_cme_invalidate()
        → rb_zjit_cme_invalidate(cme)
            → HashMap でその CME の全 PatchPoint を検索
                → patch_point_ptr に jmp side_exit を書き込む
```

**実行時オーバーヘッド: ゼロ**（通常は NOP を実行するだけ）

---

## Slide 13: 無効化の粒度比較

**monoruby: グローバルカウンタ方式**

```
クラス変更 → class_version++ (グローバル)
                ↓
         全メソッド呼び出しサイトで version チェック
                ↓
         変化なし → version ラベル更新（継続）
         変化あり → 再コンパイル
```

- 利点: シンプル、実装が小さい
- 欠点: 無関係なクラス変更でも全サイトが再検証

---

**ZJIT: 変更された CME のみを無効化**

```
クラス変更 → 変更された CME を特定
                ↓
         その CME を参照する PatchPoint だけを書き換え
         (NOP → JMP side_exit)
```

- 利点: 影響範囲が精密（O(該当CMEの参照数)）
- 欠点: コンパイル時の追跡コスト、実装の複雑さ
- 定義時コスト: O(subclasses) — サブクラスのキャッシュ無効化

---

**共通点**: どちらも「実行時に正しい値を毎回調べる」のではなく、「変化した瞬間に通知を受け取る」プッシュ型

---

## Slide 14: CRuby の BOP 管理（比較）

**monoruby: 単一フラグ（全 BOP 一括）**

```rust
bop_redefined_flags: u64   // ANY BOP 再定義で !0 にセット
```

→ 例: `Integer#+` 再定義 → `Float#+` まで保護が外れる

---

**CRuby: 2次元ビットマスク（BOP × クラス）**

```c
// internal/basic_operators.h
short ruby_vm_redefined_flag[BOP_LAST_];

#define BASIC_OP_UNREDEFINED_P(op, klass) \
    (LIKELY((ruby_vm_redefined_flag[(op)] & (klass)) == 0))
```

```c
// 例: Integer#+ だけが再定義されても Float#+ には影響しない
ruby_vm_redefined_flag[BOP_PLUS] |= INTEGER_REDEFINED_OP_FLAG;
// → BASIC_OP_UNREDEFINED_P(BOP_PLUS, FLOAT_REDEFINED_OP_FLAG) は true のまま
```

| | monoruby | CRuby |
|--|---------|-------|
| BOP フラグの粒度 | 全 BOP 共通 1 bit | BOP × クラス 2D |
| `Integer#+` 再定義 | 全 BOP 最適化停止 | `Integer#+` のみ停止 |
| 実装の複雑さ | シンプル | やや複雑 |

---

## Slide 15: CRuby のハッシュ・等値比較最適化

**2層最適化**

**Layer 1: バイトコード最適化 (`opt_eq`)**

```c
// vm_insnhelper.c
VALUE opt_equality_specialized(...) {
    if (EQ_UNREDEFINED_P) {
        // BOP 再定義なし → クラス別高速パスへ
        if (FIXNUM_2_P(recv, obj))   return rb_fix_equal(recv, obj);
        if (FLONUM_2_P(recv, obj))   return DBL2NUM(RFLOAT_VALUE(recv) == ...);
        if (SYMBOL_P(recv) && SYMBOL_P(obj)) return recv == obj ? Qtrue : Qfalse;
    }
    // BOP 再定義あり → 通常ディスパッチ
}
```

**Layer 2: C 内部ハッシュ (`any_hash`)**

```c
static st_index_t any_hash(VALUE a, ...) {
    switch (TYPE(a)) {
    case T_FIXNUM:  ...  // BOP チェックなし、直接 C 計算
    case T_FLOAT:   ...
    case T_SYMBOL:  ...
    case T_STRING:  ...
    default:             // T_ARRAY, T_HASH, カスタムオブジェクト
        return obj_any_hash(a);  // → Ruby #hash メソッドディスパッチ
    }
}
```

**Array のハッシュ計算:**

```c
// 要素ごとに rb_hash() 再帰呼び出し
// プリミティブ → C 高速パス / カスタムオブジェクト → Ruby ディスパッチ
for (i=0; i<len; i++) {
    n = rb_hash(elements[i]);     // 再帰
    len = RARRAY_LEN(ary);        // 再読み込み（#hash が配列を変更しうる）
}
```

---

## Slide 16: まとめ

**不変条件の種類と対処**

| 不変条件 | タイミング | 対処 |
|---------|-----------|------|
| GuardClass | 実行中 | deopt → 再コンパイル |
| GuardClassVersion | 実行中 | version 再検証 → 必要なら再コンパイル |
| CheckBOP | 実行中 + 定義時 | **即時退避** |
| GuardConstVersion | 実行中 | deopt → 再コンパイル |
| GuardFrozen 等 | 実行中 | deopt |

**設計哲学の比較**

| | monoruby | ZJIT (CRuby) |
|--|---------|--------------|
| 無効化の粒度 | グローバルカウンタ | CME 単位（精密） |
| BOP 粒度 | 全 BOP 一括 | BOP × クラス 2D |
| 実行時オーバーヘッド | カウンタ比較 | NOP（ゼロに近い） |
| 実装の複雑さ | シンプル | 複雑（追跡構造が大きい） |
| 強み | 小さなコードベース | 大規模な多態コードで有利 |
