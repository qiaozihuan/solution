## 思路分析

一个好玩的事实是在极限数据下会有多达 $316$ 组不同的 $(x,y)$，非常巨大，使用费用流无法困难的通过。

唯一的问题是怎么样保证一个数不会被统计多次。

这时候我们想到一个办法：拆点。我们将一个点拆成入点和出点，每组贡献双向的从入点连到出点。然后再从源汇分别给到出入点 $1$ 单位流量。

问题来了：你怎么保证不会出现 $A_{in}\to B_{out},B_{in}\to C_{out}$ 的情况出现呢？

事实上我们容易观察到在最大费用流中，每一个点都会更倾向于向最大贡献者连边。

换句话说，如果从入点出发得到的匹配和从出点出发得到的匹配不一样，那我们通过将其中更小的那一个镜像为更大的那一个一定更优。

因此这样跑完之后我们得到的恰好是两个问题的答案的两倍，除掉就完了。代码如下：

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
//#define common_match
#ifdef _MSC_VER
#define __gcd _Gcd
#endif
int n, m, k, s, t, ans, mxf;
#ifdef common_match
struct dinic {
	struct edge { int p, v; }tmp;
	vector<edge>e; vector<int>h[505];
	inline void ins(int l, int r, int v) {
		h[l].push_back(e.size());
		tmp.p = r; tmp.v = v;
		e.push_back(tmp);
		h[r].push_back(e.size());
		tmp.p = l; tmp.v = 0;
		e.push_back(tmp);
	}
	int d[505]; bool vis[505];
	inline bool bfs() {
		memset(vis, 0, sizeof vis);
		vis[s] = d[s] = 1;
		queue<int>q; q.push(s);
		while (q.size()) {
			int tp = q.front(); q.pop();
			for (int i = 0; i != h[tp].size(); ++i) {
				edge& sp = e[h[tp][i]];
				if (!vis[sp.p] && sp.v)
					d[sp.p] = d[tp] + 1,
					vis[sp.p] = 1, q.push(sp.p);
			}
		}
		return vis[t];
	}
	int cur[505];
	inline int dfs(int p, int a) {
		if (p == t || a == 0)  return a; int ret = 0, f;
		for (int& i = cur[p]; i != h[p].size(); ++i) {
			edge& sp = e[h[p][i]];
			if (d[sp.p] == d[p] + 1 && (f = dfs(sp.p, min(a, sp.v))) > 0) {
				sp.v -= f; e[h[p][i] ^ 1].v += f;
				ret += f; if ((a -= f) == 0) break;
			}
		}
		return ret;
	}
	inline int maxflow() {
		int ret = 0;
		while (bfs())
			memset(cur, 0, sizeof cur),
			ret += dfs(s, 0x3f3f3f3f);
		return ret;
	}
	inline void reset() {
		e.clear(); for (int i = 0; i <= t; ++i) h[i].clear();
	}
}din;
#else
struct SSP {
	struct node { int p, f, v; }tmp;
	vector<node>e; vector<int>h[5005];
	inline void ins(int l, int r, int f, int v) {
		tmp.p = r; tmp.f = f; tmp.v = v;
		h[l].emplace_back(e.size());
		e.emplace_back(tmp);
		tmp.p = l; tmp.f = 0; tmp.v = -v;
		h[r].emplace_back(e.size());
		e.emplace_back(tmp);
	}
	int d[5005]; bitset<5005>vis;
	inline bool spfa() {
		vis.reset(); fill(d + 1, d + t + 1, 0x3f3f3f3f3f3f3f3f);
		queue<int>q; q.emplace(s); d[s] = 0;
		while (q.size()) {
			int tp = q.front(); q.pop(); vis[tp] = 0;
			for (int i : h[tp])
				if (e[i].f && d[e[i].p] > d[tp] + e[i].v)
					if (d[e[i].p] = d[tp] + e[i].v, !vis[e[i].p])
						q.emplace(e[i].p), vis[e[i].p] = 1;
		}
		return d[t] != 0x3f3f3f3f3f3f3f3f;
	}
	int pr[5005];
	inline int dfs(int p, int f) {
		if (p == t || !f) return f;
		int ret = 0, v; vis[p] = 1;
		for (int& i = pr[p]; i != h[p].size(); ++i) {
			node& sp = e[h[p][i]];
			if (!vis[sp.p] && sp.f && d[sp.p] == d[p] + sp.v) {
				v = dfs(sp.p, min(f, sp.f));
				if (!v) d[sp.p] = 0x3f3f3f3f3f3f3f3f;
				sp.f -= v; e[h[p][i] ^ 1].f += v;
				ret += v; f -= v; ans += v * sp.v;
				if (!f) return ret;
			}
		}
		vis[p] = 0; return ret;
	}
	inline int que() {
		while (spfa()) {
			fill(pr + 1, pr + t + 1, 0);
			for (int v; v = dfs(s, 0x3f3f3f3f3f3f3f3f);) mxf += v;
		}
		return mxf;
	}
	inline void clear() {
		e.clear();
		for (int i = 1; i <= t; ++i) h[i].clear();
	}
}ssp;
#endif
inline bool issqr(int v, int i) {
	int t = sqrt(v);
	if (t * t != v) return 0;
	return __gcd(v, i) == 1;
}
signed main() {
	ios::sync_with_stdio(0);
	cin >> n >> m; s = m << 1 | 1; t = s + 1;
	for (int i = n; i <= m; ++i)
		for (int j = i + 1; j <= m; ++j)
			if (issqr(j * j - i * i, i))
				ssp.ins(i, j + m, 1, -i - j),
				ssp.ins(j, i + m, 1, -i - j);
	for (int i = n; i <= m; ++i) ssp.ins(s, i, 1, 0);
	for (int i = n; i <= m; ++i)
		ssp.ins(i + m, t, 1, 0);
	cout << ssp.que() / 2 << " "; cout << ((-ans) / 2) << endl;
}
```
