我们考虑一个最简单的 $O(m\times n^2)$ 的暴力，最短路用 $O(n^2)$ 的 Dijkstra 来求。

但是在每一次翻转路径中，可以发现有些时候求最短路是没有用的，换句话说，如果翻转的路径不是最短路上的路径，其答案是不会发生变化的。

所以，在枚举翻转的路径时，如果该路径时最短路上的路径，则 $O(n)$ 求整个最短路；若不是，则判断过这个翻转的路径会不会比最短路更优。

时间复杂度 $O(n^3)$。


```cpp
#include <bits/stdc++.h>
#define int long long
using namespace std;
const int N=2e2+5;
const int M=5e4+5;
const int inf=1e12;
int n,m,x[M],y[M],c[M],d[M],dis[N][N],swp=0,ans=0,a=0,b=0,to[N];
bool vis[N],line[2][M];
struct node{
	int v,w,d,id,opt;
};
bool cmp(node p,node q){
	return p.w<q.w;
}
vector<node>g[N];
void dij(int s,int flag,int *dist){
	for(int i=1;i<=n;i++){
		dist[i]=inf;
		vis[i]=0;
	}
	dist[s]=0;
	for(int i=1;i<=n;i++){
		int u=0,minn=inf;
		for(int j=1;j<=n;j++){
			if(!vis[j]&&minn>dist[j]){
				minn=dist[j];
				u=j;
			}
		}
		vis[u]=1;
		for(int j=0;j<g[u].size();j++){
			int v=g[u][j].v,w=g[u][j].w,id=g[u][j].id,opt=g[u][j].opt;
			int pos=(swp==id?1:0);
			if(opt==pos&&!vis[v]&&dist[v]>dist[u]+w){
				dist[v]=dist[u]+w;
				to[v]=id;
			}
		}
	}
	for(int i=1;i<=n;i++){
		if(i==s)continue;
		if(flag==0)line[flag][to[i]]=1;
		if(flag==1)line[flag][to[i]]=1;
	}
}
signed main(){
	scanf("%lld%lld",&n,&m);
	for(int i=1;i<=m;i++){
		scanf("%lld%lld%lld%lld",&x[i],&y[i],&c[i],&d[i]);
		g[x[i]].push_back({y[i],c[i],d[i],i,0});
		g[y[i]].push_back({x[i],c[i],d[i],i,1});
	}
	for(int i=1;i<=n;i++)sort(g[i].begin(),g[i].end(),cmp);
	for(int i=1;i<=n;i++)dij(i,(i==1?0:(i==n?1:2)),dis[i]);
	a=dis[1][n],b=dis[n][1];
	ans=a+b;
	for(int i=1;i<=m;i++){
		int res=d[i];
		swp=i;
		if(line[0][i])dij(1,2,dis[0]),res+=dis[0][n];
		else res+=min(a,dis[1][y[i]]+c[i]+dis[x[i]][n]);
		if(line[1][i])dij(n,2,dis[0]),res+=dis[0][1];
		else res+=min(b,dis[n][y[i]]+c[i]+dis[x[i]][1]);
		ans=min(ans,res);
	}
	if(ans>=inf)printf("-1");
	else printf("%lld",ans);
	return 0;
}

```
