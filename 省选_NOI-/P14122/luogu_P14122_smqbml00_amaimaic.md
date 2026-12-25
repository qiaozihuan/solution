**网络流**练手题。

第一步想到的套路是边定向：

每个边选择一个点的入度加 1。

对每一个边建立一个点，每个点建立一个点。

从源点 $S$ 向边 $i$ 对应的点连接一条流量为 1 的边。

从每条边 $i$ 对应的点分别向该边的起终点 $f_i, t_i$ 连一条流量为 1 的边。

然后考虑 $\min a_i - d_i$ 怎么转化：

$\min$ 是不好做的，直观考虑这个东西似乎就是把多余的度数贡献到答案里，那我们就希望吧度数分配到 $a_i$ 中的部分尽可能多。

于是从每个点 $i$ 代表的点向汇点 $T$ 连接一条值为 $a_i$ 的边。

最后答案就是 $m - \text{maxflow}$。

```cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long
const int N = 2e6 + 10;

struct edge { int t, v, nxt; } e[N];
int cnt = 1, num[N], nnum[N];

int  add (int f, int t, int v) {
    e[++ cnt] = {t, v, num[f]}; num[f] = cnt;
    e[++ cnt] = {f, 0, num[t]}; num[t] = cnt;
    return cnt - 1;
}

int dep[N], s, t, nn;

bool bfs () {
    for (int i = 1 ; i <= nn ; i ++) dep[i] = LLONG_MAX;
    for (int i = 1 ; i <= nn ; i ++) num[i] = nnum[i];
    queue <int> q;
    q.push(s); dep[s] = 0;
    while (q.size()) {
        int p = q.front(); q.pop();
        for (int i = num[p] ; i ; i = e[i].nxt) {
            int t = e[i].t;
            if (dep[t] == LLONG_MAX && e[i].v) {
                dep[t] = dep[p] + 1;
                q.push(t);
            }
        }
    }
    return dep[t] != LLONG_MAX;
}

int dfs (int p, int mc) {
    if (p == t) return mc;
    int now = mc;
    for (int &i = num[p] ; i ; i = e[i].nxt) {
        int t = e[i].t;
        if(e[i].v && dep[t] == dep[p] + 1) {
            int fl = dfs(t, min(mc, e[i].v));
            if (fl) e[i].v -= fl, e[i ^ 1].v += fl, mc -= fl;
        }
    }
    return now - mc;
}

int n, m;

int ed[N];

void solve() {
    cin >> n >> m;
    cnt = 1;
    s = n + m + 1, t = n + m + 2, nn = t;
    for (int i = 1 ; i <= nn ; i ++) num[i] = nnum[i] = 0;
    for (int i = 1, v ; i <= n ; i ++) 
        { cin >> v; add(i, t, v); }
    for (int i = 1, f, t ; i <= m ; i ++) {
        cin >> f >> t;
        add (s, i + n, 1);
        ed[i] = add (i + n, f, 1);
        add (i + n, t, 1);
    }
    for (int i = 1 ; i <= nn ; i ++) nnum[i] = num[i];
    int sum = 0;
    while(bfs()) sum += dfs(s, LLONG_MAX);
    cout << m - sum << '\n';
    for (int i = 1 ; i <= m ; i ++) cout << !e[ed[i]].v;
    cout << '\n';
}
signed main() { 
    int t;
    cin >> t;
    while (t --)
        solve(); 
}
```
