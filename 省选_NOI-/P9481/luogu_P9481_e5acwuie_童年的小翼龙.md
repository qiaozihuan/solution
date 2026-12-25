评蓝是否有点太低的说（

-------------------

考虑对于每一个点 $u$，计算所有点到它的最短路的和。

- 对于 $u$ 子树内的点，显然不会走第二类道路。将 $u$ 子树内所有点到 $u$ 的最短路的和记为 $g_u$。
- 对于 $u$ 子树外的点，必须走第二类道路。由于第二类道路只由祖先通向儿子，所以对于这些点，想要到达 $u$，必须到达 $u$ 的某个祖先，才能到达 $u$。我们将这样的贡献和记作 $h_u$。

$g_u$ 可以通过一次**树 dp** 进行计算。

难点在于对于 $h_u$ 的计算。我们发现，一个 $u$ 子树外的点 $v$ 想要到达 $u$，必须先到达 $u$ 和 $v$ 的 $\operatorname{lca}$，于是我们可以对于 $u$ 的每个祖先 $t$，计算在 $t$ 子树中而不在 $t$ 的那个子树中包含 $u$ 的儿子的子树中的所有点的贡献。即对于 $t$，计算红圈中的点的贡献。  
[![pPSeA6f.png](https://s1.ax1x.com/2023/07/29/pPSeA6f.png)](https://imgse.com/i/pPSeA6f)  
记这些点到 $t$ 最短路的和为 $f$，数量为 $size$，则这些点对 $h_u$ 的贡献为 $f+size\times \operatorname{dis}(t,u)$，其中 $\operatorname{dis}(t,u)$ 表示 $t$ 到 $u$ 的最短路。

发现我们需要对于每个点，计算它到它的子树内的所有点的最短路。

由题目描述可知，树高为 $n$。

我们假设在计算 $u$ 到子树内的最短路的时候，$u$ 的父亲 $fa$ 已经计算完了，则对于所有 $u$ 子树内的点 $v$，可以先令 $\operatorname{dis}(u,v)=\operatorname{dis}(fa,v)$，即从 $u$ 的祖先，通过第二类边走入 $u$ 子树。然后只考虑 $u$ 子树内的所有点，跑一遍最短路。由于树高为 $n$，所以每个点最多跑 $n$ 次最短路，使用 dijkstra 算法，则总的时间复杂度为 $O(2^n n^2)$。

有一些细节，例如在枚举 $u$ 的 $O(n)$ 个祖先 $t$ 贡献 $h_u$ 的时候，若 $\operatorname{dis}(t,u)=\infty$，即不可达，由于 $\operatorname{dis}(t,u)$ 最开始是从 $t$ 父亲转移过来的，所以从 $t$ 开始的所有祖先都到达不了 $u$，```break``` 即可。

-----------------

赛场 AC 代码

```cpp
#include <bits/stdc++.h>
using namespace std;
namespace Slongod{
using ll = long long;
const int N = 3e5+5 , mod = 998244353;
const ll inf = 0x3f3f3f3f3f3f3f3fll;

int n , m , econt , num;
int a[N] , head[N] , g[N] , h[N] , size[N] , dfn[N] , mx[N] , reid[N] , flag[N] , dep[N];
ll f[20][N];
struct EDGE{int to , nxt , w;}edge[N];
void add(int x , int y , int w){edge[++econt].to = y; edge[econt].nxt = head[x]; edge[econt].w = w; head[x] = econt;}
void dij(int s , ll dis[])
{
    int fa = s/2;
    for (int i = dfn[s]; i <= mx[s]; i++){flag[reid[i]] = 0; dis[reid[i]] = min(f[dep[fa]][reid[i]] + a[s] , inf);}
    priority_queue <pair<ll,int> , vector<pair<ll,int>> , greater<pair<ll,int>>> q;
    q.push(make_pair(0ll , s)); dis[s] = 0;
    while(!q.empty()) {
        int u = q.top().second; q.pop();
        if (flag[u]){continue;} flag[u] = 1;
        for (int i = head[u]; i; i = edge[i].nxt) {
            int v = edge[i].to; ll w = edge[i].w;
            if (dis[v] > dis[u] + w) {
                dis[v] = dis[u] + w;
                q.push(make_pair(dis[v] , v));
            }
        }
        if (u != s) {
            int v = u/2; ll w = a[u];
            if (dis[v] > dis[u] + w) {
                dis[v] = dis[u] + w;
                q.push(make_pair(dis[v] , v));
            }
        }
    }
}
#define ls u*2
#define rs u*2+1
void dfs1(int u)
{
    size[u] = 1; dfn[u] = ++num; reid[num] = u; dep[u] = dep[u/2] + 1;
    if (ls <= n){dfs1(ls); size[u] += size[ls]; g[u] = (1ll * g[u] + g[ls] + 1ll * size[ls] * a[ls] % mod) % mod;}
    if (rs <= n){dfs1(rs); size[u] += size[rs]; g[u] = (1ll * g[u] + g[rs] + 1ll * size[rs] * a[rs] % mod) % mod;}
    mx[u] = num;
}
void dfs2(int u)
{
    int t = u;
    while(t != 1) {
        if (f[dep[t/2]][u] == inf){break;}
        h[u] = (1ll * h[u] + (1ll * g[t/2] - g[t] + mod - 1ll * size[t] * a[t] % mod + mod) % mod + 1ll * (size[t/2] - size[t]) * f[dep[t/2]][u] % mod) % mod;
        t /= 2;
    }
    dij(u , f[dep[u]]);
    if (ls <= n){dfs2(ls);} if (rs <= n){dfs2(rs);}
}
#undef ls
#undef rs
int main()
{
    cin >> n >> m; n = (1 << n) - 1;
    for (int i = 2; i <= n; i++){cin >> a[i];}
    for (int i = 1 , a , b , c; i <= m; i++){cin >> a >> b >> c; add(a , b , c);}
    dfs1(1); memset(f[0] , 0x3f , sizeof(f[0])); dfs2(1);
    int ans = 0;
    for (int i = 1; i <= n; i++){ans = (1ll * ans + g[i] + h[i]) % mod;}
    cout << ans << '\n';
    return 0;
}
}int main()
{
    ios :: sync_with_stdio(0);
    cin.tie(0) , cout.tie(0);
    return Slongod :: main();
}
```
