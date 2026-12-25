水题，最大值最小显然二分，那剩下的就是判断是否有一种合法的分配。

直接最大流，对于每个比赛从 $S$ 连 $1$ 的流量，然后在分别向两个选手连 $1$ 的流量，最后每个选手向 $T$ 连 $k$ 的流量（$k$ 是二分的数）。

输出方案直接记下每个比赛对应的边的编号就行了。

```cpp
#include <bits/stdc++.h>
using namespace std;
typedef long long ll;
const int N = 2e4 + 5;
const int M = 1e5 + 5;
const ll inf = 1e18;
int n, m, s, t, etot, head[N], to[M], nxt[M], stt[N], d[N], pos[N];
ll val[M];
inline void link(int u, int v, ll w)
{
    to[etot] = v;
    nxt[etot] = head[u];
    val[etot] = w;
    head[u] = etot++;
}
inline void add(int u, int v, ll w)
{
    link(u, v, w);
    link(v, u, 0);
}
inline bool bfs()
{
    queue<int> q;
    memset(d, 0, sizeof(d));
    d[s] = 1;
    q.emplace(s);
    while (!q.empty())
    {
        int x = q.front();
        q.pop();
        for (int i = head[x]; ~i; i = nxt[i])
            if (!d[to[i]] && val[i])
            {
                d[to[i]] = d[x] + 1;
                q.emplace(to[i]);
                if (to[i] == t)
                    return true;
            }
    }
    return false;
}
inline ll dfs(int x, ll flow)
{
    if (x == t)
        return flow;
    ll res = 0;
    for (int &i = stt[x]; ~i && res < flow; i = nxt[i])
        if (d[to[i]] == d[x] + 1 && val[i])
        {
            ll tmp = dfs(to[i], min(flow - res, val[i]));
            if (tmp)
            {
                res += tmp;
                val[i] -= tmp;
                val[i ^ 1] += tmp;
            }
        }
    return res;
}
inline ll dinic()
{
    ll res = 0;
    while (bfs())
    {
        memcpy(stt, head, sizeof(head));
        res += dfs(s, inf);
    }
    return res;
}
struct Query
{
    int x, y;
} qy[N];
inline bool check(int k)
{
    memset(head, -1, sizeof(head)), etot = 0;
    s = 0, t = n + m + 1;
    for (int i = 1; i <= m; i++)
    {
        add(s, i, 1);
        add(i, qy[i].x + m, 1), pos[i] = etot - 2;
        add(i, qy[i].y + m, 1);
    }
    for (int i = 1; i <= n; i++)
        add(i + m, t, k);
    return dinic() == m;
}
int main()
{
    ios::sync_with_stdio(false);
    cin.tie(nullptr);
    cin >> n >> m;
    for (int i = 1; i <= m; i++)
        cin >> qy[i].x >> qy[i].y;
    int l = 0, r = m;
    while (l <= r)
    {
        int mid = l + r >> 1;
        if (check(mid))
            r = mid - 1;
        else
            l = mid + 1;
    }
    cout << r + 1 << '\n';
    check(r + 1);
    for (int i = 1; i <= m; i++)
        cout << !val[pos[i]] << '\n';
    return 0;
}
```
