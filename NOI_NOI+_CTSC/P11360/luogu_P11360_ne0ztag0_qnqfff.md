### 思路

首先完整的图是存不了的，所以不能直接 tarjan，考虑一些别的算法，桥不存在于任意一个环，于是可以考虑拉出一棵生成树，对于每条非树边，则树上两点间的所有边都不能选，可以直接上树上差分，但有个问题，非树边还是有很多条，容易发现对于非树边我们也只用保留一棵生成树上的边即可。

### 思路

```cpp
#include<bits/stdc++.h>
using namespace std;
int n,m,fa[100010],_fa[100010],f[100010],dep[100010],siz[100010],top[100010],son[100010],tag[100010],vis[100010];vector<int>e[100010];
int find(int x){return fa[x]==x?x:fa[x]=find(fa[x]);}
int _find(int x){return _fa[x]==x?x:_fa[x]=_find(_fa[x]);}
signed main(){
	ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);
	cin>>n>>m;iota(fa+1,fa+1+n,1);iota(_fa+1,_fa+1+n,1);vector<array<int,2>>_e;
	for(int i=1;i<=m;i++){
		int u,v;cin>>u>>v;
		if(find(u)^find(v)){e[u].push_back(v);e[v].push_back(u);fa[find(u)]=find(v);}
		else if(_find(u)^_find(v)){_fa[_find(u)]=_find(v);_e.push_back({u,v});}
	}function<void(int,int)>dfs=[&](int u,int fa){
		f[u]=fa;siz[u]=1;dep[u]=dep[fa]+1;
		for(auto v:e[u]) if(v^fa){dfs(v,u);siz[u]+=siz[v];if(siz[v]>siz[son[u]]) son[u]=v;}	
	};for(int i=1;i<=n;i++) if(!dep[i]) dfs(i,0);
	function<void(int,int)>_dfs=[&](int u,int tp){
		top[u]=tp;if(son[u]) _dfs(son[u],tp);
		for(auto v:e[u]) if(v^f[u]&&v^son[u]) _dfs(v,v);
	};for(int i=1;i<=n;i++) if(!top[i]) _dfs(i,i);
	auto lca=[&](int u,int v){
		while(top[u]^top[v]){
			if(dep[top[u]]<dep[top[v]]) swap(u,v);
			u=f[top[u]];
		}return dep[u]<dep[v]?u:v;
	};for(auto i:_e) tag[i[0]]++,tag[i[1]]++,tag[lca(i[0],i[1])]-=2;
	function<void(int)>upd=[&](int u){
		vis[u]=1;for(auto v:e[u]) if(v^f[u]) upd(v),tag[u]+=tag[v];
		if(!tag[u]&&f[u]) cout<<u<<' '<<f[u]<<'\n';
	};for(int i=1;i<=n;i++) if(!vis[i]) upd(i);
	return 0;
}
```
