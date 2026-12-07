---
title: "C++で定理証明支援系を学ぶ"
emoji: "🧩"
type: "tech" # tech: 技術記事 / idea: アイデア
topics: [cpp, lean]
published: true
---

> この記事は、Claudeと相談しながら書きました。特に付録は、Claudeが書いたままの部分が大きいです。

最近になって、AIがLeanという証明支援系プログラムでリーマン予想を含めた数学の難問をいくつも解決していると聞いて[^rh]、慣れているC++で型証明システムとは何かを自習。

[^rh]: 2026年11月に、Claudeを使って見つけたリーマン予想の証明が、Leanの検査を通ったと報じられた。

命題論理の「ならば」「かつ」「または」「否定」を順にC++の型で書いていく。途中で、証明と認めるためのルールと、公理とは何かにも触れる。最後に、C++では書けないものを示して、Leanがそれをどう扱うかを見る。付録には、直観主義論理の規則と公理、有名な論理法則の証明集、そして、この対応がなぜこうもきれいに成り立つのかという話を置いた。

コードはC++20で、ヘッダは`<functional>`、`<utility>`、`<variant>`、`<cstdlib>`を使う。

## 型は命題、値はその証明

型証明では、型が命題で、その型の値（インスタンス）がその命題の証明である。値が作れれば、その命題は証明できたことになる。逆に、値を作れないのであれば証明できていない。この対応には、カリー＝ハワード対応という名前がついている。

```cpp
struct P {...};  // 命題

P p = ...;       // 右辺で証明を組み立てる。できた値pが、命題Pの証明
```

値の中身には興味がない。知りたいのは、その型の値が作れるかどうかだけである。

だから、証明が正しいかどうかは、プログラムを実行しなくても分かる。型が合っていてコンパイルが通れば、その証明は正しい。証明の検査とは、型検査のことである。

### ルール

C++では、例外を投げれば、どんな型の値でも「返す」関数が書けてしまう。

```cpp
template <class P>
P cheat() { throw 0; }  // どんな命題でも「証明」できてしまう
```

無限ループやキャストでも同じことができる。これでは何も証明したことにならないので、この記事では、次の3つを守ったものだけを証明と認めることにする。

- 値は、その型のコンストラクタを通して作る。キャストのような抜け道を使わない。
- 関数は、どんな引数を渡されても、必ず値を返して終わる。例外、無限ループ、未定義動作がない。
- 後で使う`std::function`は、空のまま作らない。必ず、呼べる関数を入れて作る[^empty-function]。

[^empty-function]: 空の`std::function`は、コンストラクタで作れて、呼ばなければ例外も出ない。これを許すと、後で出てくる排中律`Or<P, Not<P>>`が、右側に空の`Not<P>`を入れるだけで「証明」できてしまう。

## PならばQ

`P⇒Q`という命題は、命題Pの証明を与えたら、命題Qの証明が得られるということである。つまり`P⇒Q`の証明とは、Pの値を受け取ってQの値を返す関数である。

```cpp
template <class X, class Y>
using Implies = std::function<Y(X)>;  // X⇒Yという命題
```

`Implies<P, Q>`は命題なので、ただの型であって、中身の処理を持たない。関数の本体を書くのは、個々の証明の側である。

### 作り方

`P⇒Q`の証明を作るには、Pの値を受け取ってQの値を返す関数を書く。関数でも、ラムダ式でも、関数オブジェクト（ファンクタ）でもよい。仮定に名前をつけて関数を作ることを、ラムダ計算の言葉でλ抽象という。C++のラムダ式という名前も、同じラムダ計算から来ている。

```cpp
// P ⊢ Q
Q p_then_q(P p) {...}                  // Pの証明を受け取って、Qの証明を返す関数

// ⊢ P⇒Q
Implies<P, Q> p_implies_q = p_then_q;  // その関数は、P⇒Qの証明である
```

コメントの`⊢`は、左が仮定で、右が結論である。`P ⊢ Q`は「Pを仮定すれば、Qが導ける」と読む。関数`p_then_q`は、引数が仮定で、戻り値の型が結論である。だから`P ⊢ Q`を示している。

その関数を`Implies<P, Q>`型の変数に入れると、`P⇒Q`という命題の証明になる。こちらは何も仮定していないので、`⊢ P⇒Q`と書く。

関数が書ければ、それを値として置くだけで、`P⇒Q`の証明になる。逆に、`P⇒Q`の証明があれば、Pの証明を渡してQの証明を得られる。これは後の「使い方」で見る。つまり`P ⊢ Q`と`⊢ P⇒Q`は、互いに行き来できる。この記事では、2つを同じものとして扱う[^turnstile]。

[^turnstile]: 仮定を`⊢`の左に置くか、結論の側の「ならば」に移すかの違いである。左から右へ移すのは、「ならば」の作り方そのものである。ヒルベルト流という別の流儀では、これは証明すべき定理になり、演繹定理と呼ばれる。付録Aで、もう一度整理する。

例えば`P⇒P`は、もらった証明をそのまま返せば証明できる。2つの形で書いてみる。

```cpp
// P ⊢ P
template <class P>
P identity_function(P p) {       // 関数として書いた、P⇒Pの証明
  return p;                      // Pの証明をもらったら、それをそのまま返す
}

// ⊢ P⇒P
template <class P>
Implies<P, P> identity() {
  return [](P p) { return p; };  // ラムダ式として書いた、P⇒Pの証明
}
```

関数として書くと、仮定を引数として受け取るので、短く書ける。ラムダ式として書くと、証明を`Implies`型の値として受け渡しできる。「ならば」が別の定理の仮定や結論に現れるときに使う。

以降の関数にも、何を証明するのかを、同じ記号でコメントに書く。

`template <class P>`は「任意の命題Pについて」と読む。以降、定理はこのように関数テンプレートとして書く。

論理学では、証明を証明図という図に書く。上の2つの証明は、次のようになる。左が`identity_function`で、右が`identity`である。

$$
\genfrac{}{}{0pt}{0}{}{P} \qquad\qquad \dfrac{[P]^{1}}{P \Rightarrow P}\,{\scriptsize {\Rightarrow}\text{導入}\,(1)}
$$

証明図は、上から下へ読む。横線の上にあるものから、下のものが得られる。線の右には、使った規則の名前を書く。「ならば」の作り方を、論理学では⇒導入という。

左の図には、線がない。仮定のPが、そのまま結論である。右の図の`[P]`は、一時的に置いた仮定である。右肩の番号は、同じ番号の規則がその仮定を解消する、という印である。解消された仮定は、もう仮定ではない。だから右の図は、何も仮定せずに`P⇒P`を示している。C++では、ラムダ式の引数`P p`が`[P]`にあたる。

以降の規則と証明にも、コードの後に証明図を添える。

### 検査のしかた

一つ注意がある。C++のテンプレートは、使われて初めて本体が型検査される。定義を書いただけでは、間違った証明でもコンパイルが通ってしまう。

```cpp
// ⊢ P⇒Q
template <class P, class Q>
Implies<P, Q> wrong() {
  return [](P p) { return p; };  // 間違い。これだけではエラーにならない
}
```

そこで、中身のない別々の型を命題の代わりに入れて、一度使ってみる。

```cpp
struct A {};
struct B {};

Implies<A, A> proof = identity<A>();          // identity<A>()は、A⇒Aの証明である
Implies<A, A> proof2 = identity_function<A>;  // 関数の名前も、A⇒Aの証明として渡せる
// Implies<A, B> ng = wrong<A, B>();          // コンパイルエラー: 証明になっていない
```

これで確かめたのは、PがAの場合だけである。「任意のPについて」の部分は、C++のコンパイラは検査してくれない。

ただ、証明の本体は命題の中身に触れず、値を受け渡すだけである。だから中身のない型で通れば、どんな命題でも通るはずである[^same-type]。これはコンパイラの保証ではなく、読む側の納得である。以降の定理も同じやり方で確かめられる。この弱点には、最後にもう一度戻る。

[^same-type]: 厳密には例外がある。C++には、2つの命題に同じ型を入れたときだけエラーになる書き方がある。後で出てくる`Or`に、その例がある。確かめるときは、同じ型を入れた場合も試すとよい。

### 使い方

`P⇒Q`の証明を使うには、関数として呼び出す。これがモーダスポネンスである。

```cpp
// P⇒Q, P ⊢ Q
template <class P, class Q>
Q modus_ponens(Implies<P, Q> p_implies_q, P p) {
                         // もしP⇒Qの証明があって、Pの証明もあるなら、
  Q q = p_implies_q(p);  // Qの証明を得られる。
  return q;              // 従って、Implies型は確かに⇒（ならば）を意味する。
}
```

$$
\dfrac{P \Rightarrow Q \quad P}{Q}\,{\scriptsize {\Rightarrow}\text{除去}}
$$

「ならば」の使い方を、⇒除去という。関数を1回呼ぶことが、線1本にあたる。

この`modus_ponens`も、関数として書いた証明である。2つの引数が仮定で、戻り値の型Qが結論である。

### 定理：三段論法

`P⇒Q`と`Q⇒R`から、`P⇒R`が得られる[^syllogism]。

[^syllogism]: 正確には、仮言三段論法という。「ならば」の推移律である。

```cpp
// P⇒Q, Q⇒R ⊢ P⇒R
template <class P, class Q, class R>
Implies<P, R> syllogism(Implies<P, Q> p_implies_q, Implies<Q, R> q_implies_r) {
  return [=](P p) {        // Pの証明をもらったら、
    Q q = p_implies_q(p);  // Qの証明を得て、
    R r = q_implies_r(q);  // そこからRの証明を得る。
    return r;
  };
}
```

$$
\dfrac{\dfrac{\genfrac{}{}{0pt}{0}{}{Q \Rightarrow R} \quad \dfrac{P \Rightarrow Q \quad [P]^{1}}{Q}\,{\scriptsize {\Rightarrow}\text{除去}}}{R}\,{\scriptsize {\Rightarrow}\text{除去}}}{P \Rightarrow R}\,{\scriptsize {\Rightarrow}\text{導入}\,(1)}
$$

いちばん上に並ぶ命題のうち、`[ ]`のついていない`P⇒Q`と`Q⇒R`が、関数の引数である。

`[=]`は、外側の変数をラムダ式の中でも使うための、キャプチャである。証明としては、「先に受け取った仮定は、後から仮定を足しても、そのまま使える」という意味である。ここでは、先に受け取った`p_implies_q`と`q_implies_r`を、Pを仮定した後でも使っている。

## PかつQ

`P∧Q`という命題は、命題Pと命題Qの両方の証明をもって証明と見なされる。また、`P∧Q`が証明されているのであれば、Pの証明もQの証明も得られる。C++では、`std::pair`がまさにこれに対応する。

```cpp
template <class X, class Y>
using And = std::pair<X, Y>;  // X∧Yという命題
```

作り方は、両方の証明を渡すことである。使い方は、`first`か`second`を取り出すことである。

```cpp
// P, Q ⊢ P∧Q
template <class P, class Q>
And<P, Q> and_intro(P p, Q q) {
                           // もしPとQの証明が両方あるなら、
  return And<P, Q>{p, q};  // P∧Qである。
}

// P∧Q ⊢ P
template <class P, class Q>
P and_left(And<P, Q> p_and_q) {
                           // 逆にP∧Qの証明があるなら、
  return p_and_q.first;    // Pの証明が得られる。Qも同様。
}
```

$$
\dfrac{P \quad Q}{P \land Q}\,{\scriptsize {\land}\text{導入}} \qquad\qquad \dfrac{P \land Q}{P}\,{\scriptsize {\land}\text{除去}} \qquad\qquad \dfrac{P \land Q}{Q}\,{\scriptsize {\land}\text{除去}}
$$

左が∧導入で、残りの2つが∧除去である。

### 定理：かつの交換

`P∧Q ⊢ Q∧P`である。

```cpp
// P∧Q ⊢ Q∧P
template <class P, class Q>
And<Q, P> and_comm(And<P, Q> p_and_q) {
  P p = p_and_q.first;     // P∧Qの証明から、Pの証明と
  Q q = p_and_q.second;    // Qの証明を取り出して、
  return And<Q, P>{q, p};  // 逆の順に組み直す。
}
```

$$
\dfrac{\dfrac{P \land Q}{Q}\,{\scriptsize {\land}\text{除去}} \quad \dfrac{P \land Q}{P}\,{\scriptsize {\land}\text{除去}}}{Q \land P}\,{\scriptsize {\land}\text{導入}}
$$

### 同値

同値`P⇔Q`は、「`P⇒Q`かつ`Q⇒P`」のことである。新しい型は要らない。両方向の関数の組として、別名で書ける。

```cpp
template <class X, class Y>
using Iff = And<Implies<X, Y>, Implies<Y, X>>;  // X⇔Yという命題
```

作るには、両方向の証明を1つずつ渡す。使うには、`first`か`second`を取り出して呼ぶ。例えば`P∧Q⇔Q∧P`は、`and_comm`を両方向に使えば証明できる[^precedence]。

[^precedence]: `(P∧Q)⇔(Q∧P)`のことである。式の記号は、`¬`、`∧`と`∨`、`⇒`、`⇔`の順に強く結びつく。`⊢`と`,`は、どれよりも弱い。`∨`と`¬`は、この後で出てくる。

```cpp
// ⊢ P∧Q⇔Q∧P
template <class P, class Q>
Iff<And<P, Q>, And<Q, P>> and_comm_iff() {
  return {and_comm<P, Q>, and_comm<Q, P>};  // 行きの証明と、帰りの証明
}
```

$$
\dfrac{\dfrac{\dfrac{\dfrac{[P \land Q]^{1}}{Q \land P}\,{\scriptsize \texttt{and\_comm}}}{P \land Q \Rightarrow Q \land P}\,{\scriptsize {\Rightarrow}\text{導入}\,(1)} \quad \dfrac{\dfrac{[Q \land P]^{2}}{P \land Q}\,{\scriptsize \texttt{and\_comm}}}{Q \land P \Rightarrow P \land Q}\,{\scriptsize {\Rightarrow}\text{導入}\,(2)}}{(P \land Q \Rightarrow Q \land P) \land (Q \land P \Rightarrow P \land Q)}\,{\scriptsize {\land}\text{導入}}}{P \land Q \Leftrightarrow Q \land P}\,{\scriptsize \text{定義}}
$$

すでに証明した定理は、規則と同じように使える。線の右には、その関数の名前を書く。いちばん下の「定義」の線は、規則ではない。`⇔`を、その定義で書き換えただけである。

## PまたはQ

`P∨Q`という命題は、命題Pもしくは命題Qの、どちらか片方の証明をもって証明と見なされる。C++では、`std::variant`が対応する。

```cpp
template <class X, class Y>
using Or = std::variant<X, Y>;  // X∨Yという命題
```

作り方は2通りある。左に入れるか、右に入れるかである[^in-place]。

[^in-place]: 単に`Or<P, Q>{p}`と書かずに`std::in_place_index`で場所を指定するのは、PとQが同じ型のとき、どちらに入れるのかが決まらず、エラーになるからである。

```cpp
// P ⊢ P∨Q
template <class P, class Q>
Or<P, Q> or_left(P p) {
  return Or<P, Q>{std::in_place_index<0>, p};  // Pの証明があるなら、P∨Qである
}

// Q ⊢ P∨Q
template <class P, class Q>
Or<P, Q> or_right(Q q) {
  return Or<P, Q>{std::in_place_index<1>, q};  // Qの証明があるなら、P∨Qである
}
```

$$
\dfrac{P}{P \lor Q}\,{\scriptsize {\lor}\text{導入}} \qquad\qquad \dfrac{Q}{P \lor Q}\,{\scriptsize {\lor}\text{導入}}
$$

どちらも、∨導入である。

使い方は、「かつ」より少し難しい。`P∨Q`の証明があっても、PとQのどちらの証明が入っているかは分からない。だから、どちらの場合でも同じ結論Rが出ることを示す必要がある。これが場合分けである。

```cpp
// P∨Q, P⇒R, Q⇒R ⊢ R
template <class P, class Q, class R>
R or_elim(Or<P, Q> p_or_q, Implies<P, R> p_implies_r, Implies<Q, R> q_implies_r) {
  if (p_or_q.index() == 0) {
    return p_implies_r(std::get<0>(p_or_q));  // Pの場合
  } else {
    return q_implies_r(std::get<1>(p_or_q));  // Qの場合
  }
}
```

`index()`を確かめてから取り出しているので、`std::get`が例外を投げることはない。

$$
\dfrac{\genfrac{}{}{0pt}{0}{}{P \lor Q} \quad \dfrac{P \Rightarrow R \quad [P]^{1}}{R}\,{\scriptsize {\Rightarrow}\text{除去}} \quad \dfrac{Q \Rightarrow R \quad [Q]^{2}}{R}\,{\scriptsize {\Rightarrow}\text{除去}}}{R}\,{\scriptsize {\lor}\text{除去}\,(1, 2)}
$$

「または」の使い方を、∨除去という。∨除去は、場合ごとの仮定`[P]`と`[Q]`を、自分で解消する。C++では、`if`の中でだけ使う`std::get<0>(p_or_q)`が、`[P]`にあたる。

`or_elim`は、この規則を関数にしたものである。関数は、仮定つきの証明をそのまま受け取れない。そこで、場合ごとの証明を、`P⇒R`と`Q⇒R`の形で受け取る。

### 定理：またはの交換

`P∨Q ⊢ Q∨P`である。

「かつの交換」では、`first`と`second`で中身を取り出して、逆の順に組み直した。「または」では、同じことができない。PとQのどちらが入っているか分からないので、取り出せないからである。使えるのは`or_elim`だけである。

`or_elim`を使うには、3つのことを決める。

1. `or_elim`が導く結論Rを何にするか。証明したい命題にすればよい。ここでは`Q∨P`である。この時点で、`or_elim`の第2、第3引数に渡すべき型は、`Implies<P, Or<Q, P>>`と`Implies<Q, Or<Q, P>>`となることが決まる。
2. 第2引数 `Implies<P, R>`: Pの場合に、Rをどう作るか。ここでは`P⇒Q∨P`であり、`or_right`で示せる。
3. 第3引数 `Implies<Q, R>`: Qの場合に、Rをどう作るか。ここでは`Q⇒Q∨P`であり、`or_left`で示せる。

```cpp
// P∨Q ⊢ Q∨P
template <class P, class Q>
Or<Q, P> or_comm(Or<P, Q> p_or_q) {
  return or_elim<P, Q, Or<Q, P>>(  // 結論RはQ∨Pとする。
    p_or_q,
    or_right<Q, P>,                // Pの場合: Q∨Pの右に入れる（P⇒Q∨Pの証明）
    or_left<Q, P>);                // Qの場合: Q∨Pの左に入れる（Q⇒Q∨Pの証明）
}
```

$$
\dfrac{\genfrac{}{}{0pt}{0}{}{P \lor Q} \quad \dfrac{[P]^{1}}{Q \lor P}\,{\scriptsize {\lor}\text{導入}} \quad \dfrac{[Q]^{2}}{Q \lor P}\,{\scriptsize {\lor}\text{導入}}}{Q \lor P}\,{\scriptsize {\lor}\text{除去}\,(1, 2)}
$$

`or_elim`の呼び出しは、∨除去の線1本として書いた。場合ごとに渡した関数の引数が、`[P]`と`[Q]`にあたる。以降の証明図でも、`or_elim`はこう書く。

`or_right<Q, P>`の代わりに、`[](P p) { return or_right<Q, P>(p); }`と書いても同じである。ちょうど合う定理がすでにあるときは、その関数をそのまま渡せばよい。ないときは、ラムダ式を書いて、その場で証明する。この後の証明には、そういうラムダ式が何度も出てくる。

「または」を使う証明は、いつもこの形になる。結論を決めて、場合ごとの関数を渡す。

## 真と偽

### 真

仮に、何も渡さずにその型の値を作れるのであれば、その命題は常に真である。その一番単純なものが真（⊤）である。

```cpp
struct True {};

True trivial{};  // 何も仮定せずに証明できる
```

$$
\dfrac{}{\top}\,{\scriptsize {\top}\text{導入}}
$$

線の上には何もない。何も要らないからである。

使い方はない。`True`の証明を持っていても、そこから得られるものは何もない。

`True`は命題の一つであって、「真である」という性質そのものではない。命題が真であるとは、その型の値を作れることだった。その意味では`And<True, True>`も真である。`True`は、真である命題のうち、いちばん単純な代表である。

### 偽

偽（⊥）はその逆で、どうやっても値を作れない型である。矛盾ともいう。

```cpp
struct False {
  False() = delete;
};

// False f{};  // コンパイルエラー: 値を作れない
```

C++17までは`False{}`が集成体初期化として通ってしまうので、C++20以降が必要である。

作り方はない。そのかわり、使い方が強い。矛盾からは、どんな命題も証明できる。

```cpp
// ⊥ ⊢ P
template <class P>
P absurd(False) {
  std::abort();  // ここには決して到達しない
}
```

$$
\dfrac{\bot}{P}\,{\scriptsize {\bot}\text{除去}}
$$

値を返さないので、ルールを破っているように見える。しかしルールは、「どんな引数を渡されても、値を返して終わる」ということだった。`absurd`に渡せる引数は1つもない。だから破りようがない。本体に何を書いても同じである[^zero-cases]。

[^zero-cases]: 論理学では、これを場合分けの一種と見る。`Or<P, Q>`の値の作り方は2通りなので、使うときは関数を2つ渡した。`False`の値の作り方は0通りなので、渡す関数は0個でよい。C++には、この「0個の場合分け」を書く構文がない。

ただし、それを確かめたのは型検査ではなく、いまの理屈である。コンパイラは、どんな関数の本体に`std::abort()`と書いても通してしまう。ここは、C++での対応が一番苦しいところである。

## 否定

`¬P`という命題は、Pが真だとすると矛盾する、ということである。つまり`P⇒⊥`の別名である。

```cpp
template <class X>
using Not = Implies<X, False>;  // ¬Xという命題
```

新しい型は作っていない。作り方も使い方も、「ならば」と同じである。

### 定理：矛盾律

Pと`¬P`が両方成り立つことはない。つまり`P∧¬P ⊢ ⊥`である。`¬(P∧¬P)`と書いても同じである。

```cpp
// P∧¬P ⊢ ⊥
template <class P>
False non_contradiction(And<P, Not<P>> h) {
  P p = h.first;            // もしPの証明と
  Not<P> not_p = h.second;  // ¬Pの証明が両方あるなら、
  return not_p(p);          // 矛盾が得られる。
}
```

$$
\dfrac{\dfrac{\dfrac{P \land \lnot P}{\lnot P}\,{\scriptsize {\land}\text{除去}}}{P \Rightarrow \bot}\,{\scriptsize \text{定義}} \quad \dfrac{P \land \lnot P}{P}\,{\scriptsize {\land}\text{除去}}}{\bot}\,{\scriptsize {\Rightarrow}\text{除去}}
$$

`¬P`は、`P⇒⊥`の別名だった。図では、「定義」の線で`P⇒⊥`に書き換えてから、⇒除去を使う。C++では、この書き換えに何も書かなくてよい。

戻り値が`False`の関数なので、これは引数の否定の証明である。

Pと`¬P`の証明が両方あれば、`absurd`と合わせて、どんな命題Qも証明できる。

```cpp
// P, ¬P ⊢ Q
template <class P, class Q>
Q explosion(P p, Not<P> not_p) {
  return absurd<Q>(not_p(p));
}
```

$$
\dfrac{\dfrac{\dfrac{\lnot P}{P \Rightarrow \bot}\,{\scriptsize \text{定義}} \quad \genfrac{}{}{0pt}{0}{}{P}}{\bot}\,{\scriptsize {\Rightarrow}\text{除去}}}{Q}\,{\scriptsize {\bot}\text{除去}}
$$

### 定理：二重否定の導入

`P ⊢ ¬¬P`である。言葉でいえば、「Pが成り立つなら、Pでないと仮定すると矛盾する」である。

`Not<Not<P>>`は入れ子になっていて読みにくいので、外側を1段だけ開く。すると`Implies<Not<P>, False>`である。つまり`¬¬P`の証明とは、「`¬P`の証明をもらったら、矛盾を返す関数」である。

Pの証明`p`を持っているときに、そういう関数を作ればよい。`¬P`の証明`not_p`をもらったとする。`not_p`は、Pの証明を渡すと矛盾を返す関数だった。Pの証明は手元にあるので、それを渡す。

```cpp
// P ⊢ ¬¬P
template <class P>
Not<Not<P>> double_negation_intro(P p) {
  return [p](Not<P> not_p) -> False {  // もし¬Pの証明をもらったら、
    return not_p(p);                   // それに手元のPの証明を渡して、矛盾を得る。
  };
}
```

$$
\dfrac{\dfrac{\dfrac{\dfrac{[\lnot P]^{1}}{P \Rightarrow \bot}\,{\scriptsize \text{定義}} \quad \genfrac{}{}{0pt}{0}{}{P}}{\bot}\,{\scriptsize {\Rightarrow}\text{除去}}}{\lnot P \Rightarrow \bot}\,{\scriptsize {\Rightarrow}\text{導入}\,(1)}}{\lnot \lnot P}\,{\scriptsize \text{定義}}
$$

やっていることは、矛盾律と同じである。矛盾律は、Pの証明と`¬P`の証明を同時に受け取った。こちらはPの証明を先に受け取り、`¬P`の証明を後から受け取る。先に受け取ったPの証明は、`[p]`でラムダ式の中に持ち込んでいる。

### 証明できないもの

では、逆の`¬¬P ⊢ P`はどうか。

```cpp
// ¬¬P ⊢ P
template <class P>
P double_negation_elim(Not<Not<P>> not_not_p) {
  // ???
}
```

これは書けない。手元にあるのは「`¬P`の証明をくれたら矛盾を返す関数」だけである。`¬P`の証明は持っていないので、この関数は呼べない。Pの値は、どこからも出てこない。`P ⊢ ¬¬P`は証明できたが、逆は証明できない。だから`P⇔¬¬P`も証明できない。

排中律`P∨¬P`も同じである。`Or<P, Not<P>>`の値を作るには、Pの証明か`¬P`の証明のどちらかを、実際に作らなければならない。任意のPについて、それはできない。

ここまでの型で書ける論理は、証明を実際に作ってみせなければならない論理である。このような論理を直観主義論理という。学校で習う論理（古典論理）より、少しだけ弱い。

古典論理を使いたければ、排中律を公理として追加する。C++では、**公理とは定義のない宣言**である。関数の宣言が定理の文で、関数の定義（本体）がその証明にあたる。定義がついていれば定理で、宣言だけなら公理である。

```cpp
// ⊢ P∨¬P
template <class P>
Or<P, Not<P>> excluded_middle();  // 公理: 証明なしで認める
```

これを認めれば、`¬¬P ⊢ P`も証明できる。これは背理法とも捉えられる。`¬¬P`は`¬P⇒⊥`のことなので、「`¬P`を仮定して矛盾が出るなら、Pである」と読める[^raa]。

[^raa]: 「Pを仮定して矛盾を導き、`¬P`を結論する」形も、背理法と呼ばれることがある。こちらは`¬P`の定義そのものなので、排中律は要らない。

```cpp
// ¬¬P ⊢ P
template <class P>
P double_negation_elim(Not<Not<P>> not_not_p) {
  return or_elim<P, Not<P>, P>(
    excluded_middle<P>(),          // Pか¬Pのどちらかである。
    [](P p) { return p; },         // Pの場合: そのまま返す。
    [=](Not<P> not_p) {            // ¬Pの場合:
      False f = not_not_p(not_p);  //   ¬¬Pと合わせて矛盾するので、
      return absurd<P>(f);         //   そこからPが得られる。
    });
}
```

$$
\dfrac{\dfrac{}{P \lor \lnot P}\,{\scriptsize \text{排中律}} \quad \genfrac{}{}{0pt}{0}{}{[P]^{1}} \quad \dfrac{\dfrac{\dfrac{\lnot \lnot P}{\lnot P \Rightarrow \bot}\,{\scriptsize \text{定義}} \quad \genfrac{}{}{0pt}{0}{}{[\lnot P]^{2}}}{\bot}\,{\scriptsize {\Rightarrow}\text{除去}}}{P}\,{\scriptsize {\bot}\text{除去}}}{P}\,{\scriptsize {\lor}\text{除去}\,(1, 2)}
$$

線の上に何もない`P∨¬P`は、公理である。

定義がないので、リンクして実行することはできない。しかし型検査は通る。証明は実行するものではないので、それで困らない。

試しに使ってリンクすると、GCCとGNUのリンカでは、次のエラーになる。

```cpp
auto check = double_negation_elim<A>;
```

```text
undefined reference to `std::variant<A, std::function<False (A)> > excluded_middle<A>()'
```

このエラーは、証明が頼った公理の一覧として読める。`double_negation_elim<A>`は、Aについての排中律だけを公理として使っている。

公理は検査されない。だから、間違った公理を1つ置くと、何でも証明できてしまう。

```cpp
// ⊢ ⊥
False oops();  // 間違った公理: 矛盾を証明なしで認める

// ⊢ P
template <class P>
P anything() {
  return absurd<P>(oops());  // どんな命題でも証明できてしまう
}
```

$$
\dfrac{\dfrac{}{\bot}\,{\scriptsize \texttt{oops}}}{P}\,{\scriptsize {\bot}\text{除去}}
$$

これも型検査は通る。公理は少ないほうがよい。そして、証明がどの公理に頼ったかは、確かめられるようにしておく必要がある。

## C++の限界、そしてLean

ここまでは命題論理で、命題PやQの中身には立ち入らなかった。数学をするには、「すべての自然数nについて n + 0 = n」のように、値について語る命題が要る。

`n + 0 = n`は、nごとに別の命題である。命題は型だったので、値によって変わる型が必要になる。C++でも、非型テンプレート引数を使えば、途中までは書ける。まず、等号そのものを`Eq`という型として定義する。

```cpp
template <int A, int B>
struct Eq;           // A = B という命題。このままでは値を作れない

template <int A>
struct Eq<A, A> {};  // 両辺が同じときだけ、値を作れる

Eq<2 + 2, 4> two_plus_two{};  // 2 + 2 = 4 の証明
// Eq<2 + 2, 5> ng{};         // コンパイルエラー: 証明できない
```

`Eq`という名前に意味があるのではない。値の作り方を「両辺が同じとき」だけに限ったことが、`=`の意味を決めている。仮に、特殊化を使わずに`template <int A, int B> struct Eq {};`とだけ定義すれば、`Eq<1, 2>`の値も作れる。しかしそれは1 = 2の証明ではない。いつでも値を作れる型、つまり⊤に、`Eq`という名前をつけただけである。

コンパイラが確かめるのは証明であって、命題を表す型が意図どおりに定義されているかどうかではない。そこは、人が読んで確かめるしかない。

しかし、この`Eq`でも「すべてのnについて」が書けない。

```cpp
// ⊢ N + 0 = N
template <int N>
Eq<N + 0, N> add_zero() { return {}; }  // 正しい

// ⊢ N + 1 = N
template <int N>
Eq<N + 1, N> add_one() { return {}; }   // 間違いだが、エラーにならない
```

テンプレートは、使われて初めて検査されるのだった。`add_zero<3>()`と書けば`3 + 0 = 3`は検査されるが、それはNが3の場合を確かめただけである。命題論理では、中身のない型で一度確かめれば足りた。ここではNごとに型が変わるので、そうはいかない。すべてのNについて一度に検査する方法が、C++にはない。そもそも、実行時に決まる値は型に書けない。

「あるnが存在して…」も同じである。その証明は、nと、そのnについての証明との組である。2つ目の型が1つ目の値で決まるので、`std::pair`では書けない。

Leanは、ここを言語の中心に据えている。型の中に、まだ決まっていない値、つまり変数nをそのまま書ける。これを依存型という。そして、定理を書いた時点で、nを変数のまま一度だけ検査する。nが何であっても通る証明しか、受け付けない。

```lean
example (n : Nat) : n + 0 = n := rfl

example (P Q : Prop) (h : P ∧ Q) : Q ∧ P := ⟨h.right, h.left⟩
```

1つ目は、`rfl`（同じものは等しい）の一言で証明できている[^rfl]。2つ目は、上で書いた`and_comm`と同じ定理である。

[^rfl]: `Eq<A, A>`にあたる。これで通るのは、Leanの足し算が、右側の0を計算で消せるように定義されているからである。左右を入れ替えた`0 + n = n`は`rfl`では通らず、帰納法が要る。

| Lean | C++ |
|---|---|
| `(P Q : Prop)` | `template <class P, class Q>` |
| `(h : P ∧ Q)` | 引数`And<P, Q> p_and_q` |
| `: Q ∧ P` | 戻り値の型`And<Q, P>` |
| `⟨h.right, h.left⟩` | `And<Q, P>{q, p}` |

この記事で「ルール」としたことも、Leanでは言語が守らせる。証明の中では例外を使えないし、止まらない関数は証明として受け付けられない。値を作れない型についての場合分けは、場合を1つも書かずに済ませられるので、`absurd`に苦しい言い訳は要らない。

公理の扱いも、言語に組み込まれている。定義のない宣言にあたるものは、`axiom`と書く。排中律は、`Classical.em`として用意されている[^em]。証明がどの公理に頼ったかは、`#print axioms`という命令で表示できる。リンクエラーを読む必要はない。

[^em]: Leanでは、`Classical.em`は公理そのものではなく、選択公理などの公理から証明された定理である。

AIが書いた長大な証明を信用できるのは、このためである。証明が正しいかどうかは、人が1行ずつ読んで判断するのではない。型検査が通るかどうかで決まる[^sorry]。人が読んで確かめるのは、`Eq`のときと同じく、定理の文と、そこで使う定義が意図どおりかどうかだけである。

[^sorry]: 正確には、余計な公理に頼っていないことも確かめる。Leanには`sorry`という、どんな命題でも証明したことにする抜け道がある。この記事の`cheat`にあたる。使うと警告が出て、`#print axioms`にも現れる。

## まとめ

- 型が命題で、その型の値が証明である。証明の検査は、型検査である。
- 「ならば」の証明は関数である。定理は、仮定を引数に取り、結論を返す関数として書く。
- 証明を作ってみせる論理は、直観主義論理である。排中律は証明できず、使うなら公理として足す。公理とは、定義のない宣言である。
- C++では、ルールを自分で守らなければならず、「すべてのnについて」は書けない。Leanは、その両方を言語の側で引き受けている。

## 付録A：直観主義論理の規則と公理

本文では、C++の構文と論理の対応を、「ならば」「かつ」「または」のような結合子（命題をつなぐ記号）ごとに見た。ここでは、それを論理学の側から整理する。

### 手元と目標

関数の本体は、どの行でも「手元にあるもの」と「目標」が決まっている。手元にあるものは、その行で使える変数である。目標は、その`{ }`が返さなければならない型である。本文の三段論法`syllogism`を、1行ずつ追ってみる。

| 行 | 手元にあるもの | 目標 |
|---|---|---|
| 関数の先頭 | `p_implies_q`、`q_implies_r` | `P⇒R` |
| `return [=](P p) {` | `p_implies_q`、`q_implies_r`、`p` | `R` |
| `Q q = p_implies_q(p);` | 上に加えて`q` | `R` |
| `R r = q_implies_r(q);` | 上に加えて`r` | `R` |
| `return r;` | | 手元の`r`を返して終わり |

2行目が要である。目標が`P⇒R`のとき、ラムダ式の引数として`p`を受け取ると、手元に`p`が増えて、目標が`R`に変わる。数学の証明で「Pと仮定する」と書くのと同じである。

関数の引数も、同じ働きをしている。`syllogism`の2つの引数は、最初から手元に置かれた仮定である。関数の引数とラムダ式の引数は、どちらも仮定であって、受け取る場所が違うだけである。

表の2行目で、外側の`p_implies_q`と`q_implies_r`が手元に残っているのは、`[=]`でキャプチャしたからである。キャプチャは、それまでの手元を、ラムダ式の中に持ち込む[^capture]。`[p]`と書けば、手元のうち`p`だけを持ち込む。`[]`と書いたラムダ式は、手元を何も使わない。

[^capture]: 参照の`[&]`ではなく、値の`[=]`で持ち込むのは、ラムダ式を関数から返すからである。参照だと、関数が終わった後に、消えた変数を指してしまう。これは未定義動作で、ルールを破る。

論理学では、手元を文脈と呼び、Γ（ガンマ）と書くことが多い。新しい仮定を置いても、それまでの文脈はそのまま使える。これは当たり前のこととして、何も書かない。C++では、キャプチャとして書く。

論理学では、この手元と目標の組を「手元 ⊢ 目標」と書く。本文のコメントで使った`⊢`は、これである。2行目なら、次のとおりである。

```text
P⇒Q, Q⇒R, P ⊢ R
```

Leanで証明を書くと、エディタがこの「手元と目標」を表示してくれる。

本文の「作り方」で`P⇒P`の証明を2つの形で書いたのも、仮定を受け取る場所の違いである。`identity_function`は、Pの証明を関数の引数として先に受け取った。`identity`は、何も受け取らずに`P⇒P`の証明を返し、Pの証明は、ラムダ式の引数として後から受け取る。同じ定理であって、仮定Pを、結論の側の「ならば」に移しただけである[^two-forms]。仮定を結論の側へ移すのが⇒の作り方で、戻すのが⇒の使い方である。

[^two-forms]: 形が2つあるのは、C++では、定義する関数と、受け渡しできる関数の値とが、別のものだからである。Leanには、この区別がない。

### 推論規則と公理

本文では、古典論理を使うために排中律を公理として足した。では、直観主義論理そのものの公理は何か。

公理とは、証明なしで認める命題である。推論規則とは、すでに証明された命題から新しい命題を得る操作である。C++でいえば、公理は初めから与えられている値で、規則は関数呼び出しやラムダ式のような、値を作る操作である。

本文では、結合子ごとに作り方と使い方を見てきた。これらは公理ではなく、推論規則である。排中律を足すまでは、公理を1つも置いていない。この流儀を自然演繹という。

論理学では、作り方を導入規則、使い方を除去規則という。`and_intro`や`or_elim`という関数の名前は、ここから取った。使った推論規則は、次の10個である。

| 推論規則 | C++での書き方 |
|---|---|
| ⇒の作り方 | 関数を定義する（ラムダ式でもよい） |
| ⇒の使い方 | 関数を呼び出す |
| ∧の作り方 | `And<P, Q>{p, q}` |
| ∧の使い方（2個） | `.first`と`.second` |
| ∨の作り方（2個） | `Or<P, Q>{std::in_place_index<0>, p}`と、`<1>`のもの |
| ∨の使い方 | `index()`で場合分けして、`std::get`で取り出す |
| ⊤の作り方 | `True{}` |
| ⊥の使い方 | 対応する書き方がない（`absurd`で代用した） |

証明図で書くと、次のとおりである。

$$
\dfrac{\begin{matrix}[P]^{1}\\ \vdots\\ Q\end{matrix}}{P \Rightarrow Q}\,{\scriptsize {\Rightarrow}\text{導入}\,(1)} \qquad\qquad \dfrac{P \Rightarrow Q \quad P}{Q}\,{\scriptsize {\Rightarrow}\text{除去}}
$$

$$
\dfrac{P \quad Q}{P \land Q}\,{\scriptsize {\land}\text{導入}} \qquad\qquad \dfrac{P \land Q}{P}\,{\scriptsize {\land}\text{除去}} \qquad\qquad \dfrac{P \land Q}{Q}\,{\scriptsize {\land}\text{除去}}
$$

$$
\dfrac{P}{P \lor Q}\,{\scriptsize {\lor}\text{導入}} \qquad\qquad \dfrac{Q}{P \lor Q}\,{\scriptsize {\lor}\text{導入}} \qquad\qquad \dfrac{\begin{matrix}\phantom{[P]^{1}}\\ \phantom{\vdots}\\ P \lor Q\end{matrix} \quad \begin{matrix}[P]^{1}\\ \vdots\\ R\end{matrix} \quad \begin{matrix}[Q]^{2}\\ \vdots\\ R\end{matrix}}{R}\,{\scriptsize {\lor}\text{除去}\,(1, 2)}
$$

$$
\dfrac{}{\top}\,{\scriptsize {\top}\text{導入}} \qquad\qquad \dfrac{\bot}{P}\,{\scriptsize {\bot}\text{除去}}
$$

縦の点は、仮定から結論までの証明を表す。⇒導入と∨除去は、番号のついた仮定を解消する。C++では、解消される仮定は、ラムダ式か関数の引数になる。∨除去の`[P]`と`[Q]`が、`or_elim`に渡すラムダ式の引数になるのは、そのためである。

`and_intro`や`or_elim`のような関数は、規則そのものではない。本体の中でこれらの規則を使って証明した、定理である。

### ヒルベルト流の公理

別の流儀もある。推論規則をモーダスポネンスだけにして、残りを公理として並べる。これをヒルベルト流という。どちらの流儀でも、証明できる命題は同じである。同じ中身を、規則として持つか、公理として持つかが違う。

公理の選び方は1通りではないが、直観主義の命題論理でよく使われるのは、次の9本である。どれも、この記事に出てきたものに対応する。

| 番号 | 公理 | この記事での対応 |
|---|---|---|
| 1 | `P⇒(Q⇒P)` | Qの証明を使わずに捨てる関数 |
| 2 | `(P⇒(Q⇒R))⇒((P⇒Q)⇒(P⇒R))` | Pの証明を2回使う関数 |
| 3 | `P∧Q⇒P` | `and_left`（`first`） |
| 4 | `P∧Q⇒Q` | `second` |
| 5 | `P⇒(Q⇒P∧Q)` | `and_intro` |
| 6 | `P⇒P∨Q` | `or_left` |
| 7 | `Q⇒P∨Q` | `or_right` |
| 8 | `(P⇒R)⇒((Q⇒R)⇒(P∨Q⇒R))` | `or_elim` |
| 9 | `⊥⇒P` | `absurd` |

1番と2番は見慣れない形をしている。ヒルベルト流には「仮定を置く」という規則、つまり⇒の導入規則がない。手元を増やす手段がない、ということである。この2本は、その代わりである[^ks]。この2本があれば、仮定を置いた証明を、仮定のない`⇒`の証明に書き直せる。これを演繹定理という。C++でいえば、9本の公理にあたる9個の関数だけを用意して、新しい関数もラムダ式も書かずに、それを呼び出すだけで証明を組み立てる流儀である。

[^ks]: この2本を型に持つ関数は、コンビネータと呼ばれ、それぞれKとSという名前がついている。

`¬P`は公理ではなく、`P⇒⊥`という定義である。

### 古典論理との差

この9本に、次のどれか1本を足すと古典論理になる。どれを足しても同じ強さである。

- 排中律`P∨¬P`
- 二重否定の除去`¬¬P⇒P`
- パースの法則`((P⇒Q)⇒P)⇒P`

本文で`excluded_middle`を定義のない宣言として足したのは、この1本を足したことにあたる。

表と照らすと、気づくことが2つある。

1つ目。`P ⊢ ¬¬P`の証明は、`absurd`を使っていない。9番の公理がない、もっと弱い論理（最小論理）でも成り立つ定理である。

2つ目。9番は、C++では実質的に公理になっている。`absurd`だけは本体に`std::abort()`と書くしかなく、その正しさは、型検査ではなく理屈で納得するしかなかった。

## 付録B：有名な論理法則の証明集

本文の定義だけを使って、名前のついた論理法則を証明してみる。新しい道具は要らない。どれも、本文で見た作り方と使い方の組み合わせである。

| 法則 | 命題 | 排中律 |
|---|---|---|
| モーダストレンス | `P⇒Q, ¬Q ⊢ ¬P` | 要らない |
| 対偶 | `P⇒Q ⊢ ¬Q⇒¬P` | 要らない |
| 選言三段論法 | `P∨Q, ¬P ⊢ Q` | 要らない |
| 構成的ジレンマ | `P∨Q, P⇒R, Q⇒S ⊢ R∨S` | 要らない |
| 分配法則 | `P∧(Q∨R) ⊢ (P∧Q)∨(P∧R)` | 要らない |
| 「または」から「ならば」 | `¬P∨Q ⊢ P⇒Q` | 要らない |
| 移出律（カリー化） | `P∧Q⇒R ⊢ P⇒(Q⇒R)` | 要らない |
| 移入律（カリー化の逆） | `P⇒(Q⇒R) ⊢ P∧Q⇒R` | 要らない |
| ド・モルガンの法則（1つ目） | `¬(P∨Q) ⊢ ¬P∧¬Q` | 要らない |
| ド・モルガンの法則（2つ目） | `¬P∧¬Q ⊢ ¬(P∨Q)` | 要らない |
| ド・モルガンの法則（3つ目） | `¬P∨¬Q ⊢ ¬(P∧Q)` | 要らない |
| 三重否定 | `¬¬¬P ⊢ ¬P` | 要らない |
| 排中律の二重否定 | `⊢ ¬¬(P∨¬P)` | 要らない |
| ド・モルガンの法則（4つ目） | `¬(P∧Q) ⊢ ¬P∨¬Q` | 要る |
| 対偶（逆向き） | `¬Q⇒¬P ⊢ P⇒Q` | 要る |
| 「ならば」から「または」 | `P⇒Q ⊢ ¬P∨Q` | 要る |
| パースの法則 | `(P⇒Q)⇒P ⊢ P` | 要る |

表の式は、コードのコメントと同じ形で書いた。`⊢`の左が仮定で、関数の引数にあたる。右が結論で、戻り値の型にあたる。法則によっては、`⊢`のない形のほうがよく知られている。例えば対偶は、`(P⇒Q)⇒(¬Q⇒¬P)`と書くことが多い。本文の「作り方」で見たとおり、仮定を`⊢`の左に置くか、結論の側の「ならば」に移すかの違いであって、同じ法則である。

それぞれの証明に、証明図を添える。`or_elim`は∨除去の線として、`absurd`は⊥除去の線として書く。

### 「ならば」と否定

モーダストレンスは、モーダスポネンスを逆向きに使う。Pを仮定するとQが出るが、Qは成り立たない。だからPも成り立たない。

```cpp
// P⇒Q, ¬Q ⊢ ¬P
template <class P, class Q>
Not<P> modus_tollens(Implies<P, Q> p_implies_q, Not<Q> not_q) {
  return [=](P p) {        // もしPの証明をもらったら、
    Q q = p_implies_q(p);  // Qの証明が得られるが、
    return not_q(q);       // ¬Qと合わせて矛盾する。
  };
}
```

$$
\dfrac{\dfrac{\dfrac{\dfrac{\lnot Q}{Q \Rightarrow \bot}\,{\scriptsize \text{定義}} \quad \dfrac{P \Rightarrow Q \quad [P]^{1}}{Q}\,{\scriptsize {\Rightarrow}\text{除去}}}{\bot}\,{\scriptsize {\Rightarrow}\text{除去}}}{P \Rightarrow \bot}\,{\scriptsize {\Rightarrow}\text{導入}\,(1)}}{\lnot P}\,{\scriptsize \text{定義}}
$$

対偶は、同じことを「ならば」の形で述べたものである。

```cpp
// P⇒Q ⊢ ¬Q⇒¬P
template <class P, class Q>
Implies<Not<Q>, Not<P>> contraposition(Implies<P, Q> p_implies_q) {
  return [=](Not<Q> not_q) { return modus_tollens<P, Q>(p_implies_q, not_q); };
}
```

$$
\dfrac{\dfrac{P \Rightarrow Q \quad [\lnot Q]^{1}}{\lnot P}\,{\scriptsize \texttt{modus\_tollens}}}{\lnot Q \Rightarrow \lnot P}\,{\scriptsize {\Rightarrow}\text{導入}\,(1)}
$$

### 「または」の使い方

「または」の使い方は、場合分けの1つしかない。だから、どれも`or_elim`を使う。変わるのは、結論と、場合ごとに渡す関数だけである。

選言三段論法は、「PかQのどちらかで、Pではない。だからQである」という推論である。Pの場合は矛盾するので、`absurd`でQを得る。

```cpp
// P∨Q, ¬P ⊢ Q
template <class P, class Q>
Q disjunctive_syllogism(Or<P, Q> p_or_q, Not<P> not_p) {
  return or_elim<P, Q, Q>(
    p_or_q,
    [=](P p) { return absurd<Q>(not_p(p)); },  // Pの場合: ¬Pと矛盾するので、何でも導ける
    [](Q q) { return q; });                    // Qの場合: そのまま返す
}
```

$$
\dfrac{\genfrac{}{}{0pt}{0}{}{P \lor Q} \quad \dfrac{\dfrac{\dfrac{\lnot P}{P \Rightarrow \bot}\,{\scriptsize \text{定義}} \quad \genfrac{}{}{0pt}{0}{}{[P]^{1}}}{\bot}\,{\scriptsize {\Rightarrow}\text{除去}}}{Q}\,{\scriptsize {\bot}\text{除去}} \quad \genfrac{}{}{0pt}{0}{}{[Q]^{2}}}{Q}\,{\scriptsize {\lor}\text{除去}\,(1, 2)}
$$

構成的ジレンマは、場合ごとに別の結論を出して、それを「または」でまとめる。

```cpp
// P∨Q, P⇒R, Q⇒S ⊢ R∨S
template <class P, class Q, class R, class S>
Or<R, S> constructive_dilemma(Or<P, Q> p_or_q, Implies<P, R> p_implies_r,
                              Implies<Q, S> q_implies_s) {
  return or_elim<P, Q, Or<R, S>>(
    p_or_q,
    [=](P p) { return or_left<R, S>(p_implies_r(p)); },    // Pの場合: Rを得て、左に入れる
    [=](Q q) { return or_right<R, S>(q_implies_s(q)); });  // Qの場合: Sを得て、右に入れる
}
```

$$
\dfrac{\genfrac{}{}{0pt}{0}{}{P \lor Q} \quad \dfrac{\dfrac{P \Rightarrow R \quad [P]^{1}}{R}\,{\scriptsize {\Rightarrow}\text{除去}}}{R \lor S}\,{\scriptsize {\lor}\text{導入}} \quad \dfrac{\dfrac{Q \Rightarrow S \quad [Q]^{2}}{S}\,{\scriptsize {\Rightarrow}\text{除去}}}{R \lor S}\,{\scriptsize {\lor}\text{導入}}}{R \lor S}\,{\scriptsize {\lor}\text{除去}\,(1, 2)}
$$

分配法則は、「かつ」を「または」の中へ配る。

```cpp
// P∧(Q∨R) ⊢ (P∧Q)∨(P∧R)
template <class P, class Q, class R>
Or<And<P, Q>, And<P, R>> distribute(And<P, Or<Q, R>> h) {
  P p = h.first;
  return or_elim<Q, R, Or<And<P, Q>, And<P, R>>>(
    h.second,
    [=](Q q) { return or_left<And<P, Q>, And<P, R>>(And<P, Q>{p, q}); },    // Qの場合: P∧Q
    [=](R r) { return or_right<And<P, Q>, And<P, R>>(And<P, R>{p, r}); });  // Rの場合: P∧R
}
```

$$
\scriptsize \dfrac{\dfrac{P \land (Q \lor R)}{Q \lor R}\,{\sixptsize {\land}\text{除去}} \; \dfrac{\dfrac{\dfrac{P \land (Q \lor R)}{P}\,{\sixptsize {\land}\text{除去}} \; \genfrac{}{}{0pt}{0}{}{[Q]^{1}}}{P \land Q}\,{\sixptsize {\land}\text{導入}}}{(P \land Q) \lor (P \land R)}\,{\sixptsize {\lor}\text{導入}} \; \dfrac{\dfrac{\dfrac{P \land (Q \lor R)}{P}\,{\sixptsize {\land}\text{除去}} \; \genfrac{}{}{0pt}{0}{}{[R]^{2}}}{P \land R}\,{\sixptsize {\land}\text{導入}}}{(P \land Q) \lor (P \land R)}\,{\sixptsize {\lor}\text{導入}}}{(P \land Q) \lor (P \land R)}\,{\sixptsize {\lor}\text{除去}\,(1, 2)}
$$

「または」から「ならば」を作ることもできる。

```cpp
// ¬P∨Q ⊢ P⇒Q
template <class P, class Q>
Implies<P, Q> or_to_implies(Or<Not<P>, Q> h) {
  return [=](P p) {
    return or_elim<Not<P>, Q, Q>(
      h,
      [=](Not<P> not_p) { return absurd<Q>(not_p(p)); },  // ¬Pの場合: Pと矛盾する
      [](Q q) { return q; });                             // Qの場合: そのまま返す
  };
}
```

$$
\dfrac{\dfrac{\genfrac{}{}{0pt}{0}{}{\lnot P \lor Q} \quad \dfrac{\dfrac{\dfrac{[\lnot P]^{2}}{P \Rightarrow \bot}\,{\scriptsize \text{定義}} \quad \genfrac{}{}{0pt}{0}{}{[P]^{1}}}{\bot}\,{\scriptsize {\Rightarrow}\text{除去}}}{Q}\,{\scriptsize {\bot}\text{除去}} \quad \genfrac{}{}{0pt}{0}{}{[Q]^{3}}}{Q}\,{\scriptsize {\lor}\text{除去}\,(2, 3)}}{P \Rightarrow Q}\,{\scriptsize {\Rightarrow}\text{導入}\,(1)}
$$

### カリー化

2つの仮定は、「かつ」でまとめて受け取っても、1つずつ受け取っても同じである。論理学では、移出律と移入律という。プログラミングでいう、カリー化とその逆である。

```cpp
// P∧Q⇒R ⊢ P⇒(Q⇒R)
template <class P, class Q, class R>
Implies<P, Implies<Q, R>> curry(Implies<And<P, Q>, R> f) {
  return [=](P p) -> Implies<Q, R> {
    return [=](Q q) { return f(And<P, Q>{p, q}); };  // PとQが揃ったら、組にして渡す
  };
}

// P⇒(Q⇒R) ⊢ P∧Q⇒R
template <class P, class Q, class R>
Implies<And<P, Q>, R> uncurry(Implies<P, Implies<Q, R>> f) {
  return [=](And<P, Q> h) { return f(h.first)(h.second); };  // 組をほどいて、1つずつ渡す
}
```

$$
\dfrac{\dfrac{\dfrac{\genfrac{}{}{0pt}{0}{}{P \land Q \Rightarrow R} \quad \dfrac{[P]^{1} \quad [Q]^{2}}{P \land Q}\,{\scriptsize {\land}\text{導入}}}{R}\,{\scriptsize {\Rightarrow}\text{除去}}}{Q \Rightarrow R}\,{\scriptsize {\Rightarrow}\text{導入}\,(2)}}{P \Rightarrow (Q \Rightarrow R)}\,{\scriptsize {\Rightarrow}\text{導入}\,(1)}
$$

$$
\dfrac{\dfrac{\dfrac{\genfrac{}{}{0pt}{0}{}{P \Rightarrow (Q \Rightarrow R)} \quad \dfrac{[P \land Q]^{1}}{P}\,{\scriptsize {\land}\text{除去}}}{Q \Rightarrow R}\,{\scriptsize {\Rightarrow}\text{除去}} \quad \dfrac{[P \land Q]^{1}}{Q}\,{\scriptsize {\land}\text{除去}}}{R}\,{\scriptsize {\Rightarrow}\text{除去}}}{P \land Q \Rightarrow R}\,{\scriptsize {\Rightarrow}\text{導入}\,(1)}
$$

### ド・モルガンの法則

ド・モルガンの法則は、向きを分けると4つある。そのうち3つは、排中律なしで証明できる。

1つ目は、`¬(P∨Q) ⊢ ¬P∧¬Q`である。

```cpp
// ¬(P∨Q) ⊢ ¬P∧¬Q
template <class P, class Q>
And<Not<P>, Not<Q>> de_morgan_1(Not<Or<P, Q>> h) {
  Not<P> not_p = [=](P p) { return h(or_left<P, Q>(p)); };   // PならP∨Qなので、矛盾する
  Not<Q> not_q = [=](Q q) { return h(or_right<P, Q>(q)); };  // QならP∨Qなので、矛盾する
  return {not_p, not_q};
}
```

$$
\scriptsize \dfrac{\dfrac{\dfrac{\dfrac{\dfrac{\lnot (P \lor Q)}{P \lor Q \Rightarrow \bot}\,{\sixptsize \text{定義}} \; \dfrac{[P]^{1}}{P \lor Q}\,{\sixptsize {\lor}\text{導入}}}{\bot}\,{\sixptsize {\Rightarrow}\text{除去}}}{P \Rightarrow \bot}\,{\sixptsize {\Rightarrow}\text{導入}\,(1)}}{\lnot P}\,{\sixptsize \text{定義}} \; \dfrac{\dfrac{\dfrac{\dfrac{\lnot (P \lor Q)}{P \lor Q \Rightarrow \bot}\,{\sixptsize \text{定義}} \; \dfrac{[Q]^{2}}{P \lor Q}\,{\sixptsize {\lor}\text{導入}}}{\bot}\,{\sixptsize {\Rightarrow}\text{除去}}}{Q \Rightarrow \bot}\,{\sixptsize {\Rightarrow}\text{導入}\,(2)}}{\lnot Q}\,{\sixptsize \text{定義}}}{\lnot P \land \lnot Q}\,{\sixptsize {\land}\text{導入}}
$$

2つ目は、その逆の`¬P∧¬Q ⊢ ¬(P∨Q)`である。

```cpp
// ¬P∧¬Q ⊢ ¬(P∨Q)
template <class P, class Q>
Not<Or<P, Q>> de_morgan_2(And<Not<P>, Not<Q>> h) {
  return [=](Or<P, Q> p_or_q) {
    return or_elim<P, Q, False>(p_or_q, h.first, h.second);  // どちらの場合も矛盾する
  };
}
```

$$
\scriptsize \dfrac{\dfrac{\dfrac{\genfrac{}{}{0pt}{0}{}{[P \lor Q]^{1}} \; \dfrac{\dfrac{\dfrac{\lnot P \land \lnot Q}{\lnot P}\,{\sixptsize {\land}\text{除去}}}{P \Rightarrow \bot}\,{\sixptsize \text{定義}} \; \genfrac{}{}{0pt}{0}{}{[P]^{2}}}{\bot}\,{\sixptsize {\Rightarrow}\text{除去}} \; \dfrac{\dfrac{\dfrac{\lnot P \land \lnot Q}{\lnot Q}\,{\sixptsize {\land}\text{除去}}}{Q \Rightarrow \bot}\,{\sixptsize \text{定義}} \; \genfrac{}{}{0pt}{0}{}{[Q]^{3}}}{\bot}\,{\sixptsize {\Rightarrow}\text{除去}}}{\bot}\,{\sixptsize {\lor}\text{除去}\,(2, 3)}}{P \lor Q \Rightarrow \bot}\,{\sixptsize {\Rightarrow}\text{導入}\,(1)}}{\lnot (P \lor Q)}\,{\sixptsize \text{定義}}
$$

3つ目は、`¬P∨¬Q ⊢ ¬(P∧Q)`である。

```cpp
// ¬P∨¬Q ⊢ ¬(P∧Q)
template <class P, class Q>
Not<And<P, Q>> de_morgan_3(Or<Not<P>, Not<Q>> h) {
  return [=](And<P, Q> p_and_q) {
    return or_elim<Not<P>, Not<Q>, False>(
      h,
      [=](Not<P> not_p) { return not_p(p_and_q.first); },    // ¬Pの場合: Pと矛盾する
      [=](Not<Q> not_q) { return not_q(p_and_q.second); });  // ¬Qの場合: Qと矛盾する
  };
}
```

$$
\scriptsize \dfrac{\dfrac{\dfrac{\genfrac{}{}{0pt}{0}{}{\lnot P \lor \lnot Q} \; \dfrac{\dfrac{[\lnot P]^{2}}{P \Rightarrow \bot}\,{\sixptsize \text{定義}} \; \dfrac{[P \land Q]^{1}}{P}\,{\sixptsize {\land}\text{除去}}}{\bot}\,{\sixptsize {\Rightarrow}\text{除去}} \; \dfrac{\dfrac{[\lnot Q]^{3}}{Q \Rightarrow \bot}\,{\sixptsize \text{定義}} \; \dfrac{[P \land Q]^{1}}{Q}\,{\sixptsize {\land}\text{除去}}}{\bot}\,{\sixptsize {\Rightarrow}\text{除去}}}{\bot}\,{\sixptsize {\lor}\text{除去}\,(2, 3)}}{P \land Q \Rightarrow \bot}\,{\sixptsize {\Rightarrow}\text{導入}\,(1)}}{\lnot (P \land Q)}\,{\sixptsize \text{定義}}
$$

4つ目の`¬(P∧Q) ⊢ ¬P∨¬Q`だけは、排中律が要る。後で証明する。

### 否定を重ねる

否定は、3つ重ねると1つに戻る。本文の`double_negation_intro`を使う。

```cpp
// ¬¬¬P ⊢ ¬P
template <class P>
Not<P> triple_negation(Not<Not<Not<P>>> h) {
  return [=](P p) { return h(double_negation_intro<P>(p)); };  // Pなら¬¬Pなので、¬¬¬Pと矛盾する
}
```

$$
\dfrac{\dfrac{\dfrac{\dfrac{\lnot \lnot \lnot P}{\lnot \lnot P \Rightarrow \bot}\,{\scriptsize \text{定義}} \quad \dfrac{[P]^{1}}{\lnot \lnot P}\,{\scriptsize \texttt{double\_negation\_intro}}}{\bot}\,{\scriptsize {\Rightarrow}\text{除去}}}{P \Rightarrow \bot}\,{\scriptsize {\Rightarrow}\text{導入}\,(1)}}{\lnot P}\,{\scriptsize \text{定義}}
$$

逆向きの`¬P ⊢ ¬¬¬P`は、`double_negation_intro`のPに`¬P`を入れたものである。

排中律そのものは証明できなかった。しかし、排中律の二重否定は証明できる。「排中律が成り立たない」と仮定すると、矛盾するのである。

```cpp
// ⊢ ¬¬(P∨¬P)
template <class P>
Not<Not<Or<P, Not<P>>>> not_not_excluded_middle() {
  return [](Not<Or<P, Not<P>>> h) {                                 // 排中律が成り立たないとする。
    Not<P> not_p = [=](P p) { return h(or_left<P, Not<P>>(p)); };   // Pなら排中律が成り立って矛盾するので、¬Pである。
    return h(or_right<P, Not<P>>(not_p));                           // ¬Pでも排中律が成り立つので、矛盾する。
  };
}
```

$$
\scriptsize \dfrac{\dfrac{\dfrac{\dfrac{[\lnot (P \lor \lnot P)]^{1}}{P \lor \lnot P \Rightarrow \bot}\,{\sixptsize \text{定義}} \; \dfrac{\dfrac{\dfrac{\dfrac{\dfrac{[\lnot (P \lor \lnot P)]^{1}}{P \lor \lnot P \Rightarrow \bot}\,{\sixptsize \text{定義}} \; \dfrac{[P]^{2}}{P \lor \lnot P}\,{\sixptsize {\lor}\text{導入}}}{\bot}\,{\sixptsize {\Rightarrow}\text{除去}}}{P \Rightarrow \bot}\,{\sixptsize {\Rightarrow}\text{導入}\,(2)}}{\lnot P}\,{\sixptsize \text{定義}}}{P \lor \lnot P}\,{\sixptsize {\lor}\text{導入}}}{\bot}\,{\sixptsize {\Rightarrow}\text{除去}}}{\lnot (P \lor \lnot P) \Rightarrow \bot}\,{\sixptsize {\Rightarrow}\text{導入}\,(1)}}{\lnot \lnot (P \lor \lnot P)}\,{\sixptsize \text{定義}}
$$

直観主義論理は、排中律を証明できない。しかし、その否定も証明できない。いま見たとおり、否定すると矛盾するからである。

### 排中律が要るもの

ここからは、本文で公理として足した`excluded_middle`を使う。どの証明も、ある命題が成り立つか成り立たないかの場合分けを使う。

ド・モルガンの法則の4つ目は、`¬(P∧Q) ⊢ ¬P∨¬Q`である。結論の「または」の、どちら側を作るのかを決めなければならない。それを決めるのに、排中律が要る[^weak-em]。

[^weak-em]: 正確には、排中律より弱い`¬P∨¬¬P`（弱い排中律）があれば足りる。残りの3つは、排中律と同じ強さである。

```cpp
// ¬(P∧Q) ⊢ ¬P∨¬Q
template <class P, class Q>
Or<Not<P>, Not<Q>> de_morgan_4(Not<And<P, Q>> h) {
  return or_elim<P, Not<P>, Or<Not<P>, Not<Q>>>(
    excluded_middle<P>(),                                           // Pか¬Pのどちらかである。
    [=](P p) {                                                      // Pの場合:
      Not<Q> not_q = [=](Q q) { return h(And<P, Q>{p, q}); };       //   QもあるとP∧Qになり矛盾するので、¬Q
      return or_right<Not<P>, Not<Q>>(not_q);
    },
    or_left<Not<P>, Not<Q>>);                                       // ¬Pの場合: そのまま左に入れる
}
```

$$
\scriptsize \dfrac{\dfrac{}{P \lor \lnot P}\,{\sixptsize \text{排中律}} \quad \dfrac{\dfrac{\dfrac{\dfrac{\dfrac{\lnot (P \land Q)}{P \land Q \Rightarrow \bot}\,{\sixptsize \text{定義}} \; \dfrac{[P]^{1} \; [Q]^{3}}{P \land Q}\,{\sixptsize {\land}\text{導入}}}{\bot}\,{\sixptsize {\Rightarrow}\text{除去}}}{Q \Rightarrow \bot}\,{\sixptsize {\Rightarrow}\text{導入}\,(3)}}{\lnot Q}\,{\sixptsize \text{定義}}}{\lnot P \lor \lnot Q}\,{\sixptsize {\lor}\text{導入}} \; \dfrac{[\lnot P]^{2}}{\lnot P \lor \lnot Q}\,{\sixptsize {\lor}\text{導入}}}{\lnot P \lor \lnot Q}\,{\sixptsize {\lor}\text{除去}\,(1, 2)}
$$

次は、対偶の逆向きである。対偶から元の命題に戻るには、排中律が要る。

```cpp
// ¬Q⇒¬P ⊢ P⇒Q
template <class P, class Q>
Implies<P, Q> contraposition_converse(Implies<Not<Q>, Not<P>> f) {
  return [=](P p) {
    return or_elim<Q, Not<Q>, Q>(
      excluded_middle<Q>(),                                    // Qか¬Qのどちらかである。
      [](Q q) { return q; },                                   // Qの場合: そのまま返す
      [=](Not<Q> not_q) { return absurd<Q>(f(not_q)(p)); });   // ¬Qの場合: ¬Pが出て、Pと矛盾する
  };
}
```

$$
\footnotesize \dfrac{\dfrac{\dfrac{}{Q \lor \lnot Q}\,{\sixptsize \text{排中律}} \quad \genfrac{}{}{0pt}{0}{}{[Q]^{2}} \; \dfrac{\dfrac{\dfrac{\dfrac{\lnot Q \Rightarrow \lnot P \; [\lnot Q]^{3}}{\lnot P}\,{\sixptsize {\Rightarrow}\text{除去}}}{P \Rightarrow \bot}\,{\sixptsize \text{定義}} \; \genfrac{}{}{0pt}{0}{}{[P]^{1}}}{\bot}\,{\sixptsize {\Rightarrow}\text{除去}}}{Q}\,{\sixptsize {\bot}\text{除去}}}{Q}\,{\sixptsize {\lor}\text{除去}\,(2, 3)}}{P \Rightarrow Q}\,{\sixptsize {\Rightarrow}\text{導入}\,(1)}
$$

「ならば」から「または」を作る。先ほどの`or_to_implies`の逆である。

```cpp
// P⇒Q ⊢ ¬P∨Q
template <class P, class Q>
Or<Not<P>, Q> implies_to_or(Implies<P, Q> f) {
  return or_elim<P, Not<P>, Or<Not<P>, Q>>(
    excluded_middle<P>(),
    [=](P p) { return or_right<Not<P>, Q>(f(p)); },            // Pの場合: Qを得て、右に入れる
    or_left<Not<P>, Q>);                                       // ¬Pの場合: そのまま左に入れる
}
```

$$
\dfrac{\dfrac{}{P \lor \lnot P}\,{\scriptsize \text{排中律}} \quad \dfrac{\dfrac{P \Rightarrow Q \quad [P]^{1}}{Q}\,{\scriptsize {\Rightarrow}\text{除去}}}{\lnot P \lor Q}\,{\scriptsize {\lor}\text{導入}} \quad \dfrac{[\lnot P]^{2}}{\lnot P \lor Q}\,{\scriptsize {\lor}\text{導入}}}{\lnot P \lor Q}\,{\scriptsize {\lor}\text{除去}\,(1, 2)}
$$

最後に、パースの法則である。付録Aで、足すと古典論理になる命題の1つとして挙げた。排中律から証明できる。

```cpp
// (P⇒Q)⇒P ⊢ P
template <class P, class Q>
P peirce(Implies<Implies<P, Q>, P> f) {
  return or_elim<P, Not<P>, P>(
    excluded_middle<P>(),
    [](P p) { return p; },                                                    // Pの場合: そのまま返す
    [=](Not<P> not_p) {                                                       // ¬Pの場合:
      Implies<P, Q> p_implies_q = [=](P p) { return absurd<Q>(not_p(p)); };   //   Pは成り立たないので、P⇒Qが作れる
      return f(p_implies_q);                                                  //   それを渡せば、Pが得られる
    });
}
```

$$
\footnotesize \dfrac{\dfrac{}{P \lor \lnot P}\,{\sixptsize \text{排中律}} \quad \genfrac{}{}{0pt}{0}{}{[P]^{1}} \; \dfrac{\genfrac{}{}{0pt}{0}{}{(P \Rightarrow Q) \Rightarrow P} \; \dfrac{\dfrac{\dfrac{\dfrac{[\lnot P]^{2}}{P \Rightarrow \bot}\,{\sixptsize \text{定義}} \; \genfrac{}{}{0pt}{0}{}{[P]^{3}}}{\bot}\,{\sixptsize {\Rightarrow}\text{除去}}}{Q}\,{\sixptsize {\bot}\text{除去}}}{P \Rightarrow Q}\,{\sixptsize {\Rightarrow}\text{導入}\,(3)}}{P}\,{\sixptsize {\Rightarrow}\text{除去}}}{P}\,{\sixptsize {\lor}\text{除去}\,(1, 2)}
$$

排中律を使った証明は、本文の`double_negation_elim`と同じく、型検査は通るがリンクはできない。

## 付録C：なぜ、こうもきれいに対応するのか

ここまで書いてきて、ふと不思議になった。関数が「ならば」で、`std::pair`が「かつ」で、`std::variant`が「または」である。話がうますぎる。

なぜ、論理学とプログラミング言語は、こうもきれいに対応するのだろうか。言語を作った人たちが、論理学をまねたのか。それとも、使い物になる言語を作ると、ひとりでにこうなるのか。

### 型は、論理学のほうが先だった

まず、言語が論理学をまねた、という線を調べてみる。

型という考えは、たしかに論理学のほうが先にある。1908年、ラッセルが型の理論をまとまった形で発表した。集合論のパラドックスを避けるためである。

ラムダも同じである。1930年代の初め、チャーチがラムダ計算を作った。プログラミングのためではない。論理の基礎づけのためである。ところが、ラムダ計算の上に組み立てた論理の体系は、のちに矛盾していることが分かる[^untyped]。そこでチャーチは、1940年に、型をつけたラムダ計算を発表した。

[^untyped]: 矛盾していたのは、論理の体系のほうである。型のないラムダ計算そのものは、計算の理論として残った。

C++のラムダ式の「ラムダ」は、ここから来ている。プログラミング言語は、まだ影も形もない。

### しかし、まねたわけでもない

では、プログラミング言語の型は、論理学から持ってきたものなのか。そうとも言えない。

初期の実用言語であるFortran（1957年）にも、型はあった。整数と浮動小数点数の区別である。これは計算機で数を扱うための型で、論理学の型とは別に始まっている。

つまり型は、別々の理由で2回生まれた、と言える。論理学では、矛盾を避けるために。プログラミングでは、計算機に値を取り違えさせないために。

### 対応は、後から見つかった

別々に生まれたものが同じだと気づかれたのは、ずっと後である。

1934年、カリーが、コンビネータという基本的な関数の型が、「ならば」の公理と同じ形をしていることに気づいた。付録Aの公理1と2が、それである。

1969年には、ハワードが、自然演繹と型つきラムダ計算の対応を示した[^howard]。本文でたどったのは、こちらである。

[^howard]: 原稿が書かれたのが1969年で、出版されたのは1980年である。

自然演繹は、ゲンツェンが1935年に発表した論理の体系である。結合子ごとに作り方と使い方がある、という形はここから来ている。型つきラムダ計算は、先ほどのチャーチのものである。

同じ頃に別々の目的で作られた2つが、30年後に、本質的に同じものだと分かったことになる。

2人の名前から、カリー＝ハワード対応と呼ばれる。この対応は、誰かが設計したものではない。見つかったものである。

### 偶然にしては、でき過ぎている

1回なら、偶然かもしれない。しかし、同じことが何度も起きている。同じ体系を、論理学者と計算機科学者が、互いに独立に見つけた例がある。

| 体系 | 論理学者 | 計算機科学者 |
|---|---|---|
| 型を書かなくても推論できる型の体系 | ヒンドリー（1969年） | ミルナー（1978年） |
| 「任意の型について」を扱えるラムダ計算 | ジラール（1972年） | レイノルズ（1974年） |

ワドラーは論文「Propositions as Types」（2015年）で、これらを挙げて問いかけている。別々の目的で作られたものが、なぜ何度も一致するのか。

### 証明とは、作ってみせることだった

答えの手がかりは、対応が見つかるより前にある。

1920年代から30年代にかけて、直観主義の論理学者たち（ブラウワー、ハイティング、コルモゴロフ）は、結合子の意味を、証明の作り方で説明していた。

- `P∧Q`の証明とは、Pの証明とQの証明の組である。
- `P∨Q`の証明とは、Pの証明かQの証明のどちらかと、どちらであるかの印との組である。
- `P⇒Q`の証明とは、Pの証明をQの証明に変える方法である。

これは、`std::pair`、`std::variant`、関数の説明そのものである。計算機が現れる前に、論理学者は「証明とは、作ってみせるものだ」と考えていた。その「作り方」を書き下す道具が、後から、プログラムという形で現れた。

そう考えると、対応は不思議ではなくなる。論理は、でたらめな推論を締め出す。型は、でたらめなプログラムを締め出す。どちらも「何から何が作れるか」の規則であって、同じものを別の側から見ていた、と考えることができる。

ワドラーの見方も近い。プログラミング言語の設計は好き勝手に決めたものに見えるが、その一部はまったく根本的なものである、と彼は言う。

### 中心にあるのは、関数である

この記事は「型は命題、値はその証明」から始めた。間違いではないが、これは対応の入口である。振り返ると、中身があったのは関数のほうだった。

本文で証明した定理は、どれも関数である。組や「どちらか」の型は、できあがった証明をしまっておく入れ物である。「Pの証明をもらえたとしたら」という、まだ手元にないものについての推論を書けるのは、関数だけである。否定も関数だった。カリーが最初に気づいたのも、関数の型と「ならば」の公理の一致である。

ワドラーは、この対応を3段に分けている。

| 段 | 論理の側 | プログラムの側 |
|---|---|---|
| 1 | 命題 | 型 |
| 2 | 証明 | プログラム |
| 3 | 証明を簡単にすること | プログラムを実行すること |

この記事が扱ったのは、2段目までである。3段目は、こういう話である。Pの証明`p`とQの証明`q`から`P∧Q`の証明を作り、すぐに`first`でPの証明を取り出したとする。これは遠回りである。遠回りを省けば、最初の`p`だけで済む。

```text
And<P, Q>{p, q}.first  →  p
```

これは、式を計算して値を得ることと同じである。関数でも同じで、「ラムダ式を作って、すぐ呼び出す」という遠回りを省くことが、関数の実行にあたる。

本文では、証明は実行するものではない、と書いた。検査のためなら、実行は要らない。しかし証明は、実行できるプログラムでもある。「どんなxにも、条件を満たすyがある」の証明は、xからyを計算する関数として動かせる。証明を「作ってみせる」とは、そういうことだった。

ただし、公理を足していなければ、である。本文で排中律を定義のない宣言として足したとき、証明はリンクできず、動かせなくなった。あれは、この話の裏返しである。

### 使い物になる言語は、ひとりでにこうなるのか

最初の疑問が、もう半分残っている。使い物になる言語を作ると、ひとりでに論理と対応するのか。

半分だけ、そうである。型のある言語なら、型を命題、プログラムを証明と読むことは、いつでもできる。ただし、そうして読んだ論理は、たいてい矛盾している。C++では、例外や無限ループを使えば、どんな型の値でも作れた。この記事で「ルール」が要ったのは、そのためである。実用の言語にとって、型は値を取り違えないための道具であって、論理として矛盾がないことまでは求められていない。

矛盾のない論理にしたければ、言語のほうを論理に合わせることになる。ハワードの発見とほぼ同じ頃から、この対応を土台にした体系が作られた。1960年代の終わりに始まったド・ブラウン（de Bruijn）のAutomath[^de-bruijn]や、1970年代のマルティン＝レーフの型理論である。

[^de-bruijn]: ド・ブラウンは、カリーやハワードとは独立に、同じ対応に行き着いていた。

この流れから、いま広く使われている証明支援系が生まれた。有名なものが2つある。

- **Coq**：フランスのINRIAで1984年に開発が始まり、1989年に最初の版が公開された。四色定理の証明の検査や、Cコンパイラが正しいことの証明（CompCert）に使われてきた。現在は、Rocqという名前に変わっている。
- **Lean**：最初の版は、2013年にマイクロソフトリサーチのレオナルド・デ・モーラ（Leonardo de Moura）が始めた。冒頭で触れた、AIによる証明に使われているのは、こちらである。

どちらも、型が命題で、値が証明である。この記事でC++を使ってまねたことを、言語の中心に据えている。

### そして、C++

最後に、C++に戻る。ラムダ式と`std::function`はC++11で、`std::variant`と`std::optional`はC++17で入った。どれも、関数型言語で先に使われていた機能である。なかでも`std::variant`のような「どちらか」の型は、MLという関数型言語の系統で広まった。

MLは、OCamlやF#の祖先にあたる言語である。機械学習のMLとは関係がない。名前はMeta Language（メタ言語）の略で、1973年にミルナーが開発を始めた。もとは、LCFという定理証明系の中で、証明の手順を書くための言語だった。

型そのものは、別々に生まれた。それでも、C++が後から取り入れた道具には、たどっていくと、証明を書くための言語に行き着くものがある。この記事がC++で書けたのは、まったくの偶然というわけでもなかった。

この付録の年代は、Fortran、Coq、Leanの部分を除いて、主に次の論文によった。

https://homepages.inf.ed.ac.uk/wadler/papers/propositions-as-types/propositions-as-types.pdf

## 参考文献

https://qiita.com/gyu-don/items/cabf50df7a208727fd23
