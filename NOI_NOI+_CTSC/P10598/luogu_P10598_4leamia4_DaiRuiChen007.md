[Problem Link](https://www.luogu.com.cn/problem/P10598)

**题目大意**

> 给定左右各 $n$ 个点 $m$ 条边的二分图，求最大的完全二分子图，存在多个求左部点数最多的一个。
>
> 求在这张子图选出 $k$ 条边后，每个点至少有一条出边被选的方案数。
>
> 数据范围：$n\le 50,m,k\le n^2$。

**思路分析**

第一问等价于反图最大独立集，最大化左部点数可以将左部点点权设为 $n+1$，右部点点权设为 $n$，求出最大权闭合子图，跑最大流即可。

第二问只关心前一问求出的左右部点集大小 $x,y$，容斥两边空点数量得到答案为：
$$
\sum_{i=0}^x\sum_{j=0}^y(-1)^{i+j}\binom xi\binom yj\binom{(x-i)(y-j)}{k}
$$
时间复杂度 $\mathcal O(\mathrm{Flow}(n,m)+k^2)$。

**代码呈现**

```cpp
#include<bits/stdc++.h>
using namespace std;
const int inf=1e9;
namespace F {
const int MAXV=205,MAXE=2e5+5;
struct Edge {
	int v,f,lst;
}	G[MAXE];
int S,T,tot=1,hd[MAXV],cur[MAXV],dep[MAXV];
void init() { tot=1,memset(hd,0,sizeof(hd)); }
void adde(int u,int v,int w) { G[++tot]={v,w,hd[u]},hd[u]=tot; }
void link(int u,int v,int w) { adde(u,v,w),adde(v,u,0); }
bool BFS() {
	memcpy(cur,hd,sizeof(cur)),memset(dep,-1,sizeof(dep));
	queue <int> Q;
	Q.push(S),dep[S]=0;
	while(!Q.empty()) {
		int u=Q.front(); Q.pop();
		for(int i=hd[u];i;i=G[i].lst) if(G[i].f&&dep[G[i].v]==-1) {
			dep[G[i].v]=dep[u]+1,Q.push(G[i].v);
		}
	}
	return ~dep[T];
}
int dfs(int u,int f) {
	if(u==T) return f;
	int r=f;
	for(int i=cur[u];i;i=G[i].lst) {
		int v=G[cur[u]=i].v;
		if(G[i].f&&dep[v]==dep[u]+1) {
			int g=dfs(v,min(r,G[i].f));
			if(!g) dep[v]=-1;
			G[i].f-=g,G[i^1].f+=g,r-=g;
		}
		if(!r) return f;
	}
	return f-r;
}
int Dinic() {
	int f=0;
	while(BFS()) f+=dfs(S,inf);
	return f;
}
}
using F::link;
bool g[55][55];
const int MOD=19921228;
int C[2505][2505];
signed main() {
	int n,m,k;
	scanf("%d%d%d",&n,&k,&m);
	for(int i=1,u,v;i<=m;++i) scanf("%d%d",&u,&v),g[u][v]=true;
	int s=F::S=2*n+1,t=F::T=2*n+2;
	for(int i=1;i<=n;++i) link(s,i,101),link(i+n,t,100);
	for(int i=1;i<=n;++i) for(int j=1;j<=n;++j) if(!g[i][j]) link(i,j+n,inf);
	int ans=201*n-F::Dinic();
	int x=ans%100,y=ans/100-x;
	printf("%d %d\n",x,y);
	int tot=x*y;
	for(int i=0;i<=tot;++i) for(int j=C[i][0]=1;j<=i;++j) {
		C[i][j]=(C[i-1][j-1]+C[i-1][j])%MOD;
	}
	int cnt=0;
	for(int i=0;i<=x;++i) for(int j=0;j<=y;++j) if((x-i)*(y-j)>=k) {
		int w=1ll*C[(x-i)*(y-j)][k]*C[x][i]%MOD*C[y][j]%MOD;
		if((i+j)&1) cnt=(cnt+MOD-w)%MOD;
		else cnt=(cnt+w)%MOD;
	}
	printf("%d\n",cnt);
	return 0;
}
```
