题意：考虑构造一种图的过程，一开始图 $G_0$ 为一个三元环。图 $G_1$ 为三个 $G_0$ 拼在一起，并从这三个 $G_0$ 中各取一点形成 $G_1$，依次类推。求能否通过这种构造方式构造出给定的图。

考虑求出圆方树。求出圆方树后考虑最后选择的三个点，其构成一个点双，且其方点连向三个圆点，且方点的所有 $3$ 个子树大小均相等。那么不难发现，这个方点就是树的重心。

![](https://cdn.luogu.com.cn/upload/image_hosting/jnt9zdwl.png)

那么根据上面的递归定义，我们可以用类似点分治的方式。每次先找到树的重心，然后向下递归继续找重心直到方点连向了三个叶子圆点。每次检查重心的度数和子树大小，且重心必须为方点。

注意要判重边和自环。

::::info[代码]
```c++
#include<bits/stdc++.h>
using namespace std;
const int N = 2e5+5, N2 = 4e5+5;
int n, m, q, k, a[N];
vector<int> g[N], g2[N2];
int low[N], dfn[N], dfncnt, stk[N], top;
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
int siz[N2], Tsiz, vis[N2], rt, rtsz;
void findrt(int u, int fa){
	siz[u] = 1;
	int mx = 0;
	for(auto v:g2[u]) if(v != fa && !vis[v]){
		findrt(v, u);
		siz[u] += siz[v];
		mx = max(mx, siz[v]);
	} mx = max(mx, Tsiz-siz[u]);
	if(mx < rtsz) rt = u, rtsz = mx;
}
void dfs(int u, int fa){
	siz[u] = 1;
	for(auto v:g2[u]) if(v != fa && !vis[v]) dfs(v, u), siz[u] += siz[v];
}
bool dfz(int u){
	if(g2[u].size() != 3 || u <= n) return 0; 
	vis[u] = 1; dfs(u, 0);
	int x = siz[g2[u][0]];
	for(auto v:g2[u]) if(siz[v] != x) return 0;
	int ans = 1;  
	for(auto v:g2[u]) if(!vis[v]){
		if(siz[v] == 1) continue;
		Tsiz = siz[v]; rt = 0, rtsz = 1e9;
		findrt(v, u);
		ans &= dfz(rt);
		if(!ans) return 0;
	} return 1;
}
map<pair<int, int>, bool > mp;
int main(){
	cin >> n >> m; k = n;
	for(int i = 1; i <= m; i++){
		int u, v; cin >> u >> v;
		if(u == v){
			cout << "ne";
			exit(0);
		}
		if(u > v) swap(u, v); 
		if(mp.count({u, v})){
			cout << "ne";
			exit(0);
		}
		g[u].push_back(v);
		g[v].push_back(u);
		mp[{u, v}] = 1;
	} tarjan(1); 
	Tsiz = k; 
	rtsz = 1e9; findrt(1, 0);
	if(dfz(rt)) cout << "da\n";
	else cout << "ne\n";
	return 0;
}
```
::::
