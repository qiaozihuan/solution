$$
\gdef \so  { \implies }
\gdef \P   { \mathbb{P} }
\gdef \id  { \mathrm{id} }
\gdef \lcm { \mathrm{lcm} }
\gdef \or  { \mathbin{ \hbox{ \rm or } } }
\gdef \xor { \mathbin{ \hbox{ \rm xor } } }
\gdef \and { \mathbin{ \hbox{ \rm and } } }

\gdef \inv #1{ { #1 ^ {-1} } }

\gdef \abs #1{ \left \lvert #1 \right \rvert }

\gdef \paren #1{ \left \lparen #1 \right \rparen }
\gdef \brack #1{ \left \lbrack #1 \right \rbrack }
\gdef \brace #1{ \left \lbrace #1 \right \rbrace }
\gdef \ceil #1{ \left \lceil #1 \right \rceil }
\gdef \floor #1{ \left \lfloor #1 \right \rfloor }

\gdef \Vert #1{ \left \lVert #1 \right \rVert }
\gdef \vector #1#2{ \begin{bmatrix} #1 \\ #2 \end{bmatrix} }

% \gdef \FirstStirling #1#2{ \begin{bmatrix} #1 \\ #2 \end{bmatrix} }
% \gdef \SecondStirling #1#2{ \begin{Bmatrix} #1 \\ #2 \end{Bmatrix} }

\gdef \zc #1#2{\lfloor\frac{#1}{#2}\rfloor}
\gdef \dzc #1#2{\lfloor\dfrac{#1}{#2}\rfloor}
\gdef \eps {\varepsilon}
\gdef \ph {\varphi}
\gdef \ba {\begin{aligned}}
\gdef \ea {\end{aligned}}
\gdef \lcm {\mathrm{lcm}}

\gdef \d {\cdot}
\gdef \etc {\cdots}
\gdef \Etc {\cdots\cdots}
\gdef \O {\mathcal{O}}
\gdef \w {\omega}
\gdef \sl {\displaystyle}
\gdef \inv {^{-1}}
 \gdef \med{\operatorname{mediant}}
\gdef \mediant#1#2#3#4{\operatorname{mediant}\left(\dfrac{#1}{#2},\dfrac{#3}{#4}\right)}

\gdef \fkh #1{\left[#1\right]}
\gdef \zkh #1{\left[#1\right]}
\gdef \xkh #1{\left(#1\right)}
\gdef \doublearrow {\Rightarrow}
\gdef \sothat {\Longrightarrow}
$$
## Part 0 什么是 Stern-Brocot Tree

Stern-Brocot Tree 是一种维护非负有理数集合的数据结构。
## Part 1 一些定义
我们将 $\infty$ 定义为 $\dfrac 10$。


### Mediant
$\mediant{a}{b}{c}{d}=\dfrac{a+b}{c+d}$。
## Part 2 Stern-Brocot Tree 的构造与性质
### Stern-Brocot Sequence
首先需要介绍一下 Stern-Brocot Sequence。$k$ 阶 Stern-Brocot Sequence 记为 $S_k$。

首先有 $S_0=\left\{\dfrac 01,\dfrac 10\right\}$。

对于 $S_i$，是由 $S_{i-1}$ 在相邻两项之间插入这两项的 mediant 构造而成的。

前几阶 Stern-Brocot Sequence：

$$
\begin{array}{ccccccccc}
&&&\dfrac{0}{1}, & \dfrac{1}{1}, & \dfrac{1}{0} &&&\\\\
&&\dfrac{0}{1}, & \dfrac{1}{2}, & \dfrac{1}{1}, & \dfrac{2}{1}, & \dfrac{1}{0} &&\\\\
\dfrac{0}{1}, & \dfrac{1}{3}, & \dfrac{1}{2}, & \dfrac{2}{3}, & \dfrac{1}{1}, & \dfrac{3}{2}, & \dfrac{2}{1}, & \dfrac{3}{1}, & \dfrac{1}{0}
\end{array}
$$
### Stern-Brocot Tree 构造

记 $T_k$ 为 Stern-Brocot Tree 的第 $k$ 层。


Stern-Brocot Tree 共有无穷层，对于第 $k$ 层，将 $\med(T_{k,i-1},T_{k,i})$ 和 $\med(T_{k,i+1},T_{k,i})$ 作为 $T_{k,i}$ 的儿子。

容易发现 $T_k$ 与 $S_k$ 有联系。依旧 oiwiki 图片。蓝色红色即为树边。
![](https://oiwiki.org/math/number-theory/images/stern-brocot-tree.svg)
#### 三元组构造

另一种等价的构造方式是以三元组 $
\left(\dfrac{0}{1},\dfrac{1}{1},\dfrac{1}{0}\right)
$ 作为根节点，且每个节点 $
\left(\dfrac{a}{b},\dfrac{p}{q},\dfrac{c}{d}\right)
$ 的儿子为 $
\left(\dfrac{a}{b},\dfrac{a+p}{b+q},\dfrac{p}{q}\right)$ 和 $\left(\dfrac{p}{q},\dfrac{p+c}{q+d},\dfrac{c}{d}\right)
$
### 性质

单调性，最简性，完全性在此不多说，别的文章有写。

但是我们强调一下：

> 简而言之，Stern–Brocot 树是包含所有正的最简有理分数的**二叉搜索树**，它也是分子和分母的**堆**，也是分母和分子构成的二元组的**笛卡尔树**。如果考虑前文的三元组构造中的左右端点形成的区间，则 Stern–Brocot 树也可以看作是 $[0,\infty]$
上的**线段树**。


这几个性质手玩即可发现。
## 实现
### Encode

一步一步往下走即可。

方便起见，用区间表示。



初始：$\left[\dfrac 01,\dfrac 10
\right]$。

以向右走为例，假设现在位于为 $\fkh{\dfrac ab,\dfrac cd}$，
如果一直向右走 $k$ 步，则 $\dfrac ab\gets\dfrac{a+kc}{b+kd}$。向左走 $k$  步则为 $\dfrac cd\gets\dfrac{ka+c}{kb+d}$。

那么满足：

$$\ba&\dfrac{a+kc}{b+kd}<\dfrac pq\\
\sothat& a+kc<\dfrac{p(b+kd)}{q}\\
\sothat&aq+qkc<bp+pkd\\
\sothat&k(cq-dp)<bp-aq\\
\sothat&k\le\floor{\dfrac{bp-aq-1}{cq-dp}}
\ea$$
向左同理。
```cpp
path encode(int p,int q){
    // if(p==1&&q==1)return {};
    path v;
    int a=0,b=1,c=1,d=0;
    bool op=1;
    while(mk(p,q)!=mk(a+c,b+d)){
        int k1=(b*p-a*q-1)/(c*q-d*p);
        int k2=(c*q-d*p-1)/(b*p-a*q);
        if(!k1){//不能向右
            v.push_back({0,k2});
            c+=k2*a;
            d+=k2*b;
        }
        else{//向右
            v.push_back({1,k1});
            a+=k1*c;
            b+=k1*d;
        }
    }
    return v;
}
```

**复杂度 $O(\log \min(p,q))$。**
:::info[证明]{open}

> 如果考虑前文的三元组构造中的左右端点形成的区间，则 Stern–Brocot 树也可以看作是 $[0,\infty]$
上的**线段树**。

复杂度显然 $O(\log \min(p,q))$。
:::
### Decode

直接模拟即可。由上面的公式可以推出。

```cpp
pair<int,int> decode(path v){
    int a=0,b=1,c=1,d=0;
    for(auto [op,k]:v){
        if(op){//R
            a+=k*c;
            b+=k*d;
        }
        else{
            c+=k*a;
            d+=k*b;
        }
    }
    return {a+c,b+d};
}
```
复杂度 $O(L)$。
### Lca

考虑 lca 即为两条路径的 lcp 再 decode 的结果。

注意结尾相同方向不同步数应该取两个步数最小值。

```cpp
pair<int,int> lca(int a,int b,int c,int d){
    path pa=encode(a,b),pb=encode(c,d),lcp;
    for(int i=0;i<min(pa.size(),pb.size());i++){
        if(pa[i]==pb[i])lcp.push_back(pa[i]);
        else{
            if(pa[i].first==pb[i].first){
                int mink=min(pa[i].second,pb[i].second);
                lcp.push_back({pa[i].first,mink});
            }
            return decode(lcp);
        }
    }
    return decode(lcp);
}
```
复杂度 $O(\log min(a,b)+\log \min(c,d))$。当然也能对于 $\dfrac ab,\dfrac cd$，同时 encode，判断到不同直接返回。这样是 $O(\log \min(a,b,c,d))$。
### Ancestor
先 encode 一下，然后直接模拟出 $k$ 步的序列即可。
```cpp
pair<int,int> ancestor(int a,int b,int k){
    path p=encode(a,b),v;
    // cout<<"encoded ok"<<endl;
    for(auto [op,_k]:p){
        if(_k<=k){//完整步
            v.push_back({op,_k});
            k-=_k;
        }
        else if(k>0){//不完整
            v.push_back({op,k});
            k-=_k;//用于下面判断
            break;
        }
    }
    // cout<<"ok"<<endl;
    if(k>0)return {-1,-1};
    return decode(v);
}
```
复杂度 $O(\log \min(p,q))$。
### Range

若存在三元组 $\xkh{x,\dfrac pq,y}$，则答案为 $x,y$。

求解只需要返回 encode 过程中的 $a,b$ 值即可。（因为用三元组构造）

```cpp
pair<pair<int,int>,pair<int,int>> range(int p,int q){
    int a=0,b=1,c=1,d=0;
    bool op=1;
    while(mk(p,q)!=mk(a+c,b+d)){
        int k1=(b*p-a*q-1)/(c*q-d*p);
        int k2=(c*q-d*p-1)/(b*p-a*q);
        if(!k1){
            c+=k2*a;
            d+=k2*b;
        }
        else{
            a+=k1*c;
            b+=k1*d;
        }
    }
    return {{a,b},{c,d}};
}
```

复杂度 $O(\log \min(p,q))$。
