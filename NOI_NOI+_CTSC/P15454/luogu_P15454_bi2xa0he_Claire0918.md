我们首先注意到一个点 $u$ 一定是被其祖先（当然可以是自己）$x$ 照亮的，否则将 $x$ 换成 $\operatorname{lca}(x, u)$ 显然不劣。我们考虑在 $x$ 算子树内被照亮的代价，设 $f_{u, i, j}$ 表示考虑 $u$ 子树，$u$ 已经漂流过了 $i$ 次，最深的还没被照亮的点离 $u$ 的距离为 $j$ 的最小代价。由于到达 $u$ 儿子的每次漂流都会经过 $u$，于是考虑合并儿子，有
$$
f'_{u, i + k, j} \gets f_{u, i, x} + f_{v, k, y}(x, y \leq j)
$$
初始时有 $f_{u, 0, 0} = 0$。随后将 $f_{u}$ 整体拔高一层，即 $f_{u, i, j} \gets f_{u, i, j - 1}$。

我们接下来考虑在 $u$ 做若干次操作覆盖未被覆盖的点，我们知道想要覆盖深度为 $j$ 的需要 $j$ 次漂流，而 $u$ 已经进行了 $i$ 次，所以还需要 $\max\{0, j - i\}$ 次，每次都可以选在 $u$ 子树内 $c_x$ 最小的点结束漂流，所以 $f_{u, j, 0} \gets f_{u, i, j} + \max\{0, j - i\} \times \min \{c_x\}$。

我们想到 $u$ 子树内最多只需要 $siz_u$ 次操作就可以点亮每个点，所以 $i$ 这一维是 $\mathcal{O}(siz_u)$ 的，前两维就是 $\mathcal{O}(n^2)$ 的，整体即为 $\mathcal{O}(n^3)$。

注意恰当实现控制代码使用的空间大小。

Code：
```cpp
#include<bits/stdc++.h>
#define mem(a, v) memset(a, v, sizeof(a))

using namespace std;

const int maxn = 700 + 10;

struct{
    int v, nex;
} edge[maxn];

int n;
long long res = 1e18;
int a[maxn], siz[maxn];
long long tmp[maxn][maxn];
int head[maxn], top = 0;

inline void add(int u, int v){
    edge[++top].v = v, edge[top].nex = head[u], head[u] = top;
}

inline vector<vector<long long> > dfs(int u){
    vector<vector<long long> > f;
    for (int i = 0; i <= siz[u]; i++){
        f.push_back(vector<long long>(siz[u] + 1, 1e18));
    }
    siz[u] = 1, f[0][0] = 0;
    for (int i = head[u]; i; i = edge[i].nex){
        const int v = edge[i].v;
        const auto g = dfs(v);
        for (int j = 0; j <= siz[u]; j++){
            for (int k = 0; k <= siz[v]; k++){
                for (long long x = 0, pre1 = f[j][x], pre2 = g[k][x]; x <= siz[u] + siz[v]; pre1 = min(pre1, f[j][++x]), x <= siz[v] && (pre2 = min(pre2, g[k][x]))){
                    tmp[j + k][x] = min(tmp[j + k][x], pre1 + pre2);
                }
            }
        }
        siz[u] += siz[v];
        for (int j = 0; j <= siz[u]; j++){
            for (int k = 0; k <= siz[u]; k++){
                f[j][k] = tmp[j][k], tmp[j][k] = 1e18;
            }
        }
    }
    for (int i = 0; i <= siz[u]; i++){
        for (int j = siz[u]; j; j--){
            f[i][j] = f[i][j - 1];
        }
        f[i][0] = 1e18;
    }
    for (int i = 0; i <= siz[u]; i++){
        for (int j = 0; j <= siz[u]; j++){
            f[i][0] = min(f[i][0], f[j][i] + (long long)max(0, i - j) * a[u]);
        }
    }
    return f;
}

int main(){
    scanf("%d", &n), mem(tmp, 0x3f);
    for (int i = 2; i <= n; i++){
        int fa;
        scanf("%d", &fa), add(fa, i);
    }
    for (int i = 1; i <= n; i++){
        scanf("%d", &a[i]);
    }
    for (int u = n; u; u--){
        siz[u] = 1;
        for (int i = head[u]; i; i = edge[i].nex){
            const int v = edge[i].v;
            a[u] = min(a[u], a[v]), siz[u] += siz[v];
        }
    }
    const auto f = dfs(1);
    for (int i = 0; i <= n; i++){
        res = min(res, f[i][0]);
    }
    printf("%lld", res);

return 0;
}
```
