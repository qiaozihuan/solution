# 题意

求 DAG 上最长路径时走过的边的字典序最小。输出两者之和。

# 分析

DAG 上最长路，显然是拓扑排序，考虑怎么求字典序。显然，直接存下来是肯定不行的，我们考虑一种优美的思路。

倍增。明显，讨论的这个点之前的所有点都是已经确定的。因此，我们可以维护每个点的倍增数组，以此找到两个转移边集的 $lcp$ 。在实现方面，可以参考树上倍增，记录一个深度和哈希值，然后比较第一个不同位置的边权即可。

实际上，这种思路可以拓展，这里不用保证是一个 DAG，仅仅有向图就可以了，思路类似。

# 代码

```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
typedef unsigned long long ull;
const int N=2e5+10,M=4e5+10;
const ull sd=13331;
int n,m,h[N],ne[M],e[M],w[M],idx,du[N],q[N],hh,tt,f[N][20],dp[N],dep[N];
ll s[N];
ull g[N][20],pw[N];
bool vis[N];
inline void add(int u,int v,int x){
	ne[++idx]=h[u],h[u]=idx,e[idx]=v,w[idx]=x;
}
inline bool check(int u,int v){
	for(int i=19;~i;--i){
		if(dep[u]>(1<<i)&&g[u][i]==g[v][i]) u=f[u][i],v=f[v][i];
	}
	return g[u][0]>g[v][0];
}
int main(){
	scanf("%d%d",&n,&m);
	for(int i=1,x,y,z;i<=m;++i){
		scanf("%d%d%d",&x,&y,&z);
		add(y,x,z);
		++du[x];
	}
	hh=1;
	pw[0]=1;
	for(int i=1;i<=n;++i){
		if(!du[i]) q[++tt]=i;
		pw[i]=pw[i-1]*sd;
	}
	while(hh<=tt){
		int u=q[hh++];
		dep[u]=dep[f[u][0]]+1;
		s[u]=s[f[u][0]]+g[u][0];
		for(int i=1;1<<i<dep[u];++i){
			f[u][i]=f[f[u][i-1]][i-1];
			g[u][i]=g[f[u][i-1]][i-1]*pw[1<<(i-1)]+g[u][i-1];
		}
		for(int i=h[u];i;i=ne[i]){
			int v=e[i];
			if(dp[v]<dp[u]+1) dp[v]=dp[u]+1,f[v][0]=u,g[v][0]=w[i];
			else if(dp[v]==dp[u]+1&&(w[i]<g[v][0]||(w[i]==g[v][0]&&check(f[v][0],u)))) dp[v]=dp[u]+1,f[v][0]=u,g[v][0]=w[i];
			--du[v];
			if(!du[v]) q[++tt]=v;
		}
	}
	for(int i=1;i<=n;++i){
		printf("%d %lld\n",dp[i],s[i]);
	}
	return 0;
}
```
