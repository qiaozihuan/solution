## Part 0 前置知识

$$\mu^2(n) = \sum_{d^2\mid n}\mu(d)$$

证明：

首先考虑枚举的 $d$。

若 $d = a^2m$，则不会产生对求和产生影响。

否则对于没有平方因子的 $d$，则有 $\mu(d) = (-1)^k$。

设 $n = \prod_{i=1}^r {p_i}^{c_i}$。

因为 $d$ 没有平方因子，所以有 $d = \prod_{p \in S} p$。

其中 $S$ 是 $n$ 的某些素数集合，所以 $\mu(d) = (-1)^{|S|}$。

根据条件 $d^2 \mid n$，所以对于 $S$ 中的每个元素 $p$，其要满足 $p^2 \mid n$，即在 $n$ 中对应的整数 $c_i \ge 2$。

设集合 $U = \{p_i\mid c_i\ge 2,i\le r\}$。

所以则有：
$$\begin{aligned}
\sum_{d^2\mid n}\mu(d)
&=\sum_{S\subseteq I}(-1)^{|S|}\\
&= \sum_{k=0}^{|I|}\sum_{\substack{S\subseteq I\\ |S|=k}}(-1)^k \\
&= \sum_{k=0}^{|I|}\binom{|I|}{k}(-1)^k \\
&= (1-1)^{|I|} \\
\end{aligned}$$

当 $I=\varnothing$，则 $n$ 不存在平方因子，即左式 $\mu(n) = 1$，右式 $(1-1)^{|I|}=1$。

当 $I\ne\varnothing$，则 $n$ 存在平方因子，即左式 $\mu(n) = 0$，右式 $(1-1)^{|I|}=0$。

因此：

$$\mu^2(n) = \sum_{d^2\mid n}\mu(d)$$

## Part 1 拆解

首先考虑 $f(n)$，我们发现最小的 $a$ 实际上就是将 $n$ 质因数分解后将所有指数表示为 $2q_i+r_i，r_i\in \{0,1\}$ 的形式，则 $a=p_i^{r_i}$ 一定是最小的 $a$，因为所有带有平方项的都被我们扔给了 $b^2$，看到 $a$ 没有平方项，我们自然想到莫比乌斯函数，则 $a$ 满足 $\mu^2(a) = 1$。

首先答案先拆成前缀相减的形式，设：

$$S(n) = \sum_{i=1}^n f(i)$$

所以答案为 $S(r) - S(l-1)$。

考虑对于每个固定的 $b$，满足 $ab^2\le n，\mu^2(a) = 1$，有哪些 $a$ 满足条件。

则有：
$$ S(n) = \sum_{b=1}^{\left \lfloor  \sqrt{n} \right \rfloor } \sum_{a=1,\mu^(a)=1}^{\left \lfloor \frac{n}{b^2} \right \rfloor}a$$

把 $\mu^2(a)$ 移动到循环中。

$$ S(n) = \sum_{b=1}^{\left \lfloor  \sqrt{n} \right \rfloor } \sum_{a=1}^{\left \lfloor \frac{n}{b^2} \right \rfloor}a \cdot \mu^2(a)$$

再用恒等式展开。

$$ S(n) = \sum_{b=1}^{\left \lfloor  \sqrt{n} \right \rfloor } \sum_{a=1}^{\left \lfloor \frac{n}{b^2} \right \rfloor}a \sum_{d^2\mid a}\mu(d)$$

交换 $d$ 与 $a$ 的求和顺序。

$$ S(n) = \sum_{b=1}^{\left \lfloor  \sqrt{n} \right \rfloor } \sum_{d=1}^{\sqrt{\left \lfloor \frac{n}{b^2} \right \rfloor}}\mu(d)\sum_{a\le \left \lfloor \frac{n}{b^2} \right \rfloor，d^2\mid a} a$$

再令 $d^2k=a$，枚举 $k$。

$$ S(n) = \sum_{b=1}^{\left \lfloor  \sqrt{n} \right \rfloor } \sum_{d=1}^{\sqrt{\left \lfloor \frac{n}{b^2} \right \rfloor}}\mu(d)\sum_{d^2k\le \left \lfloor \frac{n}{b^2} \right \rfloor} d^2k$$

提出 $d^2$。

$$ S(n) = \sum_{b=1}^{\left \lfloor  \sqrt{n} \right \rfloor } \sum_{d=1}^{\frac{\left \lfloor \sqrt{n} \right \rfloor}{b}}\mu(d)d^2 T(\left \lfloor \frac{n}{(bd)^2} \right \rfloor)$$

其中 $T(n) = \frac{n(n+1)}{2}$。

令 $k = bd$，则只有 $\left \lfloor \frac{n}{k^2} \right \rfloor \ge 0$ 时有贡献，得到 $k \le \left \lfloor \sqrt{n} \right \rfloor$，则有 $d = \frac{k}{b}$，可得：

$$ S(n) = \sum_{k=1}^{\sqrt{n}}T\left(\left\lfloor\frac{n}{k^2}\right\rfloor\right)\sum_{b|k}\left (\frac{k}{b}\right)^2\mu\left(\frac{k}{b}\right)$$

令 $d = \frac{k}{b}$。

$$ S(n) = \sum_{k=1}^{\sqrt{n}}T\left(\left\lfloor\frac{n}{k^2}\right\rfloor\right)\sum_{d|k}d^2\mu(d)$$

设内层循环为 $h(d) = \sum_{d|n}d^2\mu(d)$，则有：

$$ S(n) = \sum_{k=1}^{\sqrt{n}}T\left(\left\lfloor\frac{n}{k^2}\right\rfloor\right)h(k)$$

至此，我们完成了第一步转化。

## Part 2 Dirichlet卷积
考虑快速计算 $h$。

因为 $\mu$ 是积性的，$d^2$ 也是积性的，所以 $\mu(d) d^2$ 也是积性的。

考虑Dirichlet卷积，设有 $f(d) = \mu(d) d^2，g(n/d)=1$，则有 $h=g*f$，可得 $h$ 也是积性函数。

考虑 $n = \prod_{i=1}^r p_i^{c_i}$。

因为 $h$ 是积性函数，则有 $h(n)=\prod_{i=1}^r h(p_i^{c_i})$，即我们只需要考虑所有质数次幂的 $h$ 值就可以得到所有 $h$ 了。

设 $h(p^c) = \sum_{d|p^c}\mu(d)d^2$。

$p^c$ 因子只有 $1,p^1,p^2 \cdots p^{c-1},p^c$。

其中若指数大于等于 $2$，则 $\mu(d) = 0$，可以忽略。

列出剩余的式子：

$$h(p^c)=\mu(1)\cdot1^2+\mu(p)\cdot p^2$$

又 $\mu(p)=1,\mu(p)=-1$，所以有：

$$h(p^c)=(1-p^2)$$

我们就可以得到 $h$ 了。

$$h(n) = \sum_{p|n}(1-p^2)$$
特别的，当 $n=1$ 时，$h(1) = 1$。

外层 $k$ 的范围只有 $\sqrt{n}\le 1e6$，可以线性筛，所以用线性筛维护 $h$ 即可。

## Part 3 优化
此时实际上已经可以过了，时间复杂度为 $\text{O}(q\sqrt{n})\approx 5e8$，在4s时限下可过，但我们还可以更快，考虑到 $\left\lfloor\frac{n}{k^2}\right\rfloor$ 在很多地方相同，所以可以整除分块。

令 $x = \left\lfloor\frac{n}{k^2}\right\rfloor$，所以对于相同的 $x$，它的贡献为：

$$T\left(x\right)\sum_{k'=k}h(k')$$

其中 $\sum_{k'=k}h(k')$ 可以线性筛后直接前缀和。

考虑每段 $x$ 的能覆盖的区间。

$x = \left\lfloor\frac{n}{k^2}\right\rfloor$ 等价于 $x \le \frac{n}{k^2} < x + 1$。

变形得 $\sqrt{\frac{n}{x+1}} <  k \le \sqrt{\frac{n}{x}}$。

又因为 $k$ 是整数，所以上界为 $\left\lfloor\sqrt{\frac{n}{x}}\right\rfloor$。

分析下时间复杂度，以 $k = n^{\frac{1}{3}}$ 为界，若 $k' \le n^{\frac{1}{3}}$，再慢也不可能比 $n^{\frac{1}{3}}$ 慢。

若 $k' \ge n^{\frac{1}{3}}$，则取值种类数不超过 $\sqrt{\frac{n}{k}} \le n^{\frac{1}{3}}$，也是对的。

综上，时间复杂度 $\text{O}(qn^{\frac{1}{3}})$。


:::info[代码]
```cpp
#include<bits/stdc++.h>
#define ll long long
using namespace std;
const int mod = 998244353, V = 1e6 + 5, inv2 = (mod + 1) >> 1;
int q, cnt, p[V];
ll h[V], l, r;
bool isp[V];
void init(){
    h[1] = 1;
    for(int i = 2; i < V; i++){
        if(!isp[i]) h[i] = (1 - 1ll * i * i % mod + mod) % mod, p[++cnt] = i;
        for(int j = 1; j <= cnt && 1ll * p[j] * i < V; j++){
            isp[i * p[j]] = 1;
            if(i % p[j] == 0){
                h[i * p[j]] = h[i]; //h(m*p^k) = h(m) * h(p^k) = h(m) * h(p^(k-1)) = h(i) (k > 2)
                break;
            }
            h[i * p[j]] = h[p[j]] * h[i] % mod;
        }
    }
    for(int i = 1; i < V; i++) h[i] = (1ll * h[i] + h[i - 1]) % mod;
}
int T(ll n){
    return 1ll * (n % mod) * ((n + 1) % mod) % mod * inv2 % mod;
}
int solve(ll n){
    if(n == 0) return 0;
    ll res = 0;
    for(int l = 1, r; 1ll * l * l <= n; l = r + 1){
        ll k = n / (1ll * l * l);
        r = sqrt(n / k);
        res = (1ll * res + T(k) * (h[r] - h[l - 1] + mod) % mod + mod) % mod;
    }
    return res;
}
signed main(){
    cin.tie(0)->sync_with_stdio(0);
    cin >> q;
    init();
    while(q--){
        cin >> l >> r;
        cout << (solve(r) - solve(l - 1) + mod) % mod << '\n';
    }
    return 0;
}
```
:::
