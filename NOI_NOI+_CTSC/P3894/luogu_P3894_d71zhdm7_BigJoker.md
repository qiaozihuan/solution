思想简单，但是比较锻炼代码实现能力和细节的题。

设起点为 $(s_0,s_1)$，终点 $(t_0,t_1)$，并且钦定让国家编号尽可能小的在前面。

考虑分类讨论：

* $s_0=t_0$，即两个点在同一个首都。

这种情况的答案第一种是直接树上两点的距离。

另外一种情况就是从起点到隔壁树上的叶子节点再回来，最后到达终点。

两种情况取最小值。

* $s_0\not= t_0$，即两个点在不同的国家，需要穿过中间的国家。

那么这个过程可以分成几个流程：

从起点出发到达当前子树的某个叶子节点，然后从该子节点达到隔壁树的叶子节点，然后如果这棵树是终点，就需要从叶子节点到达终点，否则就要到达另一个叶子节点，接着到达下一棵树。

分析完了上面这个流程，接下来考虑如何处理部分。

对于一种情况，树上两点距离要求两点 $\operatorname{lca}$ 好像可以使用述链剖分，倍增空间好像会 MLE，至于另一种方法，可以先预处理每个点到最近的叶子节点距离。求这个东西需要 dfs 两次，一次找自己的子节点，另一次找自己的父节点，因为有可能最近的子节点并不在自己的子树上。然后计算到隔壁子树回来加上传送门的代价即可。

另外一种情况，如果每次都直接遍历，一次复杂度可以到达 $\Theta(n)$ 所以考虑使用前缀和，从一棵树转移到另一棵树可以看作：是求解一棵树最近的两个叶子节点的距离。可以使用 dfs 实现。

另外还需要判断无解的情况，相当于整棵树是一条链，只有一个叶子节点，也用前缀和即可。

```cpp
#include<bits/stdc++.h>
#define mem(a,x) memset(a,x,sizeof(a))
#define re register
#define il inline
using namespace std;
typedef pair<int,int>PII;
const int N=1e6+5;
const int M=3.5e5+5;
int n,q;
int idx,m[M],ltop[N],sz[N],son[N],dep[N],p[N],tag[M],rt[M];
int dis[N],fdis[N],f[N];
vector<PII>g[N];
vector<int>vis[M];
il int dfs1(int u,int fa){
	p[u]=fa;
	if(~fa) dep[u]=dep[fa]+1;
	else dep[u]=1;
	sz[u]=1;
	if(g[u].size()==1 && ~fa){
		dis[u]=0;
		return 1e9;
	}
	int fn=1e9,fnn=1e9,ans=1e9;
	for(auto v:g[u])
		if(v.first!=fa) fdis[v.first]=fdis[u]+v.second,ans=min(ans,dfs1(v.first,u)),sz[u]+=sz[v.first],dis[u]=min(dis[u],dis[v.first]+v.second);
	for(auto v:g[u]){
		if(v.first==fa) continue;
		if(son[u]==-1) son[u]=v.first;
		else if(sz[v.first]>son[u]) son[u]=v.first;
	}
	for(auto v:g[u]){
		if(v.first!=fa){
			if(v.second+dis[v.first]<fn) fnn=fn,fn=v.second+dis[v.first];
			else if(v.second+dis[v.first]<fnn) fnn=v.second+dis[v.first];
		}
	}
	return min(ans,fn+fnn);
}
il void dfs2(int u,int top){
	ltop[u]=top;
	if(~son[u]) dfs2(son[u],top);
	for(auto v:g[u])
		if(son[u]!=v.first && p[u]!=v.first) dfs2(v.first,v.first);
}
il void dfs3(int u){
	for(auto v:g[u])
		if(p[u]!=v.first) dis[v.first]=min(dis[v.first],dis[u]+v.second),dfs3(v.first);
}
il int lca(int u,int v){
	int ans=fdis[u]+fdis[v];
	while(ltop[u]!=ltop[v]){
		if(dep[ltop[u]]<dep[ltop[v]]) swap(u,v);
		u=p[ltop[u]];
	}
	return ans-2*fdis[dep[u]<dep[v]?u:v];
}
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	cin>>n;
	mem(dis,0x3f3f3f3f),mem(son,-1);
	for(re int _=1;_<=n;_++){
		cin>>m[_];
		for(re int i=0;i<m[_];i++)
			vis[_].push_back(-1);
		for(re int i=1,u,v,w;i<m[_];i++){
			cin>>u>>v>>w;
			if(vis[_][u]==-1) vis[_][u]=idx++;
			if(vis[_][v]==-1) vis[_][v]=idx++;
			u=vis[_][u],v=vis[_][v],g[u].push_back(PII(v,w)),g[v].push_back(PII(u,w));
		}
		rt[_]=vis[_][0];
		int now=dfs1(rt[_],-1);
		dfs2(rt[_],rt[_]),dfs3(rt[_]);
		tag[_]=tag[_-1],f[_]=f[_-1];
		if(now==1e9) tag[_]++;
		else f[_]+=now;
	}
	cin>>q;
	while(q--){
		int s0,s1,e0,e1;
		cin>>s0>>s1>>e0>>e1;
		if(s0>e0) swap(s0,e0),swap(s1,e1);
		s0++,e0++,s1=vis[s0][s1],e1=vis[e0][e1];
		if(s0==e0){
			int x1=lca(s1,e1),x2=1e9;
			if(s1==e1){
				cout<<0<<'\n';
				continue;
			}
			if(f[s0+1]-f[s0] && s0<n) x2=min(x2,f[s0+1]-f[s0]+dis[s1]+dis[e1]);
			if(s0>1 && f[s0-1]-f[s0-2]) x2=min(x2,f[s0-1]-f[s0-2]+dis[s1]+dis[e1]);
			cout<<min(x1,x2+2)<<'\n';
		}
		else if(tag[e0-1]-tag[s0]) cout<<-1<<'\n';
		else cout<<dis[s1]+dis[e1]+f[e0-1]-f[s0]+e0-s0<<'\n';
	}
	return 0;
}
```
