## P9896 [ICPC2018 Qingdao R] Sub-cycle Graph

[题目传送门](https://www.luogu.com.cn/problem/P9896)

### 分析

---

一道数学题。一个连接 $n$ 个点的环包含 $m$ 条边的子图中，一定包含 $k=n-m$ 个连通分量，其中每个连通分量要么是一个点，要么是包含多个点的一条链，则问题转化成把 $n$ 个顶点划分成 $k$ 个连通分量的方案数。我们可以对所有点进行染色，将同一连通分量中的点染成相同的颜色，则问题转化成将 $n$ 个点染成 $k$ 种染色的方案数（注意是带权的方案数，因为将一些点染成相同的颜色的方法有多种）。

用 $k$ 种颜色给 $n$ 个点染色的生成函数(指数型)为：

$$f(x)=\sum^k_{i=1} \frac{a_i}{i!} x^i,a_i=\left\{\begin{aligned}&1,i=1 \\&\frac{i!}2,i>1 \\\end{aligned}\right.$$

上式化简得：

$$f(x)=\frac 1 2(2x+x^2+x^3+\ldots+x^k)=\frac 1 2x(\frac{1-x}{2-x})$$

则答案的生成函数为：

$$[f(x)]^k=\frac 1 {2^k}x^k(2-x)^k\frac 1 {(1-x)^k}$$

所求的结果即为上式中 $x^n$ 项的系数乘上 $n!$ 再除以 $k!$。

其中 $(2-x)^k$ 中项的系数可以用二项式定理求，而后面的 $\frac 1 {(1-x)^k}$ 比较特殊，与这个函数相乘，相当于对整个多项式求了 $k$ 次前缀和，自己算一算就会发现，求 $k$ 次前缀和后第 $n$ 项的系数为

$$\sum^n_{i=0} C^{k-1}_{k-1+n-i}a_i$$

因此时间复杂度为 $O(n)$。

注：

- $k=0$ 和 $k<0$ 的情况要特殊处理。

### Code：

```cpp
#include<bits/stdc++.h>
#define ll long long
using namespace std;
const ll N = 1e5 + 10, INF = 0x3f3f3f3f, mod = 1e9 + 7;
ll a[N], n, k, f[N], invf[N], inv[N], ans, invp2[N], T;
ll C(ll a,ll b) {
    return f[a] * invf[b] % mod * invf[a - b] % mod;
}
int main() {
    f[0] = invf[0] = f[1] = invf[1] = 1, inv[1]=1;
    for(ll i = 2; i < N; ++i) {
        inv[i] = (mod - mod / i) * inv[mod % i] % mod;
        f[i] = f[i - 1] * i % mod;
        invf[i] = invf[i - 1] * inv[i] % mod;
    }
    invp2[0] = 1;
    for(ll i = 1; i < N; ++i)
        invp2[i] = invp2[i - 1] * inv[2] % mod;
    cin >> T;
    while(T--){
        cin >> n >> k;
        k = n - k;
        if(k < 0)
            ans = 0;
        else if(k == 0)
            ans = f[n - 1] * inv[2] % mod;
        else {
            ans = 0;
            for(ll i = 0; i <= n; ++i)
            a[i] = 0;
            for(ll i = 0; i <= k && i + k <= n; ++i) {
                a[i + k] = C(k, i) * invp2[i] % mod;
                if(i & 1)
                    a[i + k] = -a[i + k];
            }
            for(ll i = 0; i <= n; ++i)
                ans = (ans + C(k - 1 + n - i, k - 1) * a[i]) % mod;
            ans = (ans * f[n] % mod * invf[k] % mod + mod) % mod;
        }
        cout << ans << endl;
    }
    return 0;
}
```
