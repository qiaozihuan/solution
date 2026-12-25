声明：本篇题解中 AI 参与了较复杂数学公式的排版，保证人类贡献远大于 AI 贡献。

2026/11/20 upd 1：优化了生成函数做法的表述。

好像目前的题解里没有比较纯的推式子做法，我来讲一个。

## 分析

### 初步转化

记前 $t$ 回合后颜色 $i$ 出现 $c_i$ 次，最小值 $B_t = \min_i c_i$，达到最小值的颜色有 $m$ 个。


第 $t+1$ 回合，AN 在 $m$ 个最小色中均匀猜一个，猜中某个具体颜色 $g$ 的概率是 $\frac{1}{m}$；该颜色还剩 $n-c_g$ 个球，总共剩 $nk-t$ 个球。故

$$\Pr(\text{猜对}) = \frac{1}{m} \sum_{g} \frac{n-c_g}{nk-t} = m \cdot \frac{1}{m} \cdot \frac{n-B_t}{nk-t} = \frac{n-B_t}{nk-t}$$

我们发现 $m$ 全消掉了，只用管 $B_t$ 即可。

显然：

$$\text{Ans} = \sum_{t=0}^{nk-1} \frac{n - \mathbb{E}[B_t]}{nk-t}$$

根据随机变量拆贡献的套路做法，我们得到：

$$\mathbb{E}[B_t] = \sum_{b=1}^{n} \Pr(B_t \ge b) \quad \Rightarrow \quad n - \mathbb{E}[B_t] = \sum_{b=1}^{n} \left(1 - \Pr(B_t \ge b)\right)$$

### 计算概率


接下来只需要计算 $\Pr(B_t \ge b)$。

定义：

$$D_{b,m,s} = \sum_{\substack{c_1 + \cdots + c_m = s \\ c_1,\dots,c_m \ge b}} \prod_{i=1}^{m} \binom{n}{c_i}$$

即从 $m$ 种颜色（每种 $n$ 个球）中取 $s$ 个球、且这 $m$ 种颜色每种都至少取 $b$ 个的方案数。立即有 $D_{b,m,s} = 0$（当 $s < mb$）与 $D_{n,m,mn} = 1$。

套 $D_{b,m,s}$ 的定义直接数：

$$\Pr(B_t \ge b) = \frac{D_{b,k,t}}{\binom{nk}{t}}$$

于是

$$\text{Ans} = \sum_{t=0}^{nk-1} \frac{1}{nk-t} \left( n - \sum_{b=1}^{n} \frac{D_{b,k,t}}{\binom{nk}{t}} \right)$$

这就是我们推出来的式子。

### 快速计算 $D_{b,m,s}$

回到 $D_{b,m,s}$ 的定义式，发现这个式子不能硬算。注意到：

$$\sum_{c \ge b} \binom{n}{c} x^c = \sum_{c \ge b-1} \binom{n}{c} x^c - \binom{n}{b-1} x^{b-1}$$

相邻阈值只差一个单项式，方便进行二项式展开。显然 $D_{b,m,s}$ 也可写成 $[x^s] P_b(x)^m$，其中 $P_b(x) = \sum_{c \ge b} \binom{n}{c} x^c$，把上面的式子 $P_{b-1} = P_b + \binom{n}{b-1}x^{b-1}$ 进行二项式展开即可得到：


$$
\begin{aligned}
D_{b-1,m,s}
&=[x^s]P_{b-1}(x)^m\\
&=[x^s]\left(P_b(x)+\binom{n}{b-1}x^{b-1}\right)^m\\
&=[x^s]\sum_{i=0}^{m}\binom{m}{i}\left(\binom{n}{b-1}x^{b-1}\right)^iP_b(x)^{m-i}\\
&=\sum_{i=0}^{m}\binom{m}{i}\binom{n}{b-1}^i[x^{s-i(b-1)}]P_b(x)^{m-i}\\
&=\sum_{i=0}^{m}\binom{m}{i}\binom{n}{b-1}^iD_{b,m-i,s-i(b-1)}.
\end{aligned}
$$

也有不用生成函数的方法，考虑组合意义：

把「$m$ 种颜色都至少取 $b-1$ 个」按**恰有 $i$ 种颜色只取到 $b-1$ 个**分类，剩下的颜色显然个数要 $\ge b$；每个合法选法中这个颜色集合唯一确定，因此不重不漏：

$$D_{b-1,m,s} = \sum_{i=0}^{m} \binom{m}{i} \binom{n}{b-1}^{i} D_{b,m-i,s-i(b-1)}$$

其中 $\binom{m}{i}$ 挑出这 $i$ 种颜色，$\binom{n}{b-1}^{i}$ 让它们各取 $b-1$ 个球，共占 $i(b-1)$ 个球，其余 $m-i$ 种颜色仍要求至少 $b$ 个。

递推计算这个式子，起点取 $b = n$：此时 $D_{n,m,mn} = 1$，其余为 $0$。从 $b = n$ 递减到 $b = 1$，每层用 $D_{b,k,t}$ 代入答案式；层内 $m$ 需倒序原地更新，因为算 $D_{b-1,m,\cdot}$ 只读取更小的 $m$。

时间复杂度 $O(n^2k^3)$，卡卡能过。

## 代码

```cpp
#include <bits/stdc++.h>
#define int long long
#define loop(i, a, b) for(int i = (a) ; i <= (int)(b) ; i++)
#define rloop(i, a, b) for(int i = (a) ; i >= (int)(b) ; i--)
#define chkmax(a, b) (a = max(a, (b)))
#define chkmin(a, b) (a = min(a, (b)))
#define mid (((l) + (r)) >> 1)
#define lowbit(x) ((x) & (-(x)))
using namespace std;
typedef long long ll;
typedef unsigned long long ull;
const int N = 8e2 + 5;
const int K = 1e1 + 5;
const int M = N * K;
const int mod = 998244353;
int n, k, fact[M], invfact[M], invnum[M], dp[K][M], deg[K], tmp[M], smC[K][K];
int fpow(int a, int b) {
    int res = 1;
    for(a %= mod ; b ; (b >>= 1), (a *= a) %= mod) if(b & 1) (res *= a) %= mod;
    return res;
}
int C(int n, int m) {
    if(m < 0 || m > n) return 0;
    return fact[n] * invfact[m] % mod * invfact[n - m] % mod;
}
void init_fact(int n) {
    fact[0] = 1;
    loop(i, 1, n) fact[i] = fact[i - 1] * i % mod;
    invfact[n] = fpow(fact[n], mod - 2);
    rloop(i, n, 1) invfact[i - 1] = invfact[i] * i % mod;
    loop(i, 1, n) invnum[i] = fact[i - 1] * invfact[i] % mod;
}
void solve() {
    cin >> n >> k;
    int nk = n * k;
    init_fact(nk);
    loop(i, 0, k) { smC[i][0] = 1; loop(j, 1, i) smC[i][j] = (smC[i - 1][j - 1] + smC[i - 1][j]) % mod; }
    loop(m, 0, k) { deg[m] = 0; loop(t, 0, nk) dp[m][t] = 0; }
    dp[0][0] = 1;
    loop(m, 1, k) dp[m][m * n] = 1, deg[m] = m * n;
    int H = 0;
    loop(s, 1, nk) (H += invnum[s]) %= mod;
    int ans = 0;
    rloop(b, n, 1) {
        int sum = H;
        loop(t, k * b, nk - 1) {
            int q = dp[k][t] * fact[t] % mod * fact[nk - t] % mod * invfact[nk] % mod;
            (sum -= q * invnum[nk - t]) %= mod;
        }
        (ans += sum) %= mod;
        if(b == 1) break;
        int cb = C(n, b - 1), sh = b - 1, pw[K];
        pw[0] = 1;
        loop(i, 1, k) pw[i] = pw[i - 1] * cb % mod;
        rloop(m, k, 1) {
            int nd = deg[m];
            loop(i, 1, m) chkmax(nd, deg[m - i] + i * sh);
            loop(t, 0, nd) tmp[t] = 0;
            loop(t, 0, deg[m]) tmp[t] = dp[m][t];
            loop(i, 1, m) {
                int mul = smC[m][i] * pw[i] % mod, off = i * sh;
                loop(t, 0, deg[m - i]) (tmp[t + off] += mul * dp[m - i][t]) %= mod;
            }
            loop(t, 0, nd) dp[m][t] = tmp[t];
            deg[m] = nd;
        }
    }
    ans %= mod;
    if(ans < 0) ans += mod;
    cout << ans << '\n';
}
signed main() {
    ios::sync_with_stdio(false), cin.tie(0), cout.tie(0);
    // int t; cin >> t; while(t--)
    solve();
    return 0;
}
```
