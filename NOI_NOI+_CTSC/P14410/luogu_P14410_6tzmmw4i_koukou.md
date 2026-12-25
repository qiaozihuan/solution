[双倍经验](https://www.luogu.com.cn/problem/P4890)。

第一眼看上去无从下手，尝试挖掘性质。

显然如果一段时间没有任何人离开或者回来，可以把这一段时间放到一起处理。也就是说只有这些 $l$ 和 $r$ 是关键节点，这些节点依次排在数轴上。

不妨让关门的事件最长，对于每一对相邻的节点，有：
1. 如果两个节点属于同一个队伍的事件，只需要给这支队伍一把钥匙这一段时间都可以关门，暂时将这一支队伍的贡献加上这一段。
2. 左边是队伍回来的事件，右边是队伍离开的事件，显然这一段时间可以直接关门。
3. 左边是队伍离开的事件，要拿到贡献肯定要把钥匙给它，不然以后回不来了。
4. 右边是队伍回来的事件，显然也要把钥匙给它，不然无法开门。

注意，现在是对于每个队伍，统计给它钥匙的贡献是多少。其中可能有相邻节点同时满足 $3$ 和 $4$，此时只给其中一个队伍钥匙显然无法拿到贡献，也就不统计，只是标记一下这条边。

那么对于每一条被标记的边，必须两边都选才能拿到贡献，这看起来就很像一个 dp（注意这里边的端点是队伍的编号，而非事件，因为钥匙是要给队伍的）。

直接 dp 是不行的，因为你不知道这张图是个啥。但是你分析一下，对于每支队伍，最多在 $l$ 和 $r$ 被分别标记一条边，也就是说每支队伍所在的点度数 $\le2$，及整张图由若干个点和链构成，注意图可以不连通。

那么对于每条链都可以直接 dp 了，设 $dp_{i,j,0/1}$ 表示当前处理到第 $i$ 个节点，给出了 $j$ 把钥匙，第 $i$ 个节点是否给钥匙的答案。初始状态是简单的。

转移显然（请把 $i-1$ 理解上一个节点，而不是编号，$w$ 为贡献）：

$$
dp_{i,j,0}=\max(dp_{i-1,j,0},dp_{i-1,j,1})
$$
$$
dp_{i,j,1}=\max(dp_{i-1,j-1,0},dp_{i-1,j-1,1}+w)
$$

这样对于一条链可以做到 $n^2$。

接着对于每条链都可以选择一个分配的钥匙数，再合起来做一个类似分组背包的合并即可。

代码好难写。

:::success[代码]
```cpp line-numbers
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
const int N = 2e3 + 5;
const int inf = 0x3f3f3f3f;
bool vis[N];
vector<int> f;
int n, m, k, l[N], r[N], p[N];
vector<pair<int, int>> g[N];
struct event
{
    bool type;
    int pos, id;
    bool operator < (const event& other) const
    {
        return pos < other.pos;
    }
};
vector<event> events;
void dfs(int u, int fa, int w, vector<int>& dp0, vector<int>& dp1)
{
    vis[u] = 1;
    vector<int> nxt0(k + 1, -inf), nxt1(k + 1, -inf);
    if(fa == 0)
    {
        nxt0[0] = 0;
        if(k) nxt1[1] = p[u];
    }
    else
    {
        for(int i = 0; i <= k; i++)
        {
            if(dp0[i] > -inf / 2)
            {
                nxt0[i] = max(nxt0[i], dp0[i]);
                if(i < k) nxt1[i + 1] = max(nxt1[i + 1], dp0[i] + p[u]);
            }
            if(dp1[i] > -inf / 2)
            {
                nxt0[i] = max(nxt0[i], dp1[i]);
                if(i < k) nxt1[i + 1] = max(nxt1[i + 1], dp1[i] + w + p[u]);
            }
        }
    }
    int nxtv = -1, nxtw;
    for(auto [v, w] : g[u])
    {
        if(v == fa) continue;
        nxtv = v, nxtw = w;
        break;
    }
    if(nxtv == -1)
    {
        vector<int> g(k + 1, -inf);
        for(int i = 0; i <= k; i++)
        {
            if(f[i] < -inf / 2) continue;
            for(int j = 0; i + j <= k; g[i + j] = max(g[i + j], f[i] + max(nxt0[j], nxt1[j])), j++);
        }
        f = g;
    }
    else dfs(nxtv, u, nxtw, nxt0, nxt1);
    return;
}
int main()
{
    ios::sync_with_stdio(0);
    cin.tie(0);cout.tie(0);
    // freopen(".in", "r", stdin);
    // freopen(".out", "w", stdout);
	cin >> n >> m >> k;
    for(int i = 1; i <= n; i++)
    {
        cin >> l[i] >> r[i];
        events.push_back({0, l[i], i});
        events.push_back({1, r[i], i});
    }
    sort(events.begin(), events.end());
    int all = events.back().pos - events.front().pos;
    for(int i = 0; i + 1 < events.size(); i++)
    {
        int w = events[i + 1].pos - events[i].pos;
        int a = (events[i].type == 0 ? events[i].id : -1), b = (events[i + 1].type == 1 ? events[i + 1].id : -1);
        if(a != -1 && b != -1 && a == b) b = -1;
        if(a == -1 && b == -1) all -= w;
        else if(a != -1 && b == -1) p[a] += w;
        else if(a == -1  && b != -1) p[b] += w;
        else 
        {
            g[a].push_back({b, w});
            g[b].push_back({a, w});
        }
    }
    f.assign(k + 1, -inf);
    f[0] = 0;
    for(int i = 1; i <= n; i++)
    {
        if(vis[i]) continue;
        if(g[i].size() <= 1)
        {
            vector<int> dp0(k + 1, -inf), dp1(k + 1, -inf);
            dfs(i, 0, 0, dp0, dp1);
        }
    }
    int maxn = 0;
    for(int i = 0; i <= k; maxn = max(maxn, f[i]), i++);
    cout << m - all + maxn;
    return 0;
}
```
:::
