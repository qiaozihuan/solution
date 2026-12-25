我们发现这个环一定经过了这 $K$ 条新加的边，然后对于每一颗树，这个环恰好会经过一条路径。那么我们先考虑无序的情况，然后再乘上围成一个环的情况数，即 $\frac{(K-1)!}{2}$ 。

那么我们考虑先求出所有方案的环长之和，然后减去 $<Y$ 的环长之和就是答案了。

设 $sz_i$ 表示第 $i$ 个连通块的大小，$v_i$ 表示第 $i$ 个连通块所有点组成的集合。显然所有方案有 $\displaystyle{\prod_{i=1}^{K}2\dbinom{sz_i}{2}}$ 种，其中 $sz_i$ 表示第 $i$ 个连通块的大小。对于新加的边可以直接算贡献，而原来的边的贡献就是 $\displaystyle{\sum_{i=1}^{K}((\sum_{j\ne k,j,k\in v_i}\operatorname{dist}(i,j))\prod_{j=1}^{K}[j\ne i]2\dbinom{sz_i}{2})}$，这可以直接 $\mathcal O(n^2)$ 计算。

然后先将 $Y$ 减去 $KX$，考虑对于每个连通块 $x$，先预处理出对于 $0\le k \le p$，$\operatorname{dist}(i,j)=k$ 的点对 $(i,j)$ 的数量 $cnt_{x,k}$，然后记 $f_{i,j}$ 表示考虑完前 $i$ 个连通块，总长度是 $j$ 的方案数，转移很简单：

$$f_{i,j}=\sum_{k=0}^{j}cnt_{i,k}\times f_{i-1,j-k}$$

但是这样复杂度不对。考虑只枚举 $cnt_{i,k}\neq 0$ 的 $k$，我们发现这样做就能做到 $\mathcal O(Y(N+Y)\sqrt N)$。

  为什么呢？可以类似根号分治地证明。考虑对于 $sz_i<\sqrt n$，转移次数是 $\displaystyle{\sum sz_i^2\le (\sum sz_i)sz_i\le n\sqrt n}$ 的；而对于 $sz_i\ge \sqrt n$，注意到路径长度至多为 $Y$，所以转移次数是 $Y\sqrt n$ 的。合起来就是 $(N+Y)\sqrt n$，而每次转移都会执行 $\mathcal O(Y)$ 次，所以总复杂度就是 $\mathcal O(Y(N+Y)\sqrt N)$的。

```cpp
#include<bits/stdc++.h>
#define mod 1000000007
#define int long long
using namespace std;
int n,m,k,x,y,u,v,w,cnt,sz[1505],fr[1505],dis[1505][1505],a[1505][2505],f[1505][2505],cntt=1,ans,inv2,fac[1505];
vector<pair<int,int>>ve[1505];
int ksm(int a,int b){
	int res=1;
	while(b){
		if(b&1)res=res*a%mod;
		a=a*a%mod,b>>=1;
	}
	return res;
}
void dfs(int u,int fa){
	fr[u]=cnt,sz[cnt]++;
	for(auto v:ve[u]){
		if(v.first==fa)continue;
		dfs(v.first,u);
	}
}
void dfs1(int u,int fa,int s){
	for(auto v:ve[u]){
		if(v.first==fa)continue;
		dis[s][v.first]=dis[s][u]+v.second;
		dfs1(v.first,u,s);
	}
}
signed main(){
	ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
	cin>>n>>m>>x>>y,k=n-m,inv2=ksm(2,mod-2),fac[0]=1;
	for(int i=1;i<=n;i++)fac[i]=fac[i-1]*i%mod;
	for(int i=1;i<=m;i++)cin>>u>>v>>w,ve[u].emplace_back(v,w),ve[v].emplace_back(u,w);
	for(int i=1;i<=n;i++)if(!fr[i]){
		cnt++;
		dfs(i,0);
		for(int j=1;j<=n;j++)if(fr[j]==cnt)dfs1(j,0,j);
	}
	for(int i=1;i<=cnt;i++)cntt*=sz[i]*(sz[i]-1)%mod,cntt%=mod;
	for(int i=1;i<=n;i++)for(int j=1;j<=n;j++)ans+=dis[i][j]*cntt%mod*ksm(sz[fr[i]]*(sz[fr[i]]-1)%mod,mod-2)%mod,ans%=mod;
	ans+=k*x%mod*cntt%mod,ans%=mod;
	if(y<=k*x)cout<<ans*fac[cnt-1]%mod*inv2%mod,exit(0);
	y-=k*x;
	for(int i=1;i<=n;i++)for(int j=1;j<=n;j++)if(i!=j&&fr[i]==fr[j]&&dis[i][j]<y)a[fr[i]][dis[i][j]]++;
	f[0][0]=1;
	for(int i=1;i<=cnt;i++)for(int j=0;j<=y;j++)if(a[i][j])for(int k=j;k<=y;k++)f[i][k]+=f[i-1][k-j]*a[i][j]%mod,f[i][k]%=mod;
	for(int i=0;i<y;i++)ans-=f[cnt][i]*(i+k*x)%mod,ans+=mod,ans%=mod;
	cout<<ans*fac[cnt-1]%mod*inv2%mod;
	return 0;
}
```
