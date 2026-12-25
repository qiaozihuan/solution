## 思路分析

一眼网络流，建模也容易：如果有一条 $(s,t)$ 的边，就在二者之间建一条下界为 $1$ 的边。

然后将所有入度为 $0$ 的边视为源点，各从超级源点 $s$ 那里牵一条无限流过来。

将所有出度为 $0$ 的边视为汇点，各向超级汇点 $t$ 那里连一条无限流过去。

最后跑一个上下界最小流就行了。代码如下：

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
constexpr int inf = 1e12;
int n, m, s, t, rd[205], sm, ans, lv[205], ys, yt, tr[205], tc[205];
struct ULBNF {
	struct node { int p, f, v; }tmp; //强制兼容费用流了，先不管吧
	vector<node>e; vector<int>h[205];
	inline void ins(int l, int r, int f, int v) {
		h[l].emplace_back(e.size());
		tmp.p = r; tmp.f = f; tmp.v = v;
		e.emplace_back(tmp);
		h[r].emplace_back(e.size());
		tmp.p = l; tmp.f = 0; tmp.v = -v;
		e.emplace_back(tmp);
	}
	inline void dellast(int l, int r) {
		h[l].pop_back(); e.pop_back();
		h[r].pop_back(); e.pop_back();
	}
	inline void del(int p) { h[p].clear(); }
	int d[205]; bool vis[205];
	inline bool bfs() {
		memset(vis, 0, sizeof vis);
		vis[s] = d[s] = 1;
		queue<int>q; q.push(s);
		while (q.size()) {
			int tp = q.front();q.pop();
			for (int i = 0;i != h[tp].size();++i) {
				node& sp = e[h[tp][i]];
				if (!vis[sp.p] && sp.f)
					d[sp.p] = d[tp] + 1,
					vis[sp.p] = 1, q.push(sp.p);
			}
		}
		return vis[t];
	}
	int cur[205];
	inline int dfs(int p, int a) {
		if (p == t || a == 0)  return a; int ret = 0, f;
		for (int& i = cur[p]; i != h[p].size(); ++i) {
			node& sp = e[h[p][i]];
			if (d[sp.p] == d[p] + 1 && (f = dfs(sp.p, min(a, sp.f))) > 0) {
				sp.f -= f; e[h[p][i] ^ 1].f += f;
				ret += f; if ((a -= f) == 0) break;
			}
		}
		return ret;
	}
	inline bool dneflow(int sm) {
		ans = 0;
		while (bfs())
			fill(cur, cur + n + 4, 0),
			ans += dfs(s, 1e15);
		return ans != sm;
	}
	inline int maxflow() {
		while (bfs())
			fill(cur, cur + n + 4, 0),
			ans += dfs(s, 1e15);
		return ans;
	}
	inline int minflow() {
		while (bfs())
			fill(cur, cur + n + 4, 0),
			ans -= dfs(s, 1e15);
		return ans;
	}
}net; //upper-lower bound network flow
signed main() {
	ios::sync_with_stdio(0); cin >> n;
	ys = n + 1; yt = n + 2; s = n + 3; t = n + 4;
	for (int i = 1, c, p;i <= n;++i)
		for (cin >> c;c;c--)
			cin >> p, net.ins(i, p, inf, 0),
			rd[i]--, rd[p]++, tc[i]++, tr[p]++;
	for (int i = 1;i <= n;++i)
		if (!tr[i]) net.ins(ys, i, inf, 0);
	for (int i = 1;i <= n;++i)
		if (!tc[i]) net.ins(i, yt, inf, 0);
	for (int i = 1;i <= yt;++i)
		if (rd[i] > 0) sm += rd[i], net.ins(s, i, rd[i], 0);
		else if (rd[i]) net.ins(i, t, -rd[i], 0);
	net.ins(yt, ys, 1e15, 0); net.dneflow(sm);
	ans = net.e.back().f;
	net.dellast(yt, ys); t = ys, s = yt;
	cout << net.minflow() << endl;
}
```
