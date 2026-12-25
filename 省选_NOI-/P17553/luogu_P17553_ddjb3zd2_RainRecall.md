考虑对于第一棵树的边 $(u,v)$，令其分成的两个部分的两个点分别为 $1$ 颜色和 $2$ 颜色，那么判定一个点的颜色容易 $O(1)$ 做到（dfs 序）。那么我们就是需要在第二棵树的路径 $u\sim v$ 上找到一条边，满足其两个端点颜色不同。

本题需要用到的关键结论其实是，如果一个链两端颜色不同，那么必定中间存在一个颜色不同的边。

你会说这不是废话吗，但是其实你对着这个做就做完了。具体来说，$u,v$ 的颜色显然不同，考虑 $u,v$ 的 lca，设为 $w$，保留 $u,v$ 中与其颜色不同的那个点（不妨设为 $u$），然后要求解的路径变成一条 $u\sim w$ 的直链。在上面进行倍增，找到 $u$ 的一个祖先 $x$，如果 $x$ 和 $u$ 颜色不同，把 $w$ 设为 $x$，否则把 $u$ 设为 $x$。

总时间复杂度 $O(n\log n)$。

::::success[代码]

```cpp
#include<bits/stdc++.h>
#define pi pair<int,int>
#define N 200005
using namespace std;
int n,st[N],en[N],idx;
vector<pi>e[N],g[N];
void dfs1(int u,int fa){
	st[u]=++idx;
	for(pi c:e[u]){
		int v=c.first;
		if(v==fa)continue;
		dfs1(v,u);
	}
	en[u]=idx;
}
int f[20][N],dep[N],an[N],df[N];
void dfs2(int u,int fa){
	f[0][u]=fa;dep[u]=dep[fa]+1;
	for(int i=1;i<=19;++i)f[i][u]=f[i-1][f[i-1][u]];
	for(pi c:g[u]){
		int v=c.first;
		if(v==fa)continue;
		dfs2(v,u);
		df[v]=c.second;
	}
}
int lca(int u,int v){
	if(dep[u]<dep[v])swap(u,v);
	for(int i=19;i>=0;--i)if(dep[u]-dep[v]>=(1<<i))u=f[i][u];
	if(u==v)return u;
	for(int i=19;i>=0;--i)if(f[i][u]!=f[i][v])u=f[i][u],v=f[i][v];
	return f[0][u];
}
int co(int rt,int u){
	return st[rt]<=st[u]&&st[u]<=en[rt]; 
}
int solve(int v,int u){
	int w=lca(u,v);
//	cout<<u<<" "<<v<<" "<<w<<'\n';
	if(co(v,v)!=co(v,w))u=v;
	int dis=dep[u]-dep[w];
	for(int i=19;i>=0;--i){
		if(dis>(1<<i)){
			int x=f[i][u];
			if(co(v,x)!=co(v,u))dis=1<<i,w=x;
			else dis-=(1<<i),u=x;
		}
	}
//	cout<<"qwq "<<dis<<'\n'; 
	return df[u];
}
void dfs3(int u,int fa){
	for(pi c:e[u]){
		int v=c.first;
		if(v==fa)continue;
		dfs3(v,u);
		an[c.second]=solve(v,u);
	}
}
int main(){
	ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);
	cin>>n;
	for(int i=1;i<n;++i){
		int u,v;cin>>u>>v;
		e[u].push_back({v,i});e[v].push_back({u,i});
	}
	for(int i=1;i<n;++i){
		int u,v;cin>>u>>v;
		g[u].push_back({v,i});g[v].push_back({u,i});
	}
	dfs1(1,0);
	dfs2(1,0);
	dfs3(1,0);
	for(int i=1;i<n;++i)cout<<an[i]<<'\n';
	return 0;
}
```
