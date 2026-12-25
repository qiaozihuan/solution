## 思路分析

先把网络流模型给建立出来吧。根据题目要求，我们将少女和每一天看作是图中的点；加一个源点 $s$，向每一天连边，这个边的容量范围是 $[0,D_i]$；加一个汇点 $t$，然后让每个少女向汇点连边，容量范围自然是 $[G_i,\infin]$；少女和每一天之间连边的容量是 $[L,R]$。

然后就可以认真的讲解怎么玩有源汇上下界最大流了。推荐一篇较好的[博客](https://blog.csdn.net/EQUINOX1/article/details/135953172)专讲基础上下界流。

### 存在性判定

对于每一个点，我们令 $cin_i=\sum f(j,i),cout_i=\sum f(i,j),rd_i=cin_i-cout_i$，然后思考：

1. 对于 $rd_i=0$ 的点，其入度的下界与出度的下界相同，也就是说这些边我们可以将上界重写为 $fmax-fmin$，仍满足流量守恒。
2. 对于 $rd_i<0$ 的点，他若直接将上界重写为 $fmax-fmin$，则不满足流量守恒，出度过小。需要向超级汇点连一条容量上界为 $-rd_i$ 的边。
3. 对于 $rd_i>0$ 的点，他若直接将上界重写为 $fmax-fmin$，则不满足流量守恒，入度过小。需要从超级源点连一条容量上界为 $rd_i$ 的边。

此时，若从超级源点到超级汇点满流，则存在，反之不存在，由源汇点的流量与原图的流量守恒关系不难证得。

### 有源状态下的判定

从 $t$ 向 $s$ 连一条容量无限的边，就完美地将有源强转成了无源，然后就能做了。

### 最大/小流(有源)

我们还是先有源强转无源跑判定，判定完了之后记录 $s$ 到 $t$ 的最大流，删除 $t$ 到 $s$ 的边，然后分情况：

如果是最大流，就跑出 $s$ 到 $t$ 的最大流和开始的那个最大流相加得到结果。

如果是最小流，就跑出 $t$ 到 $s$ 的最大流和开始的那个最大流相减得到结果。

问什么正确呢？其实判定的本质就是强制流量守恒，也就是强制将上下界流改成普通流。

判定如果成功的话，那么所有的点都在同一个“势能面”上了，多余的就是在推流/反流。

实际实现就是把上面的流程是现成代码就完了。如下：

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
constexpr int inf = 1e15;
int n, m, s, t, rd[2000005], sm, ans, lv[2000005], ys, yt;
struct ULBNF {
	struct node { int p, f, v; }tmp; //强制兼容费用流了，先不管吧
	vector<node>e; vector<int>h[2000005];
	inline void ins(int l, int r, int f, int v) {
		h[l].emplace_back(e.size());
		tmp.p = r; tmp.f = f; tmp.v = v;
		e.emplace_back(tmp);
		h[r].emplace_back(e.size());
		tmp.p = l; tmp.f = 0; tmp.v = -v;
		e.emplace_back(tmp);
	}
	inline void pubins(int s, int t, int l, int r, int v = 0) {
		ins(s, t, r - l, v); rd[s] -= l; rd[t] += l;
	}
	inline void dellast(int l, int r) {
		h[l].pop_back(); e.pop_back();
		h[r].pop_back(); e.pop_back();
	}
	inline void del(int p) { h[p].clear(); }
	int d[2000005]; bool vis[2000005];
	inline bool bfs() {
		fill(vis, vis + t + 4, 0);
		vis[s] = d[s] = 1;
		queue<int>q; q.push(s);
		while (q.size()) {
			int tp = q.front(); q.pop();
			for (int i = 0; i != h[tp].size(); ++i) {
				node& sp = e[h[tp][i]];
				if (!vis[sp.p] && sp.f)
					d[sp.p] = d[tp] + 1,
					vis[sp.p] = 1, q.push(sp.p);
			}
		}
		return vis[t];
	}
	int cur[2000005];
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
			fill(cur, cur + t + 1, 0),
			ans += dfs(s, 1e15);
		cerr << ans << " " << sm << endl;
		return ans != sm;
	}
	inline int maxflow() {
		while (bfs())
			fill(cur, cur + t + 1, 0),
			ans += dfs(s, 1e15);
		return ans;
	}
	inline void cls(int sz) {
		for (int i = 1; i <= sz; ++i) h[i].clear();
		e.clear();
	}
}net; //upper-lower bound network flow
signed main1() {
	ys = n + m + 1; yt = n + m + 2; s = n + m + 3; t = n + m + 4;
	net.cls(t + 5); memset(rd, 0, sizeof rd); sm = ans = 0;
	for (int i = 1, v; i <= m; ++i)
		cin >> v, net.pubins(ys, i, v, inf);
	for (int i = 1, c, d; i <= n; ++i) {
		cin >> c >> d;
		for (int j = 1, t, l, r; j <= c; ++j)
			cin >> t >> l >> r,
			net.pubins(t + 1, i + m, l, r);
		net.pubins(i + m, yt, 0, d);
	}
	for (int i = 1; i <= yt; ++i)
		if (rd[i] > 0) sm += rd[i], net.ins(s, i, rd[i], 0);
		else if (rd[i] < 0) net.ins(i, t, -rd[i], 0);
	net.ins(yt, ys, 1e15, 0);
	if (net.dneflow(sm)) return cout << "-1\n", 0;
	ans = net.e.back().f;
	net.dellast(yt, ys); s = ys, t = yt;
	cout << net.maxflow() << endl;
}
signed main() {
	ios::sync_with_stdio(0);
	while (cin >> n >> m) main1(), cout << endl;
}
```
