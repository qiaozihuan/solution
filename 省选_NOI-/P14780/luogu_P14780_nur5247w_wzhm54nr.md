# 思路

一个复杂度依赖最大深度的做法。

枚举首都，然后在剩下的 $n-1$ 个点里面选出 $k-1$ 个互不遮挡的点作为直辖市。这东西就很背包，于是写出如下代码：

```cpp
void dfs(int u,int fa){
	f[u][0]=1;siz[u]=1;
	for(auto v:g[u])if(v!=fa){
		dfs(v,u);
		memset(t,0,sizeof t);
		for(int i=0;i<=siz[u];i++)
			for(int j=0;j<=siz[v];j++)
				t[i+j]=(t[i+j]+f[u][i]*f[v][j])%mod;
		memcpy(f[u],t,sizeof t);
		siz[u]+=siz[v];
	}
	if(fa)  ++f[u][1]; // 首都不能再被选为直辖市
}
```

暴力对枚举每个节点作为首都，每次跑一遍 $O(n^2)$ 的树上背包，实测本地甚至很难跑过 $600$（也有可能常数写大了或者机子太烂了）。

优化有一个很直接的思路是换根 DP，难点是如何扣掉一个儿子的贡献。由于儿子之间顺序不重要，所以可以认为当前儿子是最后一个被转移的。设 $f$ 是总的背包，$F$ 是转移这个儿子前的背包。我们有 $f_{u,i}=\sum_{j=0}^iF_{i-j}f_{v,j}=F_i+\sum_{j=1}^{i}F_{i-j}f_{v,j}$，移项可得 $F_i=f_{u,i}-\sum_{j=0}^{i-1}F_jf_{v,i-j}$，这样就可以递推了。

分析一下复杂度。第一遍背包显然是 $O(n^2)$ 的。换根部分考虑 $j$ 的枚举范围，显然不超过 $siz_v$，否则值为 $0$。同理 $i$ 的范围也只有 $n-siz_v$，所以满打满算都只有 $\sum siz_v(n-siz_v)$。把这东西画到树上，相当于对于每一条树边贡献都是两侧子树大小之积，这个等于两侧任选两点的距离之和（可以画一下图），这东西满打满算都不超过 $O(n^2l)$，本题中 $l=35$。

# 代码

调了好久，但其实不长。

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int N=3005,mod=1e9+7;
int n,f[N][N],t[N],siz[N],ans[N];
vector<int> g[N];
void dfs(int u,int fa){
	f[u][0]=1;siz[u]=1;
	for(auto v:g[u])if(v!=fa){
		dfs(v,u);
		memset(t,0,sizeof t);
		for(int i=0;i<=siz[u];i++)
			for(int j=0;j<=siz[v];j++)
				t[i+j]=(t[i+j]+f[u][i]*f[v][j])%mod;
		memcpy(f[u],t,sizeof t);
		siz[u]+=siz[v];
	}
	if(fa)  ++f[u][1];
}
void dfs2(int u,int fa){
	for(int i=1;i<=n;i++)  ans[i]=(ans[i]+f[u][i-1])%mod;
	for(auto v:g[u])if(v!=fa){
		siz[u]-=siz[v];
		for(int i=1;i<=siz[u];i++)
			for(int j=1;j<=min(i,siz[v]);j++)
				f[u][i]=(f[u][i]-f[v][j]*f[u][i-j])%mod;
		++f[u][1];
		memset(t,0,sizeof t);
		--f[v][1];
		for(int i=0;i<=siz[v];i++)
			for(int j=0;j<=siz[u];j++)
				t[i+j]=(t[i+j]+f[v][i]*f[u][j])%mod;
		memcpy(f[v],t,sizeof t);
		siz[v]+=siz[u];
		dfs2(v,u);
		siz[v]-=siz[u];
		for(int i=1;i<=siz[v];i++)
			for(int j=1;j<=min(i,siz[u]);j++)
				f[v][i]=(f[v][i]-f[u][j]*f[v][i-j])%mod;
		++f[v][1];
		memset(t,0,sizeof t);
		--f[u][1];
		for(int i=0;i<=siz[u];i++)
			for(int j=0;j<=siz[v];j++)
				t[i+j]=(t[i+j]+f[u][i]*f[v][j])%mod;
		memcpy(f[u],t,sizeof t);
		siz[u]+=siz[v];
	} 
}
signed main(){
	scanf("%lld",&n);
	for(int i=1,u,v;i<n;i++){
		scanf("%lld%lld",&u,&v);
		g[u].push_back(v);
		g[v].push_back(u);
	}
	dfs(1,0),dfs2(1,0);
	for(int i=1;i<=n;i++)  printf("%lld ",(ans[i]+mod)%mod);
	return 0;
}
```
