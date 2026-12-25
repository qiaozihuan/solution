先看题目，不难想到要用查分约束，但是题目这边跟常规的差分约束不太一样，但是我们可以发现每个 SCC 中的成绩可以构造出完全不一样的成绩，因为差分约束中的最短路代表两点之间能拉开的最大差距，所以可以用 Floyd 算法算出每个 SCC 中的不同成绩数量（最短路最大值），累加即可。

参考代码：

```#include<bits/stdc++.h>
#define int long long
using namespace std;
inline int read(){
	int n=0,f=1;
	char c=getchar();
	while(c<'0'||c>'9')
	{
		if(c=='-')f=-1;
		c=getchar();
	}
    while(c>='0'&&c<='9')n=n*10+c-'0',c=getchar();
	return n*f;
}
const int N=605,M=2e5+5;
int n,m1,m2;
int d[N][N],mmax[N];
int st[N],top,inst[N],now,dfn[N],low[N],scc[N],cnt;
void tarjan(int u){
	dfn[u]=low[u]=++now;
	st[++top]=u,inst[u]=1;
    for(int i=1;i<=n;++i){
    	if(d[u][i]<2){
    		if(!dfn[i])tarjan(i),low[u]=min(low[u],low[i]);
    		else if(inst[i])low[u]=min(low[u],dfn[i]);
		}
	}
	if(dfn[u]==low[u]){
		++cnt;
		int v;
		do{
			v=st[top];
			scc[v]=cnt;
			--top;
			inst[v]=0;
		}while(v!=u);
	}
}
signed main(){
	memset(d,0x3f,sizeof d);
	n=read(),m1=read(),m2=read();
	for(int i=1;i<=m1;++i){
		int u=read(),v=read();
		d[u][v]=min(d[u][v],1ll);
		d[v][u]=min(d[v][u],-1ll);
	}
	for(int i=1;i<=m2;++i){
		int u=read(),v=read();
		d[v][u]=min(d[v][u],0ll);
	}
	for(int i=1;i<=n;++i){
		d[i][i]=0;
		if(!dfn[i])tarjan(i);
	}
	int ans=cnt;
	for(int k=1;k<=n;++k){
		for(int i=1;i<=n;++i){
			if(scc[i]!=scc[k])continue;
			for(int j=1;j<=n;++j){
				if(scc[j]!=scc[k])continue;
				d[i][j]=min(d[i][j],d[i][k]+d[k][j]);
			}
		}
	}
	for(int i=1;i<=n;++i){
		if(d[i][i]){
			printf("NIE\n");
			return 0;
		}
	}
	for(int i=1;i<=n;++i)
		for(int j=1;j<=n;++j)
			if(scc[i]==scc[j])
				mmax[scc[i]]=max(mmax[scc[i]],d[i][j]);
	for(int i=1;i<=cnt;++i)ans+=mmax[i];
	printf("%lld\n",ans);
	return 0;
}
```
