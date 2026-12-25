经典转换，先令 $C=[A \ne B]$，然后转化为是否将 $C$ 通过操作变化为全 $0$，然后差分从区间操作变为两个点操作，然后操作为除了 $n+1$，其它全部变为 $0$。

观察到操作后连通块和奇偶性不变，所以连通块和为奇数直接全部无解，下面的默认连通块和都是偶数。

然后我们来证明若连通块和为偶数时一定有解，只需要在该连通块的生成树上自底向上操作为 $1$ 的节点即可。

如果一条边不是桥，那么不会改变整张图连通性，如果是桥，则仅需判断非包含 $n+1$ 连通块那一侧的连通块是否是奇数即可，时间复杂度 $\mathcal{O}(\sum n+m)$，可以通过。

:::success[参考代码]
```cpp
#include<iostream>
#include<string>
#include<vector>

using namespace std;

const int N = 2e5 + 10;
int t, n, nn, m, u[N], v[N], dfn[N], low[N], rep[N], rep2[N];
string s1, s2;
bool b[N], s[N], vis[N], vis2[N], vis3[N], brg[N], ans[N];
vector<pair<int, int> > g[N];
vector<pair<int, int> > G[N];

void dfs(int u, int f){
	dfn[u] = low[u] = ++nn;
	bool fg = 1;
	for(auto ed: g[u]){
		int v = ed.first;
		if(v == f) continue;
		if(!dfn[v]){
			dfs(v, u); low[u] = min(low[u], low[v]);
		}
		else low[u] = min(low[u], dfn[v]);
		if(dfn[u] < low[v]) brg[ed.second] = 1;
	}
}

bool dfs2(int u){
	if(vis[u]) return 0;
	vis[u] = 1;
	bool res = b[u];
	for(auto ed: g[u]){
		int v = ed.first;
		res ^= dfs2(v);
	}
	return res;
}

void dfs3(int u, int r){
	if(vis2[u]) return;
	vis2[u] = 1; rep[u] = r;
	for(auto ed: g[u]){
		int v = ed.first, id = ed.second;
		if(brg[id]) continue;
		dfs3(v, r);
	}
}

void dfs4(int u){
	if(vis3[u]) return;
	vis3[u] = 1;
	for(auto ed: G[u]){
		int v = ed.first, id = ed.second;
		if(vis3[v]) continue;
		dfs4(v);
		if(s[v] == 1) ans[id] = 0;
		s[u] ^= s[v];
	}
}

int main(){
	cin >> t;
	while(t--){
		cin >> n >> m >> s1 >> s2;
		for(int i = 1; i <= n; i++){
			b[i] = (s1[i-1] != s2[i-1]);
		}
		for(int i = n; i > 1; i--) b[i] ^= b[i-1];
		for(int i = 1; i <= m; i++){
			cin >> u[i] >> v[i]; v[i]++;
			g[u[i]].push_back({v[i], i});
			g[v[i]].push_back({u[i], i});
		}
		for(int i = 1; i <= n; i++) if(!dfn[i]) dfs(i, 0);
		dfs2(n+1); bool fg = 0;
		for(int i = 1; i <= n; i++) fg |= dfs2(i);
		if(fg){
			for(int i = 1; i <= m; i++) cout << 0;
		}
		else{
			dfs3(n+1, n+1);
			for(int i = 1; i <= n; i++){
				dfs3(i, i);
			}
			for(int i = 1; i <= m; i++) ans[i] = 1;
			for(int u = 1; u <= n+1; u++){
				for(auto ed: g[u]){
					int v = ed.first;
					if(rep[u] != rep[v]) G[rep[u]].push_back({rep[v], ed.second});
				}
				s[rep[u]] ^= b[u];
			}
			dfs4(n+1);
			for(int i = 1; i <= n; i++) dfs4(i);
			for(int i = 1; i <= m; i++) cout << ans[i];
		}
		cout << '\n';
		for(int i = 1; i <= n+1; i++){
			low[i] = dfn[i] = vis[i] = vis2[i] = vis3[i] = rep[i] = s[i] = b[i] = 0;
			g[i].clear(); G[i].clear();
		}
		for(int i = 1; i <= m; i++) brg[i] = ans[i] = 0;
		nn = 0;
	}
	return 0;
}

```
:::
