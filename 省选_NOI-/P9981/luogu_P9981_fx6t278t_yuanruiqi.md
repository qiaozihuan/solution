DAG 最长路是容易的，考虑归纳地求出字典序排名和答案。先按照最长路长度将点分层，并只保留连接相邻层的边。按从小到大处理每个层级，最小层级没有出边，显然字典序排名相同。接下来考虑推导出下一层。具体的，对于 $u$，枚举出边 $(u,v)$，按照边权为第一关键字，$v$ 在上一层的排名为第二关键字排序，即可得到 $u$ 的最佳转移。再将同一层级所有的转移类似地排序，便得到当前层的排名。

```cpp
#include <bits/stdc++.h>
using namespace std;
using i64 = long long;
constexpr int maxn = 200000 + 10;
constexpr int maxm = 400000 + 10;
struct edge
{
    int v, w, nxt;
} e[maxm << 1];
int h[maxn], cnt;
void addedge(int u, int v, int w)
{
    e[++cnt].nxt = h[u];
    e[h[u]=cnt].v = v;
    e[cnt].w = w;
}
int dep[maxn];
void dfs(int u)
{
    for (int i=h[u];i;i=e[i].nxt)
    {
        int v = e[i].v;
        if (!dep[v]) dfs(v);
        dep[u] = max(dep[u], dep[v]);
    }
    ++dep[u];
}
int rk[maxn];
i64 ans[maxn];
int tot;
vector<int> c[maxn];
struct ppi
{
    int x, y, z;
    inline ppi(int a=0, int b=0, int c=0) : x(a), y(b), z(c) {}
} sa[maxn];
struct cmp
{
    inline bool operator()(const ppi& a, const ppi& b) const
    {
        return a.x < b.x || (a.x == b.x && a.y < b.y);
    }
};
int main()
{
    ios::sync_with_stdio(0);
    cin.tie(0);
    int n, m;
    cin >> n >> m;
    for (int i=1;i<=m;++i)
    {
        int u, v, w;
        cin >> u >> v >> w;
        addedge(u, v, w);
    }
    for (int i=1;i<=n;++i)
        if (!dep[i]) dfs(i);
    for (int i=1;i<=n;++i)
        c[dep[i]].emplace_back(i);
    for (int t=2;t<=n&&c[t].size();++t)
    {
        int top = 0;
        for (int u : c[t])
        {
            int mn = 0, to = 0;
            for (int i=h[u];i;i=e[i].nxt)
            {
                int v = e[i].v;
                if (dep[v] != dep[u] - 1) continue;
                if (!to || mn > e[i].w || (mn == e[i].w && rk[v] < rk[to]))
                {
                    to = v;
                    mn = e[i].w;
                }
            }
            ans[u] = mn + ans[to];
            sa[++top] = (ppi(mn, rk[to], u));
        }
        sort(sa+1, sa+top+1, cmp());
        for (int i=1;i<=top;++i) rk[sa[i].z] = ++tot;
    }
    for (int i=1;i<=n;++i)
        cout << dep[i] - 1 << ' ' << ans[i] << '\n';
    return 0;
}
```
