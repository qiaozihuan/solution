这水题呀。提供一种更好想到的做法。

题意一眼最小割，然后约束看上去很像 P1361 是不是，唯一的区别就是加了负权，做了一个选择可能还有惩罚。那直接照搬就不行了，因为网络流不能带负权嘛，而且改成了一个选一个不选才有贡献。

处理方法很简单，反过来想，就相当于开局给了你个惩罚，但是你如果同时选了 $x,y$ 或者没选 $x$ 再给你个奖励。

然后对于本身权值就是负权的点同理，开局给惩罚，如果你不选他再给奖励。

选第一类的点视为选，第二类视为不选，然后跑个最小割就行了。

```cpp
#include <bits/stdc++.h>
using namespace std;
typedef long long ll;
const int N = 2e4 + 5;
const int M = 1e5 + 5;
const ll inf = 1e18;
int n, m, s, t, etot, head[N], to[M], nxt[M], stt[N], d[N], b[N];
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
int main()
{
    ios::sync_with_stdio(false);
    cin.tie(nullptr);
    memset(head, -1, sizeof(head));
    cin >> n >> m, s = 0, t = n + m + 1;
    int sum = 0;
    for (int i = 1, x; i <= n; i++)
    {
        cin >> x;
        if (x > 0)
            add(s, i, x), sum += x;
        else
            add(i, t, -x);
    }
    for (int i = 1, x, y, w; i <= m; i++)
    {
        cin >> x >> y >> w, b[x] += w;
        add(s, i + n, w), add(i + n, x, w), add(i + n, y, w);
    }
    for (int i = 1; i <= n; i++)
        add(i, t, b[i]), sum += b[i];
    cout << sum - dinic() << '\n';
    return 0;
}
```
