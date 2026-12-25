# 洛谷 P14780 [COCI 2025 / 2026 #3] 国家 / Drzava 题解

## 前言

本题解做法：拉格朗日插值法，需要一定的数学水平。

适用者：像我一样不太会多项式的同学。

## 前置知识

::::info[拉格朗日插值法。]

- 前置知识——因式定理：现有关于 $x$ 的函数 $f(x)$。则“$f(a) = 0$”是“$f(x)$ 有因式 $(x - a)$”的充要条件。

对于 $n$ 个点 $(x_i,y_i)$，如果满足 $\forall i\neq j, x_i\neq x_j$，那么经过这 $n$ 个点可以唯一地确定一个次数不超过 $n-1$ 的多项式 $y = f(x)$。

现在，给定这样 $n$ 个点，要求确定这个多项式 $f(x)$。

一个自然的想法是：

$$
f(x_1) = y_1 + 0 \cdot y_2 + 0 \cdot y_3 + \ldots\\

f(x_2) = 0 \cdot y_1 + y_2 + 0 \cdot y_3 + \ldots\\

f(x_3) = 0 \cdot y_1 + 0 \cdot y_2 + y_3 + \ldots
$$

即。

$$f(x) = \sum_{i = 1}^n y_i \times [x = x_i]$$

至少，对于给定的 $x_1,x_2,\ldots,x_n$ 是成立的。但是如果这样设计 $f(x)$ 就会有一个问题：当 $x \ne x_1,x_2,\ldots,x_n$ 的时候，$f(x) \equiv 0$。

不妨设“基函数”$l_i(x)$ 来解决这个问题。这个 $l_i(x)$ 相当于一个“开关”，当且仅当 $x = x_i$ 的时候打开。我们让 $l_i(x)$ 产生上面类似 $[x = x_i]$ 的效果，同时避免上面所述的尴尬。

于是，就有了。

$$f(x) = \sum_{i=1}^n y_i \cdot l_i(x)$$

$l_i(x)$ 为了产生上面类似 $[x = x_i]$ 的效果，则需要满足：

- $$\forall j \ne i,l_i(x_j) = 0$$

- $$l_i(x_i) = 1$$

首先，对于别的 $x_j$，怎么让 $l_i(x_j) = 0$？

根据“因式定理”：如果 $l_i(x)$ 有一个因子是 $(x - x_j)$，那么 $l_i(x_j) = 0$。

所以，当。

$$l_i(x) = \prod_{j \ne i} (x - x_j)$$

的时候，就可以做到。

$$\forall j \ne i,l_i(x_j) = 0$$

接下来，怎么让它当 $x = x_i$ 的时候值为 $1$？

目前的。

$$l_i(x_i) = \prod_{j \ne i} (x_i - x_j)$$

这不一定等于 $1$。那怎么办？除以它自己就行了吧！

所以，完美的开关函数就出来了：

$$l_i(x) = \frac{\prod_{j \ne i}(x - x_j)}{\prod_{j \ne i} (x_i - x_j)} = \prod_{j \ne i} \frac{x - x_j}{x_i - x_j}$$

代入 $f(x)$，有。

$$f(x) = \sum_{i=1}^n \left(y_i \prod_{j \ne i} \frac{x - x_j}{x_i - x_j}\right)$$

我们就求出了这样唯一的一个 $f(x)$。

也就是说，我们现在，可以 $\mathcal{O}(n^2)$ 地根据平面上 $n$ 个点，确定多项式函数 $f(x)$ 的准确表达式。

::::

## 题意

给定一棵树，在树上选 $1$ 个点作为首都，选若干（$k - 1$ 个，也可不选）个点作为次级城市。且首都到任意次级城市的路径上不能有其他的次级城市。

对每个 $k \in [1,n]$ 求能建立起首都和次级城市共 $k$ 个的方案数。需要在 $\mathcal{O}(n^2)$ 的复杂度内解决。

## 分析

由于首都只有一个，我们可先选出 $k - 1$ 个互不为祖先的次级城市，然后再确定首都的位置。

设 $\mathrm{dp}_{u,m}$ 表示 $u$ 这棵子树内选 $m$ 个次级城市的方案数。

考虑转移。每次新遍历一个儿子，看成把新儿子 $v$ 的子树拼接到 $u$ 的子树中来。那么，有。

$$\mathrm{dp}_{u,m} \overset{+}{\leftarrow} \mathrm{dp}_{u,k} \times \mathrm{dp}_{v,m - k}$$

这是一个树上背包。之前在上课的时候，听讲课的学长讲过：树上背包实质就是多项式卷积。

想想看，$\mathrm{dp}_{u,m} \overset{+}{\leftarrow} \mathrm{dp}_{u,k} \times \mathrm{dp}_{v,m - k}$ 这个式子。如果我们把 $\mathrm{dp}_{u,m}$ 压缩成 $f_u$，那么，$f_u$ 就相当于一个一维数组。

可以理解成：$f_u$ 的第零项是 $\mathrm{dp}_{u,0}$，第一项是 $\mathrm{dp}_{u,1}$，第二项是 $\mathrm{dp}_{u,2}$，……

为了把所有的答案打包在一个式子里，我们引入“形式多项式”。如果我们把一维数组 $f_u$ 的第零项**记作**常数项，表示规模 $k = 0$ 的方案数；第一项**记作** $x^1$ 的系数，表示规模 $k = 1$ 的方案数；第二项**记作** $x^2$ 的系数，表示规模 $k = 2$ 的方案数，以此类推。

例如，若 $\mathrm{dp}_{u,0} = 1,\mathrm{dp}_{u,1} = 2,\mathrm{dp}_{u,2} = 3$，则 $f_u = 3x^2 + 2x + 1$。如果询问规模 $k = 1$ 时的答案，那么就是 $2$，因为 $x^1$ 的系数记录的是规模 $k = 1$ 的方案数。

那么，一件有趣的事情发生了！$\mathrm{dp}_{u,m} \overset{+}{\leftarrow} \mathrm{dp}_{u,k} \times \mathrm{dp}_{v,m - k}$ 实际上就是 $f_u \overset{+}{\leftarrow}f_u \cdot f_v$。

::::info[原因]

两个多项式 $A(x) = a_0 + a_1x + a_2x^2 + \cdots,B(x) = b_0 + b_1x + b_2x^2 + \cdots$，把它们乘起来，得到新的多项式 $C(x) = A(x) \cdot B(x) = c_0 + c_1x + c_2x^2 + \cdots$，则有。

$$c_m = \sum_{k = 0}^m a_k \cdot b_{m - k}$$

这完全对应着 $\mathrm{dp}_{u,m} \overset{+}{\leftarrow} \mathrm{dp}_{u,k} \times \mathrm{dp}_{v,m - k}$（$k \in [0,m]$）的形式！

::::

因此，只考虑儿子的情况下，有。

$$f_u = \prod_{v \in \text{son}(u)} f_v$$

但是，$u$ 自己也可以作为一个次级城市。且 $u$ 自己作为一个次级城市之后，子树内的其他儿子都选不了了。所以 $\mathrm{dp}_{u,1} \overset{+}{\leftarrow} 1$，这对应着 $f_u$ 中 $x$ 的系数加 $1$，相当于给多项式加了一个 $x$。

综上，

$$f_u = x + \prod_{v \in \text{son}(u)} f_v$$

$f_u$ 只是求了“往下”的部分。但首都可能在任何地方，我们需要算全树的答案，需要换根 DP。

如果把 $i$ 选作首都，那么整个国家 = 向上的所有亲戚 + 向下的所有手下。

设 $g_u$ 表示除去 $u$ 的子树外的合法方案数，也是一个多项式，$x^k$ 表示规模为 $k$ 时的方案数。

对于根节点，无父亲，所以 $g_\mathrm{root} = 1$。常数项为 $1$ 说明规模为 $k = 0$（注意这里暂不讨论首都，指的是 $0$ 个次级城市）时有一个方案：不选。

对于其他节点，设 $u$ 的父亲为 $i$。分类讨论。
根据规则。
- 选父亲 $i$ 当次级城市

 - 若选了 $i$，那么根据规则其他（$n$ 个点中除了 $u$ 的子树以外）的所有点都不能再选了。

 - 于是选 $1$ 个点的方案数加 $1$，对应 $g_u$ 的 $x$ 系数加 $1$，即给 $g_u$ 这个多项式加了一个 $x$。

- 不选父亲 $i$ 当次级城市

 - 那么我们得从 $u$ 的父亲 $i$ 的上面（包括跨过根到另一头去）和 $i$ 除 $u$ 的其他儿子（兄弟）里面去找次级城市。

 - 还是同理，$g_i$ 中选 $k$ 个（$x^k$ 的系数），兄弟 $v$ 的 $f_v$ 中选 $(m - k)$ 个（$x^{m - k}$ 的系数）。依旧多项式乘法，

 $$g_u \overset{+}{\leftarrow} g_i \cdot \prod_{v \in \text{son}(i),v \ne u} f_v$$

所以，

$$g_u = x + g_i \times \prod_{v \in \text{son}(i),v \ne u} f_v$$

注意 $g_1 = 1$。

接下来，就是求出全局答案了。现在，对于任意城市 $u$，如果它当首都：

- 首都自己：占 $1$ 个名额。后面计算答案的时候要乘 $x$，因为向下和向上选了的最终规模要加上首都，规模 $k$ 全部加 $1$，对应指数全部加 $1$。乘一个 $x$ 恰好对应。

- 向下：$\prod_{v \in \text{son(u)}} f_v$。

- 向上：$g_u$。

所以，总方案数是 $\mathrm{ans}_u = x \cdot g_u \cdot \prod_{v \in \text{son(u)}} f_v$。

最终，$F(x) = \sum_{i = 1}^n \mathrm{ans}_i$，相同指数的合并同类项，因为对于固定规模 $k$ 的总方案数，等于首都分别选在 $1,2,\ldots,n$ 的方案数值和。

上面 $F(x)$ 中 $x^k$ 的系数，就是题目中问的规模为 $k$ 的答案！

我们已经大部分处理完了，最后还有一个收尾工作。

多项式乘法的代码实现？如果还是记录系数，时间复杂度又来到了 $\mathcal{O}(n^3)$，过不了。

~~用 NTT 这种连 NOI 都不会考的东西也是很不现实的。~~

虽然多项式难算，我们直接代入一个具体的数字 $X$，就变成数的四则运算，岂不快很多？

所以，我们可以写一个函数 `solve(x)`，两次 DFS $\mathcal{O}(n)$ 算出 $F(X)$ 的函数值。

分别令 $X = 0,1,2,\ldots,n$，得到 $n + 1$ 个坐标点 $(X,F(X))$。

令人兴奋的时刻！用拉格朗日插值法的板子，把这 $n + 1$ 个点丢进去，就可以在 $\mathcal{O}(n^2)$ 的时间内还原出每一项的系数，也就是答案啦！

总复杂度：计算 $n + 1$ 次 $\mathcal{O}(n)$ 的 DFS，$\mathcal{O}(n^2)$，加上拉格朗日插值 $\mathcal{O}(n^2)$，一共还是 $\mathcal{O}(n^2)$，可以通过！

::::success[如何快速用拉格朗日插值法求出多项式的系数？]

由于。

$$F(x) = \sum_{i = 0}^n \left(y_i \prod_{j \ne i} \frac{x - x_j}{x_i - x_j}\right) = \sum_{i = 0}^n y_il_i(x)$$

因此，我们可以枚举 $i$，求出每个 $l_i(x)$ 的每一项的系数，然后乘上 $y_i$，累加到 $F(x)$ 对应指数的系数中去。

对于固定的 $i$，我们只需要求出。

$$y_i \prod_{j \ne i} \frac{x - x_j}{x_i - x_j}$$

的值。

变一下形，

$$
\begin{align*}
    \phantom{{}={}} & y_i \prod_{j \ne i} \frac{x - x_j}{x_i - x_j} \\
    = & y_i \frac{\prod_{j \ne i} x - x_j}{\prod_{j \ne i}x_i - x_j} \\
    = & \frac{y_i}{\prod_{j \ne i}x_i - x_j}\prod_{j \ne i} (x - x_j) 
\end{align*}
$$

又因为我们代的值是 $0\ldots n$，所以，$\forall i,x_i = i$。

上式可变成。

$$\frac{y_i}{\prod_{j \ne i}i - j}\prod_{j \ne i} (x - j)$$

设 $w_i = \dfrac{y_i}{\prod_{j \ne i}i - j}$，先来看分母如何解决。固定 $i$，原式等于 $(i - 0)(i-1)(i-2)\cdots(i-(i-1))(i-(i+1))(i-(i+2))\cdots(i-n) = i! \times (n-i)! \times (-1)^{n-i}$。

也就是说，固定 $i$，$w_i$ 我们可以 $\mathcal{O}(1)$ 算。$w_i = \dfrac{y_i\times(-1)^{n-i}}{i! \times (n - i)!}$。预处理逆元及逆元阶乘即可。

接下来解决 $\prod_{j \ne i} (x - j)$。发现每次都要计算很多一样的东西，因为这个式子表示除了自己的 $(x - i)$ 不乘，其余的都乘。而其余部分很多都会被重复计算。

所以，我们可以先预处理 $h(x) = (x - 0)(x - 1)\cdots (x - n)$，后面计算的时候处理 $\dfrac{h(x)}{(x - i)}$。

$h(x)$ 怎么处理？像正常手算一样，依次乘 $(x - j)$。设 $h(x)$ 中 $x^m$ 的系数为 $h_m$。

那么，和之前计算 $f$ 相乘的步骤一样。$h(x) \times (x - j)$，则有 $h_m \leftarrow h_m \cdot (-j) + h_{m - 1} \times 1$，表示新的 $h(x)$ 中 $x^m$ 的系数由旧的 $h(x)$ 中 $x^{m}$ 的系数乘 $(x - j)$ 的常数项 $-j$ 的值加上旧的 $h(x)$ 中 $x^{m - 1}$ 的系数乘 $(x - j)$ 的一次项系数 $1$ 得到。

$h(x)$ 最高次项指数为 $n + 1$，$\mathcal{O}(n ^ 2)$ 可以得到每一项系数。

接下来，固定 $i$，计算与处理好的 $h(x)$ 除以 $(x - i)$ 的商。

商 $l(x)$ 的系数如何得到？同样，模拟手算多项式除法。~~我不会用 LaTeX。~~

$$
\begin{array}{r r l l l}
  & h_3x^2 & + (h_2 - kh_3)x & + (h_1 - k(h_2 - kh_3)) & \\
  \hline
  x+k \enspace ) & h_3x^3 & + h_2x^2 & + h_1x & + h_0 \\
  & \underline{h_3x^3} & \underline{+ kh_3x^2} & & \\
  & & (h_2 - kh_3)x^2 & + h_1x & \\
  & & \underline{(h_2 - kh_3)x^2} & \underline{+ k(h_2 - kh_3)x} & \\
  & & & (h_1 - k(h_2 - kh_3))x & + h_0 \\
  & & & \underline{(h_1 - k(h_2 - kh_3))x} & \underline{+ k(h_1 - k(h_2 - kh_3))} \\
  & & & & 0
\end{array}
$$

发现，$l(x)$ 的 $x^m$ 这一项的系数 $l_m$ 有如下递推关系：$l_n = h_{n + 1}$，$l_j = h_j - kl_{j + 1}$（$j \in [0,n - 1]$）。这道题里面，$k = -i$。

固定 $i$，我们能够 $\mathcal{O}(n)$ 得到 $l(x)$ 的每一项系数。用 $l(x)$ 的每一项系数乘上 $w_i$，累加到 $F(x)$ 的系数中去，最后对每一个 $i \in [0,n]$ 做一遍，就能够在 $\mathcal{O}(n^2)$ 的时间内还原出 $F(x)$ 的每一项系数，也就是答案了！

::::

## 代码

```cpp
#include <bits/stdc++.h>
#define ll long long

using namespace std;

const int N = 3000 + 5,M = 1e6 + 5;
const ll mod = 1e9 + 7;
vector<int> edge[N];
ll y[N],f[N],g[N],ans[N],Prod[N],res[N];
ll h[N],l[N],invv[M],invf[N];
int n;

inline ll fastpow(ll a,ll n)
{
    ll res = 1,base = a;
    while(n)
    {
        if(n & 1) res = res * base % mod;
        base = base * base % mod;
        n >>= 1;
    }
    return res;
}

inline ll inv(ll x)
{
    return fastpow(x,mod - 2);
}

void init()
{
    invv[0] = invv[1] = 1;
    invf[0] = 1;
    for(int i = 2; i < M; i++) invv[i] = (mod - mod / i) * invv[mod % i] % mod;
    for(int i = 1; i <= n; i++) invf[i] = invf[i - 1] * invv[i] % mod;
}

void dfsf(int u,int fa,int x)
{
    f[u] = x;
    Prod[u] = 1; //记录所有儿子的 f 值乘积，后面算 g[] 的时候就可以直接用了
    for(int v : edge[u])
    {
        if(v == fa) continue;
        dfsf(v,u,x);
        Prod[u] = Prod[u] * f[v] % mod;
    }
    f[u] += Prod[u];
    if(f[u] >= mod) f[u] -= mod;
}

void dfsg(int u,int fa,int x)
{
    for(int v : edge[u])
    {
        if(v == fa) continue;
        if(f[v] < M) g[v] = g[u] * Prod[u] % mod * invv[f[v]] % mod;
        else g[v] = g[u] * Prod[u] % mod * inv(f[v]) % mod;
        g[v] += x;
        if(g[v] >= mod) g[v] -= mod;
        dfsg(v,u,x);
    }
}

inline void solve(int x)
{
    dfsf(1,0,x);
    g[1] = 1;
    dfsg(1,0,x);
    for(int i = 1; i <= n; i++)
        ans[i] = x * g[i] % mod * Prod[i] % mod;
    ll Fx = 0;
    for(int i = 1; i <= n; i++)
    {
        Fx += ans[i];
        if(Fx >= mod) Fx -= mod;
    }
    y[x] = Fx;
}

void Lagrange()
{
    h[0] = 1;
    for(int i = 0; i <= n; i++)
    {
        for(int x = i + 1; x >= 1; x--) //倒序循环，因为要用的是旧值
        {
            h[x] = h[x] * (mod - i) % mod;
            h[x] += h[x - 1];
            if(h[x] >= mod) h[x] -= mod;
        }
        h[0] = h[0] * (mod - i) % mod;
    }
    for(int i = 0; i <= n; i++)
    {
        l[n] = h[n + 1]; //h(x) 的最高次项指数为 n + 1
        for(int j = n - 1; j >= 0; j--)
            l[j] = (h[j + 1] - (mod - i) * l[j + 1] % mod + mod) % mod;
        ll w = y[i] * invf[i] % mod * invf[n - i] % mod;
        if((n - i) % 2) w = mod - w;
        for(int j = 0; j <= n; j++)
        {
            res[j] += l[j] * w % mod;
            if(res[j] >= mod) res[j] -= mod;
        }
    }
}

inline int read();
inline void printll(ll x,char split);

int main()
{
    n = read();
    init();
    for(int i = 1; i < n; i++)
    {
        int u = read(),v = read();
        edge[u].push_back(v);
        edge[v].push_back(u);
    }
    for(int i = 0; i <= n; i++) solve(i);
    Lagrange();
    for(int i = 1; i <= n; i++) printll(res[i],' ');
    putchar_unlocked('\n');
    return 0;
}

inline int read()
{
    int x = 0,f = 1;
    int c = getchar_unlocked();
    while(c < '0' || c > '9')
    {
        if(c == '-') f = -1;
        c = getchar_unlocked();
    }
    while(c >= '0' && c <= '9')
    {
        x = x * 10 + (c - '0');
        c = getchar_unlocked();
    }
    return x * f;
}

inline void printll(ll x,char split)
{
    if(!x) putchar_unlocked('0');
    if(x < 0) x = -x,putchar('-');
    int c[25],cnt = 0;
    while(x)
    {
        c[++cnt] = x % 10;
        x /= 10;
    }
    for(int i = cnt; i >= 1; i--) putchar_unlocked(c[i] + '0');
    putchar_unlocked(split);
}
```
