## 关键词：虚树，rank1 代码
### 思路：
先求最短路径树，Dijkstra 可以很轻松的解决。

接着显然对每个询问建出虚树，然后在虚树上 DP。

而转移则显然是决策直接把 $u,v$ 边砍断或者在 $v$ 内全部砍断。

$f_u = \sum_{v\in son_u} \min(dis(u, v), f_v)$
### Code：
```cpp
#include<bits/stdc++.h>
#define ll long long
using namespace std;

const int Maxn = 5e4+5, Maxm = 1e5+5;

namespace EDGE {
	int sz, head[Maxn];
	struct Edge { int next, to, val; } edge[Maxm*10];
	inline void Add_edge(int u, int v, int w) {
		// printf("Add_edge(%d, %d, %d)\n", u, v, w);
		edge[++sz] = {head[u], v, w};
		head[u] = sz;
	}
	inline void edge_memset(int N) { sz = 0, memset(head+1, 0, N*4); }
} using namespace EDGE;

namespace Josh_zmf {
	
	int N, M, Q, root; bool col[Maxn];
	int dfnnum, dfn[Maxn], nfd[Maxn], dep[Maxn], st[Maxn][20], logg[Maxn];
	struct Bian { int u, v, w; } bian[Maxm];

	inline void dfs(int u, int faa) {
		nfd[dfn[u] = ++dfnnum] = u, st[dfn[u]][0] = faa;
		for(int i=head[u], v; i; i=edge[i].next) {
			v = edge[i].to;
			if(v == faa)	continue;
			dep[v] = dep[u] + edge[i].val, dfs(v, u);
		}
	}

	inline int solve(int u) {
		if(col[u])	return INT_MAX;
		int res = 0;
		for(int i=head[u]; i; i=edge[i].next)	res += min(edge[i].val, solve(edge[i].to));
		return res;
	}

	inline int main() {
		cin>> N>> M>> root>> Q;
		for(int i=1, u, v, w; i<=M; i++) {
			cin>> u>> v>> w, bian[i] = {u, v, w};
			Add_edge(u, v, w), Add_edge(v, u, w);
		}
	// puts("_____________________");
		auto Build_Tree = [&](int s) -> void {
			static int dis[Maxn], pre[Maxn], pre_w[Maxn]; static bool vis[Maxn]; 
			struct Dij {
				int u, dis;
				bool operator < (const Dij &a) const { return dis > a.dis; }
			}; priority_queue <Dij> h;
			memset(dis+1, 0x3f, N*4);
			dis[s] = 0, h.push({s, dis[s]});
			for(int u; !h.empty(); ) {
				u = h.top().u; h.pop();
				if(vis[u])	continue; 
				vis[u] = 1;
				for(int i=head[u], v, w; i; i=edge[i].next) {
					v = edge[i].to, w = edge[i].val;
					if(dis[u]+w < dis[v]) {
						dis[v] = dis[u] + w, pre[v] = u, pre_w[v] = w;
						h.push({v, dis[v]});
					} else if(dis[u]+w == dis[v]) {
						if(u < pre[v])	pre[v] = u, pre_w[v] = w;
					}
				}
			}
			edge_memset(N);
			for(int u=1; u<=N; u++)	if(pre[u])	Add_edge(pre[u], u, pre_w[u]);
		}; Build_Tree(root);
	// puts("_____________________");
		auto get = [&](const int &u, const int &v) { return dfn[u] < dfn[v] ?u :v; };
		auto Build_LCA = [&]() -> void {
			dfs(root, 0);
			for(int i=2; i<=N; i++)	logg[i] = logg[i/2] + 1;
			for(int j=1; j<=logg[N]; j++)
				for(int i=1; i+(1<<j)-1<=N; i++)
					st[i][j] = get(st[i][j-1], st[i+(1<<(j-1))][j-1]);
		}; Build_LCA();
		auto LCA = [&](int u, int v) {
			if(u == v)	return u;
			if(dfn[u] > dfn[v])	swap(u, v);
			u = dfn[u]+1, v = dfn[v];
			int k = logg[v-u+1];
			return get(st[u][k], st[v-(1<<k)+1][k]);
		};
		auto Build_VirtuaTree = [&](int *tmp, int tot) {
			sort(tmp+1, tmp+1+tot, [&](const int &u, const int &v) { return dfn[u] < dfn[v]; } );
			static int stk[Maxn]; int top = 1; head[root] = 0, stk[top] = root;
			for(int i=1, lca; i<=tot; i++) {
				if(tmp[i] == root)	continue;
				lca = LCA(tmp[i], stk[top]);
				if(lca != stk[top]) {
					for(; dfn[lca]<dfn[stk[top-1]]; top--)	Add_edge(stk[top-1], stk[top], dep[stk[top]]-dep[stk[top-1]]);
					if(lca != stk[top-1])	head[lca] = 0, Add_edge(lca, stk[top], dep[stk[top]]-dep[lca]), stk[top] = lca;
					else 	Add_edge(lca, stk[top], dep[stk[top]]-dep[lca]), top--;
				}
				head[tmp[i]] = 0, stk[++top] = tmp[i];
			}
			for(; --top; )	Add_edge(stk[top], stk[top+1], dep[stk[top+1]]-dep[stk[top]]);
		};
		for(int tot, opt, res; Q--; ) {
			static int tmp[Maxn];
			cin>> opt>> tot;
			for(int i=1; i<=tot; i++)	cin>> tmp[i];
			if(opt == 0) { // 反转
				for(int i=1; i<=tot; i++)	col[tmp[i]] ^= 1;
			} else { // 查询，建虚树 
				Build_VirtuaTree(tmp, tot);
				res = solve(root);
				cout<< (res==0 ?-1 :res)<< '\n';
			}
			// puts("______________________");
		}
		return 0;
	}

}

int main() {
	Josh_zmf::main();
	return 0;
}
```
### 结语：
都看到这里了，点个赞再走吧。：）
