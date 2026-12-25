使用有源汇上下界网络流。

先考虑每一个活动 $i$，可以拆点成 $in_i$ 和 $out_i$。

- 从 $in_i$ 连边到 $out_i$，下界 $1$，容量 $1$，费用 $0$，用来限制每个活动必须走一次且只能走一次。
- 从 $out_i$ 连向汇点 $t$，下界 $0$，容量 $+\infty$，费用 $0$，表示到了这个点就不再往后走了。

接下来考虑源点 $1$ 号点，与其他点类似，连 $in_1$ 到 $out_1$，下界 $0$，容量 $k$，费用 $0$，因为这个点可以传出 $k$ 次。然后 $out_1$ 连向 $t$，下界 $0$，容量 $+\infty$，费用 $0$。

对于给出的所有边，连 $out_i$ 到 $in_j$，下界 $0$，容量 $1$，费用 $w_{i,j}$。

```cpp
#include <bits/stdc++.h>
typedef long long ll;
using namespace std;
const int N = 2e4 + 5, M = 4e6 + 5, INF = 0x3f3f3f3f;
int n, k, s, t, S, T; ll tmp;
struct edge {int to, nxt; ll w, cost;} edge[M];
ll deg[N];
int head[N], tcnt = 2;
void addedge(int u, int v, ll L, ll R, ll cost) {
	deg[u] -= L, deg[v] += L, tmp += L * cost;
    edge[tcnt] = { v, head[u], R - L, cost }, head[u] = tcnt++;
    edge[tcnt] = { u, head[v], 0, -cost }, head[v] = tcnt++;
}
int vis[N], dis[N], pre[N];
bool spfa() {
    queue<int> q;
    memset(vis, 0, sizeof vis), memset(dis, 0x3f, sizeof dis), memset(pre, -1, sizeof pre);
    dis[s] = 0, q.push(s);
    while (!q.empty()) {
        int x = q.front();
        q.pop();
        vis[x] = false;
        for (int p = head[x]; p; p = edge[p].nxt) {
            int y = edge[p].to; ll val = edge[p].w, cost = edge[p].cost;
            if (val > 0 && dis[y] > dis[x] + cost) {
                pre[y] = p, dis[y] = dis[x] + cost;
                if (!vis[y]) vis[y] = true, q.push(y);
            }
        }
    }
    return ~pre[t];
}
ll ssp() {
    ll flow = 0, ans = 0;
    while (spfa()) {
        ll minn = INF;
        for (int p = t; ~pre[p]; p = edge[pre[p] ^ 1].to) minn = min(minn, edge[pre[p]].w);
        for (int p = t; ~pre[p]; p = edge[pre[p] ^ 1].to) ans += minn * edge[pre[p]].cost, edge[pre[p]].w -= minn, edge[pre[p] ^ 1].w += minn;
        flow += minn;
    }
	return ans;
}
int main() {
#ifdef ddxrS
    freopen("sample.in", "r", stdin);
    freopen("sample.out", "w", stdout);
#endif
    ios::sync_with_stdio(0);
    cin.tie(0), cout.tie(0);
	cin>>n>>k; n++; S = 1, T = n + n + 1, s = n + n + 2, t = n + n + 3; 
    addedge(1, 1 + n, 1, k, 0), addedge(1 + n, T, 0, INF, 0);
    for(int i = 2; i <= n; i++) addedge(i, i + n, 1, 1, 0), addedge(i + n, T, 0, INF, 0);
    for(int i = 1; i <= n; i++)
        for(int j = i + 1, a; j <= n; j++) cin>>a, addedge(i + n, j, 0, INF, a);
	addedge(T, S, 0, INF, 0);
	for(int i = 1; i <= T; i++) {
		if(deg[i] > 0) addedge(s, i, 0, deg[i], 0);
		else if(deg[i] < 0) addedge(i, t, 0, -deg[i], 0);
	}
	cout<<tmp + ssp()<<'\n';
    cerr << clock() * 1.0 / CLOCKS_PER_SEC << '\n';
    return 0;
}
```
