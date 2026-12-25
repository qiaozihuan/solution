被容斥吓哭了，但是可以用普通 DP 秒掉。

$f_{i,j}$ 代表以 $i$ 为根的子树内 $i$ 的 rank 为 $j$ 的方案数，向上转移的时候若 `>` 就贡献到 $[j,sz_v]$，否则贡献到 $[0,rk)$。

```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll1;
const int N=3e3+5;
const ll1 mod=1e9+7;
ll1 f[N][N];
ll1 fac[N],ifac[N];
ll1 ksm(ll1 x,ll1 y){ll1 res=1;for(;y;y>>=1,x=x*x%mod)if(y&1)res=res*x%mod;return res;}
int n;
vector<pair<int,int> >e[N];
int fa[N],sz[N];
void add(ll1 &x,ll1 y){x=x+y<mod?x+y:x+y-mod;}
void init(){
	scanf("%d",&n);
	char op;
	for(int i=1;i<=n;i++)e[i].clear();
	for(int i=1,u,v;i<n;i++){
		scanf("%d %c %d",&u,&op,&v),++u,++v;
		if(op=='<')op=0;
		else op=1;
		e[u].emplace_back(make_pair(v,op));
		e[v].emplace_back(make_pair(u,op^1));
	}
}
ll1 g[N],h[N];
ll1 C(int x,int y){
	if(x<y||x<0||y<0)return 0;
	return fac[x]*ifac[y]%mod*ifac[x-y]%mod;
}
void dfs(int u,int Fa){
	memset(f[u],0,sizeof f[u]);
	f[u][0]=1,sz[u]=0;
	for(auto [v,op]:e[u]){
		if(v==Fa)continue;
		dfs(v,u);
		for(int i=0;i<=sz[u];i++)g[i]=f[u][i],f[u][i]=0;
		if(op==0){
			h[0]=0;
			for(int i=1;i<=sz[v];i++)h[i]=(h[i-1]+f[v][i])%mod;
			for(int su=0;su<=sz[u];su++)
			for(int sv=1;sv<=sz[v];sv++)
				add(f[u][su+sv],g[su]*h[sv]%mod*C(su+sv,su)%mod*C(sz[u]-su+sz[v]-sv,sz[u]-su)%mod);
			//v 在 u 前
			//贡献 [rk,sz] 个数到前，其余到后
		}else{
			h[sz[v]]=0;
			for(int i=sz[v]-1;i>=0;i--)h[i]=(h[i+1]+f[v][i+1])%mod;
			for(int su=0;su<=sz[u];su++)
			for(int sv=0;sv<sz[v];sv++)
				add(f[u][su+sv],g[su]*h[sv]%mod*C(su+sv,su)%mod*C(sz[u]-su+sz[v]-sv,sz[u]-su)%mod);
			//v 在 u 后，
			//贡献 [0 ,rk) 个数到前，其余到后
		}
		sz[u]+=sz[v];
	}
	++sz[u];
	for(int i=sz[u];i;i--)f[u][i]=f[u][i-1];
	f[u][0]=0;
}
void work(){
	dfs(1,0);
	ll1 Ans=0;
	for(int i=1;i<=n;i++)add(Ans,f[1][i]);
	printf("%lld\n",Ans);
}
int main(){
	n=3000;
	ifac[0]=fac[0]=1;
	for(int i=1;i<=n;i++)fac[i]=fac[i-1]*i%mod;
	ifac[n]=ksm(fac[n],mod-2);
	for(int i=n-1;i;i--)ifac[i]=ifac[i+1]*(i+1)%mod;
	int T=0;
	scanf("%d",&T);
	while(T--){
		init();
		work();
	}
	return 0;
}
```
