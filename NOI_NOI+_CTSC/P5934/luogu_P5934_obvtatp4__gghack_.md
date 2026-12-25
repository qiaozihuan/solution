## 前言：

感觉题解建图有些地方没有讲的很清楚（也可能是我没看到），接下来我来讲讲我的思考过程。

## 分析：

发现这个东西直接想非常的困难，先考虑它的一个子问题，就是如何判定一个图 $G$ 中 $(u,v,L)$ 可能位于最小生成树上。首先我们先把边权小于 $L$ 的边拿出来，然后再把他们组成一张新图 $G'$，如果 $G'$ 不连通，那就说明 $(u,v,L)$ 可能位于 $G$ 的最小生成树上。

是不是觉得挺扯的，接下来我们考虑怎么证明：

如果 $G'$ 本来就连通了，那么原图 $G$ 的最小生成树边集 $S$ 中，$\forall (u,v,w)\in S,w\leq L$，这是非常显然的，因为我直接从 $G'$ 中取个最小生成树就是 $G$ 的最小生成树了。

如果 $G'$ 是个不连通的，那么 $\exists(u,v,w)\in S,w\ge L$，不然 $G'$ 就可以直接取出一个最小生成树了。

如果 $\nexists(u,v,w)=L$ 的，则必然有一条边 $(u',v',w')$，有 $w>L$，如果它和题目给定的边 $(u,v,L)$ 重复，直接换掉就可以了（画个图可以帮助理解）。如果不重复，那么 $S$ 成为一颗基环树，也是直接去掉即可。

所以说上述结论是对的。

同理，我们可以推出 $(u,v,L)$ 可能位于最大生成树的条件，随后我们就可以推出满足题设的条件了，这个相信大家都能明白。

然后你建两个图，一个 $G'$，一个只有边权大于 $L$ 的边的图 $G''$，以 $u$ 为源点，$v$ 为汇点跑最小割，意义就是把 $(u,v,L)$ 分开，再加入 $(u,v,L)$ 这条边就可以正好使图连通，对 $G'$ 和 $G''$ 都跑一遍，求得的最小割答案相加即可，因为 $\nexists(u,v,w)\in G'$ 且 $\nexists(u,v,w)\in G''$，所以直接加就完了。

```cpp
# include <bits/stdc++.h>
# define int long long
using namespace std;
const int N = 1e6 + 5 , INF = 1e18;
int n , m , U , V , L;
struct edgedge {
	int u , v , w;
}E[N];
namespace netflow {
	int head[N] , nxt[N] , to[N] , tot , edge[N] , s , t , ans = 0 , ceng[N];
	void ade (int u , int v , int w) { nxt[++tot] = head[u] , head[u] = tot , to[tot] = v , edge[tot] = w; }
	void add (int u , int v , int w) { ade (u , v , w) , ade (v , u , 0); }
	bool bfs () {
		memset (ceng , 0 , sizeof ceng) , ceng[s] = 1;
		queue <int> q;
		q.push (s);
		while (!q.empty()) {
			int now = q.front();
			q.pop();
			for (int i = head[now] ; i ; i = nxt[i]) {
				int y = to[i];
				if (!edge[i]) continue;
				if (ceng[y]) continue;
				ceng[y] = ceng[now] + 1;
				q.push (y);
				if (y == t) return 1;
			}
		}
		return 0;
	}
	int dinic (int now , int flow) {
		if (now == t) return flow;
		int rest = flow;
		for (int i = head[now] ; i && rest ; i = nxt[i]) {
			int y = to[i];
			if (!edge[i]) continue;
			if (ceng[y] != ceng[now] + 1) continue;
			int inc = dinic (y , min (rest , edge[i]) );
			if (!inc) ceng[y] = -1;
			edge[i] -= inc , edge[i ^ 1] += inc , rest -= inc;
		}
		return flow - rest;
	}
}
void solve () {
	netflow::tot = 1 , memset (netflow::head , 0 , sizeof netflow::head) , netflow::s = 0 , netflow::t = N - 2 , netflow::ans = 0;
	cin >> n >> m;
	for (int i = 1;i <= m;++i) cin >> E[i].u >> E[i].v >> E[i].w;
	cin >> U >> V >> L;
	netflow::s = U , netflow::t = V;
	for (int i = 1;i <= m;++i) if (E[i].w < L) netflow::add (E[i].u , E[i].v , 1) , netflow::add (E[i].v , E[i].u , 1);
	int res1 = 0 , res2 = 0;
	while ( netflow::bfs() ) netflow::ans += netflow::dinic (netflow::s , INF);
	res1 = netflow::ans , netflow::ans = 0;
	netflow::tot = 1 , memset (netflow::head , 0 , sizeof netflow::head) , netflow::s = U , netflow::t = V , netflow::ans = 0;
	for (int i = 1;i <= m;++i) if (E[i].w > L) netflow::add (E[i].u , E[i].v , 1) , netflow::add (E[i].v , E[i].u , 1);
	while ( netflow::bfs() ) netflow::ans += netflow::dinic (netflow::s , INF);
	res2 = netflow::ans;
	return cout << res1 + res2 << "\n" , void();
}
signed main () {
	ios::sync_with_stdio(false) , cin.tie(0) , cout.tie(0);
	int T = 1;
	while (T--) solve ();
	return 0;
}
```
