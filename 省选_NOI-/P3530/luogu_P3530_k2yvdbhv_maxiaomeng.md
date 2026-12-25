首先，因为有变量的大小关系限制，所以想到差分约束。

具体地，对于第一种限制，连一条 $a_i\to b_i$ 权值为 $1$ 的边和一条 $b_i\to a_i$ 权值为 $-1$ 的边。对于第二种限制连一条 $d_i\to c_i$ 权值为 $0$ 的边。

但是这道题问的不是构造一种方案，而是问不同的变量值最多多少个。

先说结论：**答案是各强连通分量（SCC）任意两点间最短路最大值加 $1$ 的和**

为什么？

首先连接不同 SCC 的边一定是权值为 $0$ 的边。这些边代表某些数大于等于另一些数，可以直接让两个 SCC 中的数差距足够大以满足限制，故每个 SCC 是独立的。

在每个 SCC 中只有一种限制：某个数等于另一个加 $1$。故假如该 SCC 中有数 $l$ 和 $r$，则 $l$ 到 $r$ 中的数都有，所以该 SCC 的方案数为任意两点间最短路最大值加 $1$。当存在负环时，差分约束系统无解。

于是使用 [Kosaraju 算法](https://oi-wiki.org/graph/scc/#kosaraju-%E7%AE%97%E6%B3%95)求 SCC，再用 [Floyd 算法](https://oi-wiki.org/graph/shortest-path/#floyd-%E7%AE%97%E6%B3%95)求全源最短路即可。时间复杂度 $O(n^3)$，虽然 $n\le 600$ 但实际上跑的很快。

:::success[code]
```cpp
#include<bits/stdc++.h>
#define int long long
#define endl '\n'
using namespace std;
const int N=100005,M=605;
int g[M][M],h[M][M],s[N],p,vis[N],scc[N],f[M][M],n,x,y,r,z[N];
void dfs(int x){ // Kosaraju 算法的两个 DFS
	vis[x]=1;
	for(int v=1;v<=n;v++){
		if(g[x][v]<2&&!vis[v]){
			dfs(v);
		}
	}
	s[++p]=x;
}
void dfs2(int x,int o){
	scc[x]=o;
	vis[x]=1;
	for(int v=1;v<=n;v++){
		if(h[x][v]<2&&!vis[v]){
			dfs2(v,o);
		}
	}
}
signed main(){
    ios::sync_with_stdio(0);
    cin.tie(0);
    cout.tie(0);
	cin>>n>>x>>y;
	memset(g,0x3f,sizeof(g));
  // 1. 差分约束建图
	for(int i=1;i<=x;i++){
		int u,v;
		cin>>u>>v;
		g[u][v]=min(g[u][v],1ll);
		g[v][u]=min(g[v][u],-1ll);
	}
	for(int i=1;i<=y;i++){
		int u,v;
		cin>>u>>v;
		g[v][u]=min(g[v][u],0ll);
	}
  // 2. Kosaraju 求 SCC
	for(int i=1;i<=n;i++){
		for(int j=1;j<=n;j++)h[i][j]=g[j][i]; // 建反图
	}
	for(int i=1;i<=n;i++){
		if(!vis[i])dfs(i); // 在正图上后序 DFS，记录搜索顺序
	}
	for(int i=1;i<=n;i++)vis[i]=0;
	for(int i=p;i>=1;i--){
		if(!vis[s[i]])dfs2(s[i],s[i]); // 按后序顺序倒着搜，给 SCC 染色
	}
	for(int i=1;i<=n;i++){
		for(int j=1;j<=n;j++){
			if(scc[i]==scc[j])f[i][j]=g[i][j]; // 只保留 SCC 内边
			else f[i][j]=0x3f3f3f3f3f3f3f3f;
		}
	}
  // 3. Floyd 算法
	for(int k=1;k<=n;k++){
		for(int i=1;i<=n;i++){
			if(f[i][k]==0x3f3f3f3f3f3f3f3f)continue;
			for(int j=1;j<=n;j++){
				if(f[k][j]!=0x3f3f3f3f3f3f3f3f&&f[i][j]>f[i][k]+f[k][j])f[i][j]=f[i][k]+f[k][j];
			}
		}
	}
	for(int i=1;i<=n;i++){ // 判断负环（f[i][i]<0）
		if(f[i][i]<0)return cout<<"NIE",0;
	}
  // 4. 统计答案
	for(int i=1;i<=n;i++){ // 求每个 SCC 最短路最大值
		for(int j=1;j<=n;j++){
			if(scc[i]==scc[j]&&i!=j){
				z[scc[i]]=max(z[scc[i]],f[i][j]);
			}
		}
	}
	for(int i=1;i<=n;i++){ // 加起来
		if(scc[i]==i){
			r+=z[scc[i]]+1;
		}
	}
	cout<<r;
    return 0;
}
```
:::
