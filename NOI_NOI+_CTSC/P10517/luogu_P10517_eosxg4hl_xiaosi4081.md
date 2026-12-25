题意简述：给定一个无向图，所有点权值初始为 $0$。有 $q$ 次操作，每次可以使一个点的权值异或上 $1$，每次操作后询问有多少个权值为 $0$ 的点删除后不影响所有权值为 $1$ 的点的连通性。

无向图连通性问题，还有删点，可以想到圆方树。在查询时记录当前权值为 $1$ 的点的个数 $cnt_1$。以及建出圆方树后对所有权值为 $1$ 的点建虚树，然后求虚树上包含的圆点个数 $tot$，则答案为 $n-cnt_1-(tot-cnt_1)$ 即为 $n-tot$。

考虑如何求 $tot$。考虑用 set 维护所有权值为 $1$ 的点并按 dfn 序排序。其中相邻的点的路径边权和（认定 dfn 序最小的点和 dfn 序最大的点相邻）之和为虚树边权和的两倍。考虑一个点点权为 $1$ 当且仅当这个点为虚点，可以使虚树的边权定为其儿子的点权，再对所有 set 中的点的 lca 特殊处理即可。


::::info[代码]
```c++
#include<bits/stdc++.h>
using namespace std;
const int N = 1e5+5, N2 = 2e5+5;
int n, m, q, k, a[N];
vector<int> g[N], g2[N2];
int low[N], dfn[N2], dfncnt, stk[N], top;
void tarjan(int u){
	low[u] = dfn[u] = ++dfncnt;
	stk[++top] = u;
	for(auto v:g[u]){
		if(!dfn[v]){
			tarjan(v);
			low[u] = min(low[u], low[v]);
			if(low[v] == dfn[u]){
				int x = 0; ++k;
				while(x != v){
					x = stk[top--];
					g2[x].push_back(k);
					g2[k].push_back(x);
				} 
				g2[u].push_back(k);
				g2[k].push_back(u);
			}
		} else low[u] = min(low[u], dfn[v]);
	}
}
int dep[N2], dis[N2], f[N2][18];
void dfs(int u, int fa){
	dfn[u] = ++dfncnt;
	f[u][0] = fa; dep[u] = dep[fa]+1;
	dis[u] = dis[fa]+(u <= n);
	for(int i = 1; i <= 17; i++) f[u][i] = f[f[u][i-1]][i-1];
	for(auto v:g2[u]) if(v != fa) dfs(v, u);
}
int lca(int a, int b){
	if(dep[a] > dep[b]) swap(a, b);
	while(dep[a] < dep[b]) b = f[b][__lg(dep[b]-dep[a])];
	if(a == b) return a;
	for(int i = 17; i >= 0; i--) if(f[a][i] != f[b][i]){
		a = f[a][i], b = f[b][i];
	} return f[a][0];
}
int len(int a, int b){
	return dis[a]+dis[b]-dis[lca(a, b)]*2;
}
#define pii pair<int, int>
set<pii> st;
int now;
pii findlr(auto cur){
	int l;
	if(cur == st.begin()) l = (*(--st.end())).second;
	else cur--, l = (*cur).second, cur++;
	int r; ++cur;
	if(cur == st.end()) r = (*(st.begin())).second;
	else r = (*cur).second;
	return {l, r};
}
void ins(int x){
	st.insert({dfn[x], x});
	if(st.size() == 1) return;
	auto cur = st.find({dfn[x], x});
	pii rs = findlr(cur);
	int l = rs.first, r = rs.second;
	now = now-len(l, r)+len(l, x)+len(x, r);
}
void del(int x){
	auto cur = st.find({dfn[x], x});
	if(st.size() == 1) return st.erase(cur), void();
	pii rs = findlr(cur);
	int l = rs.first, r = rs.second;
	now = now-len(l, x)-len(x, r)+len(l, r);
	st.erase(cur);
}
int main(){
	cin >> n >> m >> q; k = n;
	for(int i = 1; i <= m; i++){
		int u, v; cin >> u >> v;
		g[u].push_back(v);
		g[v].push_back(u);
	} tarjan(1); dfncnt = 0;
	dfs(1, 0);
	int cnt1 = 0;
	while(q--){
		int x; cin >> x;
		assert(st.size() != 0 || now == 0);
		if(a[x]){
			del(x), a[x] = 0;
			if(--cnt1 == 0){
				cout << n << '\n';
				continue;
			}
			int L = lca((*(st.begin())).second, (*(--st.end())).second);
			cout << n-now/2-(L <= n) << '\n';
		} else{
			ins(x), a[x] = 1;
			cnt1++;
			int L = lca((*(st.begin())).second, (*(--st.end())).second);
			cout << n-now/2-(L <= n) << '\n';
		}
		
	}
	return 0;
}

```
::::
