## 思路
考虑某一个连通块 $S$，记 $f(S,\varepsilon)=\displaystyle\prod_{v\in S}(a_v+\varepsilon)$，而 $g(x,\varepsilon)=\displaystyle\sum_{\lvert S\rvert=x}f(S,\varepsilon)$。

显然，对于每一个 $\varepsilon$，可以以 $O(n^2)$ 的时间树上背包得出 $g(x,\varepsilon)$。所以枚举 $x$，求 $\displaystyle\sum_{x=1}^ng(x,x)$ 即为答案，时间复杂度 $O(n^3)$。无法通过此题。

不妨记 $\varepsilon=kU+r$，那么：

$$
\begin{aligned}
f(S,\varepsilon)&=\prod_{v\in S}(a_v+kU+r)\\
&=\sum_{i=0}^{\lvert S\rvert}\sum_{T\subset S,\lvert S\rvert-\lvert T\rvert=i}(kU)^i\prod_{v\in T}(a_v+r)\\
&\equiv\sum_{i=0}^{V-1}k^i\sum_{T\subset S,\lvert S\rvert-\lvert T\rvert=i}U^i\prod_{v\in T}(a_v+r)\pmod{U^V}
\end{aligned}
$$

所以 $f(S,kU+r)$ 在模 $U^V$ 意义下是关于 $k$ 的 $V-1$ 次多项式，所以 $g(x,kU+r)$ 也是。

考虑按模 $U$ 的余数 $r$ 分类，先 $O(n^2)$ DP 求出 $g(x,r),g(x,U+r),\dots,g(x,(V-1)U+r)$，然后便可以插值求出 $g(x,kU+r)$。

问题是模数不一定有逆元，我不会用拉插求解。但是翻看 OI-wiki 可以发现连续点值的牛顿插值公式：

$$f(k)=\sum_{i=1}^n\binom{k-1}{i-1}\sum_{j=1}^i(-1)^{i+j}\binom{i-1}{j-1}f(j)$$

这个东西显然不需要除法，也就不需要逆元了。

总的来说，只要对 $O(UV)$ 个 $\varepsilon$ 求 $g(x,\varepsilon)$，剩余的全部是 $O(V^2)$ 插值，不是复杂度瓶颈，总时间复杂度 $O(n^2UV)$。

## 代码
```cpp
#include <bits/stdc++.h>
#define ll long long

using namespace std;

const int maxn = 2005;

int n, U, V;
int head[maxn], nxt[maxn << 1], to[maxn << 1], cnt = 0;
int siz[maxn];
ll p, F[10][maxn], dp[maxn][maxn];
int a[maxn], C[maxn][10];

static inline void match(int u, int v){
    nxt[++ cnt] = head[u]; to[cnt] = v, head[u] = cnt;
}
static inline void dfs(int x, int v){
    siz[x] = 1;
    dp[x][0] = 1, dp[x][1] = a[x] + v;
    for(int i = 2; i <= n; ++ i) dp[x][i] = 0;
    for(int i = head[x]; i; i = nxt[i]){
        int j = to[i];
        dfs(j, v);
        for(int k = siz[x]; k >= 1; -- k) for(int l = siz[j]; l >= 1; -- l) dp[x][k + l] += dp[x][k] * dp[j][l];
        siz[x] += siz[j];
        for(int k = 1; k <= siz[x]; k ++) dp[x][k] %= p;
    }
}
static inline int read(){
    int x = 0;
    char c = getchar();
    while(!isdigit(c)) c = getchar();
    while(isdigit(c)) x = (x << 3) + (x << 1) + (c ^ 48), c = getchar();
    return x;
}

int main(){
    freopen("1.in", "r", stdin);
    n = read(), U = read(), V = read();
    p = 1;
    for(int i = 1; i <= V; ++ i) p *= U;
    C[0][0] = 1;
    for(int i = 1; i <= n; ++ i){
        C[i][0] = 1;
        for(int j = 1; j <= min(i, V); j ++) C[i][j] = (C[i - 1][j - 1] + C[i - 1][j]) % p;
    }
    for(int i = 2; i <= n; ++ i) match(read(), i);
    for(int i = 1; i <= n; ++ i) a[i] = read();
    ll ans = 0;
    for(int x = 0; x < U; ++ x){
        for(int i = 0; i < V && i * U + x <= n; ++ i){
            int m = i * U + x;
            dfs(1, m);
            for(int j = x; j <= n; j += U){
                for(int y = 1; y <= n; ++ y) F[i][j] += dp[y][j];
                F[i][j] %= p;
            }
            ans += F[i][m];
        }
        int m = V * U + x;
        for(int i = V; m <= n; ++ i, m += U){
            ll res = 0;
            for(int q = 0; q < V; ++ q){
                ll res1 = 0;
                for(int w = 0; w <= q; ++ w){
                    if((q + w) & 1) res1 -= C[q][w] * F[w][m];
                    else res1 += C[q][w] * F[w][m];
                }
                res += res1 % p * C[i][q];
            }
            ans += res % p;
        }
    }
    printf("%lld\n", (ans % p + p - n % p) % p);
    return 0;
}
```
