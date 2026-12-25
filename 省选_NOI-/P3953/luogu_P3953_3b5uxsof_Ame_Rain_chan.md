题意就是给定一张有向图，设从点 $1$ 到点 $n$ 的最短路为 $d$。

求从点 $1$ 到点 $n$ 有多少条长度小于等于 $d+k$ 的路径。如果有无限条路径输出 $-1$。

答案对 $p$ 取模。

首先求出最短路 $d$，dij 跑一边即可得出。

考虑怎样时会出现无限条路径。当一个边权全部为 $0$ 的环出现在了合法路径上，说明路径无限（0 环走了和没走一样）

所以，我们可以将边权为 0 的边单独记录，将这些边再建一个图，在这个图上跑 tarjan 缩点。

然后，我们枚举每一个大小大于 1 的强连通分量（题中说明无自环，所以大小大于 1 的强连通分量即为环）上的点是否经过合法路径，如果经过说明 0 环出现在了合法路径上，有无数条路径，输出 - 1.

具体的说，我们再进行一次反向 dij，得到各个点到点 $n$ 的最短路，然后看点 $1$ 到当前点 $t$ 的最短路 $d_1$ 和当前点 $t$ 到点 $n$ 的最短路 $d_2$ 之和是否为合法路径，如果为合法路径说明有无限条路径，输出 $-1$ 即可。

而对于剩下的部分，我们可以想一个 dp。

设 $f_{i,j}$ 为 $1 \to i$，长度为 $d_i+j$ 的路径数，边界：$f_{1,0}=1$。

若 $f_{i,j}$ 可从 $f_{k,w}$ 转移过来，说明 $d_i + j = d_k + w + len_{i,k}$，那么 $w=d_i+j-d_k-len_{i,k}$

可得转移方程：

$$
f_{i,j} = \sum_{i \to k} [dis_i + j - len \in [dis_k,dis_k+K]]f_{k,dis_i+j-len_{i,k}-dis_k}
$$

记忆化搜索即可。

```cpp
#include <bits/stdc++.h>
#include <bits/extc++.h>
using namespace std;
using namespace __gnu_pbds;
const int N = 2e5 + 10, M = 5e5 + 10;
typedef long long ll;
ll mod;
int h[N], w[N], e[N], ne[N], d[N], idx;
int th[N], te[N], tne[N], tidx;
int rw[N], re[N], rne[N], rh[N], ridx;
void add(int a, int b, int c)
{
    w[idx] = c;
    e[idx] = b;
    ne[idx] = h[a];
    h[a] = idx++;
    rw[ridx] = c;
    re[ridx] = a;
    rne[ridx] = rh[b];
    rh[b] = ridx++;
}
void fadd(int a, int b)
{
    te[tidx] = b;
    tne[tidx] = th[a];
    th[a] = tidx++;
}
int n, m, k, p, dis[N], dis2[N], fa[N];
bool st[N], instk[N];
int dfn[N], low[N], stk[N], tmp, tt, cnt;
vector<int> point[N];
struct pt {
    int x, y;
    friend bool operator<(pt a, pt b) { return a.y > b.y; }
};
void dijs()
{
    memset(dis, 0x3f, sizeof(dis));
    memset(st, 0, sizeof(st));
    dis[1] = 0;
    std::priority_queue<pt> q;
    q.push({ 1, 0 });
    while (!q.empty()) {
        auto t = q.top();
        q.pop();
        if (st[t.x])
            continue;
        st[t.x] = true;
        for (int i = h[t.x]; i != -1; i = ne[i]) {
            int j = e[i];
            if (dis[j] > dis[t.x] + w[i]) {
                dis[j] = dis[t.x] + w[i];
                if (!st[j])
                    q.push({ j, dis[j] });
            }
        }
    }
}
void reverse_dijs()
{
    memset(dis2, 0x3f, sizeof(dis2));
    memset(st, 0, sizeof(st));
    dis2[n] = 0;
    std::priority_queue<pt> q;
    q.push({ n, 0 });
    while (!q.empty()) {
        auto t = q.top();
        q.pop();
        if (st[t.x])
            continue;
        st[t.x] = true;
        for (int i = rh[t.x]; i != -1; i = rne[i]) {
            int j = re[i];
            if (dis2[j] > dis2[t.x] + rw[i]) {
                dis2[j] = dis2[t.x] + rw[i];
                if (!st[j])
                    q.push({ j, dis2[j] });
            }
        }
    }
}
void tarjan(int u)
{
    dfn[u] = low[u] = ++tmp;
    stk[++tt] = u;
    instk[u] = true;
    for (int i = th[u]; i != -1; i = tne[i]) {
        int j = te[i];
        if (!dfn[j])
            tarjan(j), low[u] = min(low[u], low[j]);
        else if (instk[j])
            low[u] = min(low[u], dfn[j]);
    }
    if (dfn[u] == low[u]) {
        int t = 0;
        cnt++;
        do {
            t = stk[tt--];
            instk[t] = false;
            point[cnt].push_back(t);
        } while (t != u);
    }
}
pair<int, int> zero[N];
int ct;
ll f[N][70];
int dfs(int x, int y)
{
    if (x == 1 && y == 0)
        return 1;
    ll& res = f[x][y];
    if (res != -1)
        return res;
    res = 0;
    for (int i = rh[x]; i != -1; i = rne[i]) {
        int j = re[i], len = rw[i];
        if (dis[j] <= dis[x] + y - len && dis[x] + y - len <= dis[j] + k)
            res += dfs(j, dis[x] + y - len - dis[j]), res %= mod;
    }
    return res;
}
signed main()
{
    int T;
    scanf("%d", &T);
    while (T--) {
        scanf("%d%d%d%lld", &n, &m, &k, &mod);
        idx = ridx = ct = 0;
        for (int i = 1; i <= n; i++)
            dfn[i] = low[i] = 0, th[i] = h[i] = rh[i] = -1, instk[i] = false;
        while (m--) {
            int a, b, c;
            scanf("%d%d%d", &a, &b, &c);
            add(a, b, c);
            if (!c)
                zero[++ct] = { a, b };
        }
        dijs();
        reverse_dijs();
        int low = dis[n];
        for (int i = 1; i <= cnt; i++)
            point[i].clear();
        tidx = tmp = tt = cnt = 0;
        for (int i = 1; i <= ct; i++)
            fadd(zero[i].first, zero[i].second);
        for (int i = 1; i <= n; i++)
            if (!dfn[i])
                tarjan(i);
        bool flag = true;
        for (int i = 1; i <= cnt; i++) {
            // cerr << point[i].size() << "\n";
            if (point[i].size() == 1)
                continue;
            bool flag2 = true;
            for (int t : point[i]) {
                // cerr << t << " : " << dis[t] << " " << dis2[t] << " " << low+k << "\n";
                if (dis[t] + dis2[t] <= low + k) {
                    flag = false;
                    flag2 = false;
                    break;
                }
            }
            if (flag2 == false)
                break;
        }
        if (!flag) {
            puts("-1");
            continue;
        }
        memset(st, 0, sizeof(st));
        memset(f, -1, sizeof(f));
        ll res = 0;
        for (int i = 0; i <= k; i++)
            res += dfs(n, i), res %= mod;
        printf("%lld\n", res);
    }
    return 0;
}
```
