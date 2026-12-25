# 前置知识
:::info[无穷等比级数求和公式]
$$\sum_{i = 0}^\infty r^i=\frac{1}{1 - r}(|r|<1)$$
:::
:::info[二项式定理]
$$(a+b)^n = \sum_{k=0}^{n} \binom{n}{k} a^{n-k} b^{k}$$
:::
# 思路
设 $Q$ 为在某一天零食不被任何一个小朋友偷吃的概率，则 $Q = \prod_{i = 1}^m(1-p_i)$。  
### 计算期望吃多少份零食
由于 $n$ 份零食是独立的，那么我们可以枚举 $1$ 份零食会在第 $i$ 天被 Ysuperman 做计划的期望。
$$\begin{align*}
ans 
&= n\sum_{i = 1}^\infty P (1 - P)^{i - 1} Q^{i + T - 1}\\
&= nPQ^T\sum_{i = 0}^\infty(1-P)Q\\
&= \frac{nPQ^T}{1 - (1 - P)Q}
\end{align*}$$
### 计算期望在多少天以后吃完零食
考虑枚举在第 $i$ 天零食没有吃完的期望方案数，这与原问题是等价的。则有  
$$\begin{align*}
ans
&= \sum_{i = 1}^T(1 - (1 - Q^{i - 1})^n) + \sum_{i = {T + 1}}^\infty (1 - (1 - (1 - P)^{i - 1 - T}Q^{i - 1})^n)
\end{align*}$$
其中前半部分 $(1-Q^{i - 1})$ 为 $1$ 份零食会在前 $i$ 天被吃掉的期望，$(1 - Q^{i - 1})^n$ 为 $n$ 份零食都会在前 $i$ 天被吃掉的期望，$(1 - (1 - Q^{i - 1})^n)$ 为 $n$ 份零食中存在 $1$ 份零食不会在前 $i$ 天被吃掉的期望，后半部分类似。  
对于前半部分直接枚举即可，对于后半部分有  
$$\begin{align*}
\sum_{i = {T + 1}}^\infty (1 - (1 - (1 - P)^{i - 1 - T}Q^{i - 1})^n
&=\sum_{i = 0}^\infty1 - (1 - (1 - P)^iQ^{i + T})^n \\
&=\sum_{i = 0}^\infty\sum_{j = 1}^n(-1)^{j - 1}\binom{n}{j}((1-P)^iQ^{i+T})^j\\
&=\sum_{j = 1}^n(-1)^{j-1}\binom{n}{j}Q^T\sum_{i = 0}^\infty(1-P)^{ji}Q^{ji}\\
&=\sum_{j = 1}^n\frac{(-1)^{j-1}\binom{n}{j}Q^T}{1-(1-P)^jQ^j}
\end{align*}$$
# 代码
```
#include<iostream>
using namespace std;
#define int long long
#define ll long long
int read() {
	int x=0,f=1;char ch=getchar();
	while (ch<'0'||ch>'9'){if (ch=='-') f=-1;ch=getchar();}
	while (ch>='0'&&ch<='9'){x=x*10+ch-48;ch=getchar();}
	return x*f;
}
const int N = 2e6,M = 1.2e5;
const int mod = 998244353;
int n,m,t;
int P,Q;
int p[N];
int ans1,ans2;
int quick_pow(ll base,int eps) {
    ll ans = 1;
    for (; eps; eps >>= 1) {
        if (eps & 1) ans = ans * base % mod;
        base = base * base % mod;
    }
    return ans;
}
int fac[N],ifac[N];
void init(int n) {
    fac[0] = 1;
    for (int i = 1; i <= n; i++) fac[i] = (ll)fac[i - 1] * i % mod;
    ifac[n]  = quick_pow(fac[n],mod - 2);
    for (int i = n; i >= 1; i--) ifac[i - 1] = (ll)ifac[i] * i % mod;
}
int C(int n,int m) {
    if (n < 0 || m < 0 || n < m) return 0;
    return (ll)fac[n] * ifac[m] % mod * ifac[n - m] % mod;
}
signed main() {
    n = read(),m = read(),t = read();
    P = read();
    Q = 1;
    for (int i = 1; i <= m; i++) {
        p[i] = read();
        Q = (ll)Q * (1 - p[i]) % mod;
    }
    if (Q < 0) Q += mod;
    ans1 = (ll)n * P % mod * quick_pow(Q,t) % mod * quick_pow((1 - (ll)(1 - P) * Q) % mod,mod - 2) % mod;
    if (ans1 < 0) ans1 += mod;
    for (int i = 1; i <= t; i++) {
        ans2 = (ans2 + (1 - quick_pow((1 - quick_pow(Q,i - 1)),n))) % mod;
    }
    init(n);
    for (int j = 1; j <= n; j++) {
        if (j & 1) {
            ans2 = (ans2 + (ll)C(n,j) * quick_pow(Q,j * t) % mod * quick_pow(1 - quick_pow((1 - P) * Q % mod,j),mod - 2)) % mod;
        }
        else {
            ans2 = (ans2 - (ll)C(n,j) * quick_pow(Q,j * t) % mod * quick_pow(1 - quick_pow((1 - P) * Q % mod,j),mod - 2)) % mod;
        }
    }
    if (ans2 < 0) ans2 += mod;
    cout << ans1 << " " << ans2;
    return 0;
}
```
