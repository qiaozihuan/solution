> 给你一棵大小为 $n$ 的树，需要给每个节点涂色 $1\sim n$，使得以下操作最多能进行 $n-1$ 次：
>
> - 选择一对颜色 $(A,B)$ 满足：
>   - $|A-B|=1$；
>   - 存在一条树边连接一个颜色为 $A$ 的节点和一个颜色为 $B$ 的节点；
> - 将所有 $A$ 颜色的节点的颜色改为 $B$ 颜色。
>
> 对方案数计数，结果对 $998244353$ 取模。
>
> $n\le 2000$。

操作序列可以刻画成对 $(1,2),(2,3),\dots,(k,k+1)$ 进行操作，然后再对 $(n,n-1),(n-1,n-2),\dots,(k+2,k+1)$ 进行操作，最后留下来的是 $k+1$。

先考虑计算外部的计数：那么所有颜色为 $1\sim k+1$ 的点一定构成一个连通块，$k+2,n$ 也构成一个连通块，且最后一次合并一定是对 $(k+2,k+1)$ 这条边进行操作的，考虑枚举断开的边 $(k+1,k+2)$，然后本质上是对两个连通块计数。

再计算内部的计数：考虑刻画一下合并 $1\sim k+1$ 的条件是，对于颜色 $\forall i\in [2,k+1]$，$\exists j\in [1,k+1]$，使得 $i,j$ 之间有边。

然后就很神秘，注意到上述性质和以下性质「$\forall i\in [2,k+1]$，$\exists j\in [1,i-1]$，使得 $i,j$ 之间有边」是等价的。考虑以 $1$ 为根，每个点只会连向颜色编号比它小的点，可以刻画成对这棵树进行任意顺序的 BFS，每次遍历到一个新点就附上目前没附上的最小颜色，这和原条件是双射的。**转换一下，这个东西就是拓扑序计数啊！**

对于 $k+2\sim n$ 是同理的，不再赘述。

考虑去对树上拓扑序计数，记 $f_i$ 表示 $i$ 子树内的拓扑序方案数，则有转移： 
$$
f_i=\prod\limits_{j\in son_i} f_j\times\dbinom{siz_i-1}{siz_{j_1}}\dbinom{siz_i-siz_{j_1}-1}{siz_{j_2}}\dots\dbinom{siz_{j_m}}{siz_{j_m}}=\prod_{j\in son_i}f_j\times \frac{(siz_i-1)!}{\prod siz_j!}=(siz_i-1)!\prod \frac{f_j}{siz_j!}
$$

然后对这个东西进行转移是 $O(n)$ 的，你需要枚举断边和根，复杂度为 $O(n^3)$。

我们继续将上述式子化简，记 $g_i=\frac{f_i}{siz_i!}$：
$$
f_i=(siz_i-1)!\prod \frac{f_j}{siz_j!}=siz_i!\times \frac{1}{siz_i}\prod \frac{f_j}{siz_j!}\\

g_i=\frac{1}{siz_i}\prod\limits_{j\in son_i} g_j=\prod\limits_{j\in subtree(i)} \frac{1}{siz_j}
$$
然后有：
$$
f_i=siz_i!\times \prod\limits_{j\in subtree(i)} \frac{1}{siz_j}
$$
考虑对 $f$ 进行换根 DP，对于 $x\to y$，其中 $y$ 是 $x$ 的儿子，则换根后只有 $x,y$ 的大小会变化，记整个连通块大小为 $m$，$h_x$ 表示 $x$ 为该连通块的根的答案，则有：

$$
siz_x\to m-siz_y\\
siz_y\to m\\
h_y=h_x\times \frac{(m-siz_y)}{m}\times\frac{m}{siz_y}=h_x\times \frac{(m-siz_y)}{siz_y}
$$

答案即为 $\sum 2h_uh_y$，有 $2$ 倍的原因是因为 $u$ 子树内可以赋最小的也可以赋最大的，方案 $\times 2$。

但这样会算重，例如最后一步剩 $a-x-b$ 的结构，这样的话如果「先和 $a-x$ 再和 $x-b$」和「先和 $x-b$ 再和 $a-x$」均为合法方案，我们的方法会算 $2$ 次，因此需要减去 $x$ 的合法答案，不难发现减去的答案就是度数为 $2$ 的所有点的贡献和，因此答案即为：
$$
\sum\limits 2h_uh_v-\sum\limits_{deg_x=2,(a,x)\in E,(b,x)\in E} 2h_ah_b
$$
时间复杂度 $O(n^2)$。

:::info[代码]
```cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long
const int N = 2005;
const int mod = 998244353;
struct Edge {
    int x, id;
};
int n, deg[N], a[N], b[N], cnt;
int siz[N], f[N], h[N], fac[N], inv[N];
int m, col[N], ans;
int sa[N], sb[N];
vector<Edge> edge[N];
int qpow(int x, int y) {
    int res = 1;
    while(y) {
        if(y & 1) {
            (res *= x) %= mod;
        }
        (x *= x) %= mod;
        y >>= 1;
    }
    return res;
}
void dfs(int x, int fa, int c) {
    siz[x] = 1, f[x] = 1, col[x] = c;
    for(auto [y, id] : edge[x]) {
        if(id != cnt && y != fa) {
            dfs(y, x, c);
            siz[x] += siz[y];
            (f[x] *= f[y]) %= mod;
            (f[x] *= inv[siz[y]]) %= mod;
        }
    }
    (f[x] *= fac[siz[x] - 1]) %= mod;
}
void exdfs(int x, int fa) {
    for(auto [y, id] : edge[x]) {
        if(id != cnt && y != fa) {
            int k = m - siz[y];
            h[y] = h[x] * siz[y] % mod * fac[k - 1] % mod * inv[k] % mod;
            exdfs(y, x);
        }
    }
}
signed main() {
    cin >> n;
    if(n == 1) {
        cout << 1 << '\n';
        return 0;
    }
    fac[0] = 1;
    for(int i = 1; i <= n; i++) {
        fac[i] = fac[i - 1] * i % mod;
    }
    inv[n] = qpow(fac[n], mod - 2);
    for(int i = n - 1; i >= 0; i--) {
        inv[i] = inv[i + 1] * (i + 1) % mod;
    }
    for(int i = 1; i < n; i++) {
        cin >> a[i] >> b[i];
        edge[a[i]].push_back({b[i], i});
        edge[b[i]].push_back({a[i], i});
        deg[a[i]]++;
        deg[b[i]]++;
    }
    for(cnt = 1; cnt < n; cnt++) {
        dfs(a[cnt], 0, 1);
        h[a[cnt]] = f[a[cnt]];
        dfs(b[cnt], 0, 2);
        h[b[cnt]] = f[b[cnt]];
        m = siz[a[cnt]];
        exdfs(a[cnt], 0);
        m = siz[b[cnt]];
        exdfs(b[cnt], 0);
        int suma = 0, sumb = 0;
        for(int i = 1; i <= n; i++) {
            if(col[i] == 1) {
                (suma += h[i]) %= mod;
            }
            else {
                (sumb += h[i]) %= mod;
            }
        }
        sa[cnt] = suma;
        sb[cnt] = sumb;
        ans = (ans + 2 * suma * sumb % mod) % mod;
    }
    for(int x = 1; x <= n; x++) {
        if(deg[x] == 2) {
            int res = 2;
            for(auto [y, id] : edge[x]) {
                if(a[id] == x) {
                    (res *= sb[id]) %= mod;
                }
                else {
                    (res *= sa[id]) %= mod;
                }
            }
            ans = (ans - res + mod) % mod;
        }
    }
    cout << ans << '\n';
    return 0;
}

```
:::
