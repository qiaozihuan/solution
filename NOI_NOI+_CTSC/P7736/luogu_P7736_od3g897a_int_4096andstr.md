以下的 $n$ 均表示 $n_1$。

设一种方案 $p$ 是一个 $1\sim n$ 的排列，表示起点 $i$ 对应的终点为 $p_i$。

我们不难发现两条路径 $(i,p_i)$ 和 $(j,p_j)$（$i<j$） 的交点的奇偶性只与终点编号的大小关系有关。

证明：

类似于连续函数的交点的奇偶性。

我们考虑将第 $i$ 层的第 $j$ 个点放在平面直角坐标系的 $(i,j)$。

那么我们可以将任意的路径表示为一个有范围的分段函数。（自变量的范围是 $[1,k]$）

例如：若一条路径在第 $i$ 层的顶点为 $a$，在第 $i+1$ 层的顶点为 $b$，则这条路径对应的分段函数 $t(x)$ 在 $x\in[i,i+1]$ 时的表达式为 $t(x)=(b-a)x+(i+1)a-ib~~(x\in[i,i+1])$（当然，每一段的区间端点处的开闭需要讨论一下，不过这不重要）。

并且任意两条路径在整点处无交点。

显然这个函数是连续的。

我们考虑两条路径。
假设它们对应的分段函数分别为 $f(x)$ 和 $g(x)$。

构造辅助函数：$h(x)=f(x)-g(x)$。

则这两条路径的交点即 $h(x)$ 的零点。

由于 $f$ 和 $g$ 是连续的，不难发现 $h$ 也是连续的。

因此若 $h(1)h(n)>0$ 则 $h$ 必然有偶数个零点。

否则 $h$ 必然有奇数个零点。

~~相信学过数学的都不难发现~~。

因为已经保证了 $h(1)<0$，故若 $p_i<p_j$ 则有偶数个交点，否则有奇数个交点。

证毕。

对 $p$ 内的路径两两如此分析可以发现：

一个方案 $p$ 会产生的交点个数和 $\sigma(p)$ 奇偶性相同。其中 $\sigma(p)$ 表示排列 $p$ 的逆序对个数。

因此答案为：
$$
\sum_{p}(-1)^{\sigma(p)}\lambda(p)
$$
其中 $\lambda(p)$ 为满足起点和终点的对应关系是 $p$ 的路径方案数。

但是这并不好求。

我们将合法路径分开计算。

设 $S$ 表示一个合法路径，$p(S)$ 表示 $S$ 对应的起点和终点的对应关系。

则答案为：
$$
\sum_{S}(-1)^{\sigma(p(S))}
$$
观察这个式子，发现如果钦定每条边的边权都是 $1$，这就是LGV引理。

关于LGV引理的证明这里不进行阐述。

设：
$$
M=\begin{bmatrix}
e(1,1) & e(1,2) & \cdots & e(1,n)\\
e(2,1) & e(2,2) & \cdots & e(2,n)\\
\vdots & \vdots & \ddots & \vdots\\
e(n,1) & e(n,2) & \cdots & e(n,n)
\end{bmatrix}
$$
其中 $e(i,j)$ 从第 $1$ 列的第 $i$ 个走到第 $k$ 列的第 $j$ 个的路径条数，由于图是有向无环图，直接 $DP$ 容易求得。

则答案为 $\det(M)$，即 $M$ 的行列式。

复杂度 $\Theta(n^3k)$。

## 参考代码
```cpp
#include <cstdio>
#include <algorithm>
typedef long long ll;
const int N = 205;
const ll Q = 998244353;
int e[N][N][N];
ll _f[N], _g[N];
ll *f = _f, *g = _g;
int m, n;
int _n[N], en[N];
ll a[N][N];
ll qpow(ll p, ll q) {
    ll ans = 1;
    while(q) {
        if(q & 1) ans = ans * p % Q;
        p = p * p % Q;
        q >>= 1;
    }
    return ans;
}
void solve() {
    scanf("%d", &m);
    for(int i = 1; i < m; i++) {
        for(int j = 1; j <= 200; j++) {
            for(int k = 1; k <= 200; k++) {
                e[i][j][k] = 0;
            }
        }
    }
    for(int i = 1; i <= m; i++) scanf("%d", &_n[i]);
    for(int i = 1; i < m; i++) scanf("%d", &en[i]);
    for(int i = 1; i < m; i++) {
        for(int j = 1; j <= en[i]; j++) {
            int u, v;
            scanf("%d%d", &u, &v);
            e[i][u][v] = 1;
        }
    }
    n = _n[1];
    for(int v = 1; v <= n; v++) {
        for(int i = 1; i <= n << 1; i++) g[i] = 0;
        g[v] = 1;
        for(int i = m - 1; i >= 1; i--) {
            for(int j = 1; j <= _n[i]; j++) {
                f[j] = 0;
                for(int k = 1; k <= _n[i + 1]; k++) {
                    if(!e[i][j][k]) continue;
                    f[j] = (f[j] + g[k]) % Q;
                }
            }
            std::swap(f, g);
        }
        for(int i = 1; i <= n; i++) a[i][v] = g[i];
    }
    ll ans = 1;
    for(int i = 1; i <= n; i++) {
        for(int j = i + 1; j <= n; j++) {
            while(a[j][i]) {
                ll w = a[i][i] / a[j][i];
                for(int k = i; k <= n; k++) a[i][k] = (a[i][k] - a[j][k] * w) % Q;
                std::swap(a[i], a[j]); ans *= -1;
            }
        }
    }
    for(int i = 1; i <= n; i++) ans = ans * a[i][i] % Q;
    printf("%lld\n", (ans % Q + Q) % Q);
}
int main() {
    // xyy
    // freopen("in.xyy", "r", stdin);
    // freopen("out.xyy", "w", stdout);
    int T;
    scanf("%d", &T);
    while(T--) solve();
    fclose(stdin);
    fclose(stdout);
    return 0;
}
```
