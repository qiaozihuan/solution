一个数字只能出现 $2$ 次，不就说明一个点只能匹配唯一一个点，明显的二分图！

然后按照题目中的要求连边，挑选出你喜欢的方式跑二分图最大匹配即可。使用 HK 或是 Dinic 是 $O(n\sqrt n)$ 的，使用匈牙利是 $O(n^2)$ 的。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long

const int inf = 0x3f3f3f3f3f3f3f3f;

struct dinic {
	vector<int> head, cur, nxt, to, cap, dis; int tot;
	dinic(int n, int m) :
		head(n + 10), cur(n + 10), nxt(2 * m + 10), to(2 * m + 10), cap(2 * m + 10), dis(n + 10), tot(1) {}
	void add(int u, int v, int w) {
		nxt[++tot] = head[u]; head[u] = tot; to[tot] = v, cap[tot] = w;
		nxt[++tot] = head[v]; head[v] = tot; to[tot] = u, cap[tot] = 0;
	}
	int dfs(int u, int t, int flow) {
		if(u == t) return flow;
		int sum = 0;
		for(int i = cur[u]; i && flow; i = nxt[i]) {
			cur[u] = i;int v = to[i];
			int c = min(flow, cap[i]);
			if(dis[v] == dis[u] + 1 && c > 0) {
				int temp = dfs(v, t, c);
				flow -= temp, cap[i] -= temp, cap[i ^ 1] += temp, sum += temp;
			}
		}
		if(!sum) dis[u] = -1;
		return sum;
	}
	bool bfs(int s, int t) {
		queue<int> q; fill(dis.begin(), dis.end(), -1);
		cur = head;
		q.push(s); dis[s] = 0;
		while(!q.empty()) {
			int u = q.front(); q.pop();
			for(int i = head[u]; i; i = nxt[i]) {
				int v = to[i];
				if(dis[v] == -1 && cap[i])
					dis[v] = dis[u] + 1, q.push(v);
			}
		} return dis[t] != -1;
	}
	int calc(int s, int t) {
		int flow = 0;
		while(bfs(s, t)) {
			flow += dfs(s, t, inf);
		} return flow;
	}
};

void solve() {
	int n; cin >> n;
	vector<pair<int, int> > pos(2 * n + 1); map<pair<int, int>, int> id;
	for(int i = 1; i <= 2 * n; i++) cin >> pos[i].first >> pos[i].second, id[pos[i]] = i;
	// for(int i = 1; i <= 2 * n; i++)
	// 	cout << pos[i].first << ' ' << pos[i].second << '\n';
	dinic G(2 * n + 1, 6 * n + 1); int S = 0, T = 2 * n + 1;
	map<pair<int, int>, int> mp;
	for(int i = 1; i <= 2 * n; i++) {
		if((pos[i].first ^ pos[i].second) & 1) {
			G.add(S, i, 1);
			for(auto [x, y] : vector<pair<int, int> >{{1, 0}, {-1, 0}, {0, 1}, {0, -1}}) {
				int ni = pos[i].first + x, nj = pos[i].second + y;
				if(id.count({ni, nj}) && (id[{ni, nj}] + 1) / 2 != (i + 1) / 2)
					G.add(i, id[{ni, nj}], 1), mp[{i, id[{ni, nj}]}] = G.tot - 1;
			}
		} else G.add(i, T, 1);
	}
	int F = G.calc(S, T);
	// for(auto [pii, x] : mp) {
	// 	cout << pos[pii.first].first << ' ' << pos[pii.first].second << ' ' << pos[pii.second].first << ' ' << pos[pii.second].second << '\n';
	// 	// if(G.cap[x] == 0) { ans[pii.first] = ans[pii.second] = now++; }
	// }
	if(F != n) { cout << "impossible\n"; return; }
	vector<int> ans(2 * n + 1); int now = 0;
	for(auto [pii, x] : mp) {
		if(G.cap[x] == 0) { ans[pii.first] = ans[pii.second] = now++; }
	}
	for(int i = 1; i <= 2 * n; i += 2)
		cout << ans[i] << ' ' << ans[i + 1] << '\n';
}

signed main() {
	ios::sync_with_stdio(false);
	ios_base::sync_with_stdio(false);
	cin.tie(0), cout.tie(0);
	// For Problem with file IO
	// #ifndef CPH
	//   freopen(".in", "r", stdin);
	//   freopen(".out", "w", stdout);
	// #endif
	int t = 1;
	// cin >> t;
	while(t--) {
		solve();
	}
	return 0;
}
```
