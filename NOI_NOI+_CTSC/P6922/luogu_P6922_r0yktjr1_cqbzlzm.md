### Description

有 $n$ 条河和 $m$ 个交汇处和 $0$ 节点构成一棵以 $0$ 号点（即大海）为根的树。

每条河有各自的名称。对于一个交汇处，从它流出的干流的名称是流入这个交汇处的各个支流的名称之一。一条河流的长度是以它为名称的河流的长度之和。对于一个可能的命名方案，一条河流的排名等于长度大于它的河流数 +1。

对于每条河，求出它在所有命名方案中，最小的排名。

### Solution

考虑对某一条河求答案，这条河的长度一定是固定的为它到根的距离（设为 $l$）。然后转为求最少有几条河比他长。

考虑每个交汇点有三种情况：

1. 若支流中有一条河大于 $l$，则延续它。
2. 若支流中没有河大于 $l$，则延续最短的一条河。

这样对所有点跑一遍是 $O(n^2)$ 的。

观察所有节点，一定有分界线，上面的点是 1 状态，下面的点是 2 状态。身处 2 状态的点及其子树的状态可以预处理出来。

考虑优化，把所有询问的 $l$ 按从小到大排序，放在一起处理，维护 12 状态的交界点。

当 $l\rightarrow l'$，分界线可能会上移，暴力更新即可。

### Code

```cpp
#include <bits/stdc++.h>
using namespace std;
#define ll long long

#define pii pair<int, int>

const int MAXN = 1e6;
const ll inf = 1e18;
int n, m;
vector<pii> G[MAXN + 5];
char name[MAXN + 5][11];
int father[MAXN + 5];
ll d[MAXN + 5];
ll f[MAXN + 5];
int cnt[MAXN + 5];
void dfs(int u, int fa) {
    father[u] = fa;
    ll mn = inf;
    for (auto e : G[u]) {
        int v = e.first, w = e.second;
        if (v == fa) continue;
        d[v] = d[u] + w;
        f[v] = w;
        cnt[u] ++;
        dfs(v, u);
        mn = min(mn, f[v]);
    }
    if (mn != inf) f[u] += mn;
    return ;
}
struct node {
    int x;
    ll L;
    friend bool operator < (node a, node b) {
        return a.L > b.L;
    }
} ;
map<ll, int> ans;
int main() {
    scanf("%d%d", &n, &m);
    for (int i = m + 1; i <= m + n; i ++) {
        scanf("%s", name[i]);
        int v, w; scanf("%d%d", &v, &w);
        G[v].push_back({i, w});

    }
    for (int i = 1; i <= m; i ++) {
        int v, w; scanf("%d%d", &v, &w);
        G[v].push_back({i, w});
    }
    dfs(0, 0);
    priority_queue<node> q;
    for (int i = m + 1; i <= m + n; i ++)
        q.push({i, f[i]});
    while (!q.empty()) {
        node tmp = q.top(); q.pop();
        int x = tmp.x;
        ll L = tmp.L;
        cnt[father[x]] --;
        x = father[x];
        if (x && cnt[x] == 0) {
            while (x && f[x] <= L) {
                cnt[father[x]] --;
                if (cnt[father[x]] == 0) x = father[x];
                else break;
            }
            if (cnt[x] == 0 && L < f[x])
                q.push({x, f[x]});
        }
        ans[L] = q.size() + 1;
    }
    ans[inf] = 0;
    for (int i = m + 1; i <= n + m; i ++) {
        auto it = -- ans.upper_bound(d[i]);
        printf("%s %d\n", name[i], (*it).second);
    }
    return 0;
}
```
