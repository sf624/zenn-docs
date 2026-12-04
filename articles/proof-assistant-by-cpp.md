---
title: "C++で定理証明支援系を学ぶ"
emoji: "💭"
type: "tech" # tech: 技術記事 / idea: アイデア
topics: [cpp]
published: false
---

最近になって、AIがLeanという証明支援系プログラムでリーマン予想を含めた数学の難問をいくつも解決していると聞いて、慣れているC++で型証明システムとは何かを自習。

## 型は命題、変数定義はその証明

型証明では、型が命題で、そのインスタンスが作れることそのものがその命題が真であることの証明である。逆に、インスタンスを作れないのであれば証明できていない。

```cpp
class P {...};   // 命題

auto p = P{...}; // 命題Pの証明
```

仮に、命題`P`が何の引数も取らずにインスタンスを生成できるのであれば、命題Pは常に真である。（つまりPはトートロジー⊤である）

```cpp
class P {
public:
  P() {}
};

auto p = P{}; // 命題Pは常に真（⊤）
```

### 矛盾

まず、前提として命題というものが満たすべき一般的な性質を、`Prop`という別の型で表現するとする。

```cpp
class Prop {...}; // Proposition 命題一般

class P : public Prop; // あらゆる命題は、`Prop`の子クラスである。
```

このもとで矛盾⊥からは、どのような命題も

```cpp
class Con { // Contradiction
  template <class T>;
  T operator()() {...}
};
```

```cpp
template <class X>
class Prop {
  X vacous_truth(Con con);
};

class P : public Prop<P>;
```

### PならばQ（モーダスポネンス）

`P⇒Q`という命題は、命題Pの証明を与えたら、命題Qの証明が得られる、つまりQのインスタンスが得られるということである。従って、YのインスタンスはXのインスタンスを引数として

```cpp
template <class X, class Y>
class Implies {
public:
  Y operator()(X x) {...}
};

class P;
class Q;
using PImpliesQ = Implies<P, Q>; // P⇒Qという命題

P p = ...;                      // もしPの証明があって、
PImpliesQ p_implies_q = ...;    // P⇒Qの証明もあるなら、
Q q = p_implies_q(p);           // Qの証明を得られる。
                                // 従って、Implies型は確かに⇒（ならば）を意味する。
```

`Implies`はファンクタであって、そのインスタンスは関数やlambdaとしてもかける。これをλ抽象という。

```cpp
Q p_implies_q (P p) {...}              // 関数としてのP⇒Qの証明
auto p_implies_q = [](P p) -> Q {...}; // ラムダ式としてのP⇒Qの証明
```

### PかつQ

`P∧Q`という命題は、命題Pと命題Qの両方の証明を持って証明と見なされる。また、`P∧Q`が証明されているのであれば、`P`の証明も`Q`の証明も得られる。

```cpp
template <class X, class Y>
class And {
public:
  And(X x, Y y) : first{x}, second{y} { }
  X first;
  Y second;
};

class P;
class Q;
using PAndQ = And<P, Q>;

P p = ...;                  // もしPとQの証明が
Q q = ...;                  // 両方あるなら、
auto p_and_q = PAndQ(p, q); // P∧Qである

auto p_and_q = PAndQ(p, q); // 逆にP∧Qの証明があるなら、
P p = p_and_q.first();      // Pの証明も
Q q = p_and_q.second();     // Qの証明も得られる

                            // 従って、`And`は∧（かつ）を意味する
```

C++では、`std::pair`がまさに`And`に対応する。

```cpp
using PAndQ = std::pair<P, Q>;
```

### 否定

`￢P`という命題は、命題Pが真である場合に矛盾となります。矛盾からは、どんな命題も証明できます。

```cpp
template <class X>
class Not {
public:
  template <class Any>
  Any operator()(X x) {...}
};

class P;
using NotP = Not<P>;

class Any;

P p = ...;
NotP not_p = ...;

class Any;
auto any = not_p<Any>(p);
```

```cpp
template <class X>
class Not {
public:
  template <class Any>
  Any operator()(X x) {...}
};

class P;
using NotP = Not<P>;
using NotNotP = Not<NotP>;


```

### PまたはQ

`P∨Q`という命題は、命題Pもしくは命題Qの片方の証明を持って証明と見なされる。また、`P∨Q`が証明されているのであれば、`P`の証明も`Q`の証明のいずれかの

```cpp
template <class X, class Y>
class Or {
public:
  Or(X x) : x_{x} {}
  Or(Y y) : y_{y} {}
  
private:
  std::optional<X> x_;
  std::optional<Y> y_;
};

class P;
class Q;
using POrQ = Or<P, Q>;

P p = ...;
auto p_or_q = POrQ(p);

Q q = ...;
auto p_or_q = POrQ(q);


```