题意简述：给定一个无向图，$q$ 次询问，每次询问求删掉一条边或一个点后图中两点是否连通，询问之间互相独立。

无向图连通性问题，还有删点删边，可以想到圆方树。

对于删除点的查询 $A, B, C$：建出圆方树后，若 $C$ 在树上 $A$ 到 $B$ 的路径上，由于树上路径唯一，若断开 $C$ 则 $A, B$ 就不连通。具体实现上可以用 $\rm{dis}(A, C)+\rm{dis}(C, B)$ 是否等于 $\rm{dis}(A, B)$ 判断。

对于删除边的查询 $A, B, G_1, G_2$：若这条边在一个大小大于 $2$ 的点双连通分量中，显然删掉这条边不会改变连通性。若这条边的两个端点自成一个点双连通分量，则找到两个点中间的方点，判断 $A$ 到 $B$ 的路径上是否经过即可。

::::info[代码]
```c++
#include<bits/stdc++.h>
using namespace std;
const int N = 1e5+5;
int n, m, q;
vector<int> g[N], g2[N*2];
int dfn[N], low[N], dfncnt, stk[N], top, cnt;
map<pair<int, int>, int> tag;
void tarjan(int u){
	low[u] = dfn[u] = ++dfncnt;
	stk[++top] = u;
	for(auto v:g[u]){
		if(!dfn[v]){
			tarjan(v);
			low[u] = min(low[u], low[v]);
			if(low[v] == dfn[u]){
				++cnt; int sz = 0;
				int x = 0;
				while(x != v){
					x = stk[top--];
					g2[x].push_back(cnt);
					g2[cnt].push_back(x);
					++sz;
				}
				g2[cnt].push_back(u);
				g2[u].push_back(cnt);
				if(sz == 1) tag[{min(u, v), max(u, v)}] = cnt;
			}
		} else low[u] = min(low[u], dfn[v]);
	}
}
int f[N*2][19], dep[N*2];
void dfs(int u, int fa){
	f[u][0] = fa; dep[u] = dep[fa]+1;
	for(int i = 1; i <= 18; i++) f[u][i] = f[f[u][i-1]][i-1];
	for(auto v:g2[u]) if(v != fa) dfs(v, u);
}
int lca(int a, int b){
	if(dep[a] > dep[b]) swap(a, b);
	while(dep[a] < dep[b]) b = f[b][__lg(dep[b]-dep[a])];
	if(a == b) return a;
	for(int i = 18; i >= 0; i--) if(f[a][i] != f[b][i]) a = f[a][i], b = f[b][i];
	return f[a][0];
}
int dis(int a, int b){
	int l = lca(a, b);
	return dep[a]+dep[b]-dep[l]*2;
}
int main(){
	cin >> n >> m; cnt = n;
	for(int i = 1; i <= m; i++){
		int u, v; cin >> u >> v;
		g[u].push_back(v);
		g[v].push_back(u);
	} tarjan(1);
	dfs(1, 0);
	cin >> q;
	while(q--){
		int op; cin >> op;
		if(op == 1){
			int a, b, g1, g2;
			cin >> a >> b >> g1 >> g2;
			if(g1 > g2) swap(g1, g2);
			if(!tag.count({g1, g2})){
				cout << "yes\n";
				continue;
			}
			int c = tag[{g1, g2}];
			if(dis(a, b) == dis(a, c)+dis(c, b)){
				cout << "no\n";
			} else cout << "yes\n";
		} else{
			int a, b, c; cin >> a >> b >> c;
			if(dis(a, b) == dis(a, c)+dis(c, b)){
				cout << "no\n";
			} else cout << "yes\n"; 
		}
	}
	return 0;
}
```
::::
