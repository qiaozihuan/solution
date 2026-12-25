记机场 $i$ 的维护时间为 $A_i$。

首先我们考虑如果一架飞机先把航班 A 飞完还来得及飞航班 B，就把航班 A 向 B 连一条有向边。

记 $E_{i,j}$ 表示让一个在 $i$ 机场目前满油的飞机到达 $j$ 机场并且满油需要多少时间。初始 $E_{i,j}=[i\ne j](T_{i,j}+A_j)$ 跑 floyd 即可。然后大力建图，这样问题就转化成了：

给定一个有向图，要用最少的路径条数使得每个点都被经过至少一次。

如果这是一个 DAG 那我们直接套板子，将每个点拆成入点和出点，一条有向边 $(u,v)$ 就是 $u$ 的出点和 $v$ 的入点连边，这样连出来一个二分图，最小路径覆盖就是原图点数减去最大匹配。

但是上面的板子实际是求 **DAG 不相交路径**最小覆盖的，由于神秘数据范围导致建出来的图有环，我们 tarjan 缩点再套板子即可。

至于不相交，注意到有边 $(u,v),(v,w)$ 就一定有 $(u,w)$，所以不影响。

:::success[Code]
```cpp
#include<bits/stdc++.h>
using namespace std;
int n,m,a[505],t[505][505],tt[505][505],g[1005][1005];
int x[505],y[505],d[505],S,T,q[1005],hd,tl,dis[1005];
int dft,dfn[505],low[505],bl[505],scc,stk[505],tp;
void tarjan(int x){
	dfn[x]=low[x]=++dft;
	stk[++tp]=x;
	for(int i=1;i<=m;++i){
		if(!g[x][i])continue;
		if(!dfn[i]){
			tarjan(i);
			low[x]=min(low[x],low[i]);
		}else if(!bl[i])low[x]=min(low[x],dfn[i]);
	}
	if(dfn[x]==low[x]){
		bl[x]=++scc;
		while(stk[tp--]!=x)bl[stk[tp+1]]=scc;
	}
}
bool bfs(){
	for(int i=1;i<=T;++i)dis[i]=-1;
	hd=1,tl=1,q[1]=S,dis[S]=1;
	while(hd<=tl){
		int h=q[hd++];
		for(int i=1;i<=T;++i)if(g[h][i]&&!~dis[i])dis[i]=dis[h]+1,q[++tl]=i;
	}
	return ~dis[T];
}
int dfs(int x,int y){
	if(x==T)return y;
	int sum=0;
	for(int i=1;i<=T&&y;++i)if(g[x][i]&&dis[i]==dis[x]+1){
		int tmp=dfs(i,1);
		sum+=tmp,y-=tmp,g[x][i]-=tmp,g[i][x]+=tmp;
	}
	if(sum==0)dis[x]=-1;
	return sum;
}
signed main(){
	ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);
	cin>>n>>m;
	for(int i=1;i<=n;++i)cin>>a[i];
	for(int i=1;i<=n;++i)for(int j=1;j<=n;++j)cin>>t[i][j];
	for(int i=1;i<=n;++i)for(int j=1;j<=n;++j)tt[i][j]=(i!=j)*(t[i][j]+a[j]);
	for(int k=1;k<=n;++k)for(int i=1;i<=n;++i)for(int j=1;j<=n;++j)tt[i][j]=min(tt[i][j],tt[i][k]+tt[k][j]);
	for(int i=1;i<=m;++i)cin>>x[i]>>y[i]>>d[i];
	for(int i=1;i<=m;++i)for(int j=1;j<=m;++j)if(d[i]+t[x[i]][y[i]]+a[y[i]]+tt[y[i]][x[j]]<=d[j])g[i][j]=1;
	for(int i=1;i<=m;++i)if(!dfn[i])tarjan(i);
	for(int i=1;i<=scc;++i)for(int j=1;j<=scc;++j)t[i][j]=0;
	for(int i=1;i<=m;++i)for(int j=1;j<=m;++j)if(g[i][j])t[bl[i]][bl[j]]|=bl[i]!=bl[j];
	S=scc*2+1,T=scc*2+2;
	for(int i=1;i<=T;++i)for(int j=1;j<=T;++j)g[i][j]=0;
	for(int i=1;i<=scc;++i)for(int j=1;j<=scc;++j)g[i][j+scc]=t[i][j];
	for(int i=1;i<=scc;++i)g[S][i]=1,g[i+scc][T]=1;
	while(bfs())scc-=dfs(S,10000);
	cout<<scc<<"\n";
	return 0;
}
```
:::
