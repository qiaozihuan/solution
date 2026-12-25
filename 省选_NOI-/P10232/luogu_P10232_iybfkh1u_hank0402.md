被这题硬控 1.5h，写个题解纪念一下。

这个左转右转的套路应该是比较典的。尝试把每个点根据走出的方向拆成四个点，并尝试进行建图。根据题意，通过每一个方向进入一个点后会唯一对应一种出来的方向。从一个点出来后到达的下一个点和方向是唯一的，所以每个点的出度是 $1$，相应的，每个点和方向对应唯一一种到达这个点的点和方向，所以入度也是 $1$。因此这个图是由若干环构成的。

可以通过枚举从起点出去的方向和进入终点的点和方向把原问题转化为是否可达和最短路径。只要判断是否处于同一个环上，而对于同处于一个环上的两点求最短路径是好做的。

实现上可以对于所有点，分为 $x$ 相同的点集和 $y$ 相同的点集，从而对每个方向分类讨论算出从每个点出去所到达的点。

```cpp
#include <bits/stdc++.h>
using namespace std;
const int N = 1e6 + 10;
int dx[4] = {-1, 1, 0, 0}, dy[4] = {0, 0, -1, 1};
int lt[4] = {2, 3, 1, 0}, rt[4] = {3, 2, 0, 1};
int n, m, k, q;
pair<int, int> ps[N];
vector<pair<int, int>> vx[N], vy[N], e[N][4];
char d[N];
int nextId(int x, int y, int dir)
{
    if (dir == 0)
    {
        auto it = lower_bound(vy[y].begin(), vy[y].end(), pair<int, int>(x, 0));
        if (it == vy[y].begin())
            it = vy[y].end();
        if (it == vy[y].begin())
            return -1;
        --it;
        return (*it).second;
    }
    if (dir == 1)
    {
        auto it = lower_bound(vy[y].begin(), vy[y].end(), pair<int, int>(x, 2e9));
        if (it == vy[y].end())
            it = vy[y].begin();
        if (it == vy[y].end())
            return -1;
        return (*it).second;
    }
    if (dir == 2)
    {
        auto it = lower_bound(vx[x].begin(), vx[x].end(), pair<int, int>(y, 0));
        if (it == vx[x].begin())
            it = vx[x].end();
        if (it == vx[x].begin())
            return -1;
        --it;
        return (*it).second;
    }
    if (dir == 3)
    {
        auto it = lower_bound(vx[x].begin(), vx[x].end(), pair<int, int>(y, 2e9));
        if (it == vx[x].end())
            it = vx[x].begin();
        if (it == vx[x].end())
            return -1;
        return (*it).second;
    }
}
int vis[N][4], bel[N][4], sz[N], col, dep[N][4];
void dfs(int x, int dir)
{
    vis[x][dir] = 1, bel[x][dir] = col, sz[col]++;
    for (auto [y, ddir] : e[x][dir])
    {
        if (vis[y][ddir])
            continue;
        dep[y][ddir] = dep[x][dir] + 1, dfs(y, ddir);
    }
}
int dist(pair<int, int> p1, pair<int, int> p2)
{
    auto [x, d1] = p1;
    auto [xx, d2] = p2;
    if (bel[x][d1] != bel[xx][d2])
        return -1;
    int c = bel[x][d1];
    return (dep[xx][d2] - dep[x][d1] + sz[c]) % sz[c];
}
signed main()
{
    cin >> n >> m >> k;
    for (int i = 1, x, y; i <= k; ++i)
        cin >> x >> y >> d[i], vx[x].push_back({y, i}), vy[y].push_back({x, i}), ps[i] = {x, y};
    for (int i = 1; i <= max(n, m); ++i)
        sort(vx[i].begin(), vx[i].end()), sort(vy[i].begin(), vy[i].end());
    for (int i = 1; i <= k; ++i)
    {
        for (int dir = 0; dir < 4; ++dir)
        {
            auto [x, y] = ps[i];
            int nxt = (d[i] == 'L') ? lt[dir] : rt[dir];
            e[i][dir].push_back({nextId(x, y, nxt), nxt});
        }
    }
    for (int i = 1; i <= k; ++i)
    {
        for (int dir = 0; dir < 4; ++dir)
        {
            if (!vis[i][dir])
                ++col, dfs(i, dir);
        }
    }
    cin >> q;
    while (q--)
    {
        int x, y, xx, yy, mn = 2e9;
        cin >> x >> y >> xx >> yy;
        vector<pair<int, int>> st, ed;
        for (int dir = 0; dir < 4; ++dir)
        {
            if (~nextId(x, y, dir))
                st.push_back({nextId(x, y, dir), dir});
            if (~nextId(xx - dx[dir], yy - dy[dir], dir))
                ed.push_back({nextId(xx - dx[dir], yy - dy[dir], dir), dir});
        }
        for (auto [p1, d1] : st)
        {
            for (auto [p2, d2] : ed)
            {
                int dis = dist({p1, d1}, {p2, d2});
                if (~dis)
                    mn = min(mn, dis);
            }
        }
        if ((x == xx && vx[x].empty()) || (y == yy && vy[y].empty()))
            mn = 0;
        cout << ((mn >= 2e9) ? (-1) : mn) << '\n';
    }
    return 0;
}
```
