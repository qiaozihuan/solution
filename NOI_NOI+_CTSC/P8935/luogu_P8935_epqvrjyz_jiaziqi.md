称 $1\sim X$ 的路径为"茎"，先记 $f_{u,i}$ 是 $u$ 子树内忽略茎上点及其子树的方案数。树上背包转移 $f_{u,i}f_{v,j}\binom{i+j}j\to f_{u,i+j}$，若自己不在茎上再考虑删不删自己，$f_{u,i}=f_{u,i}+f_{u,i-1}$。

然后从上往下考虑茎上点。$g_{u,i}$ 是操作序列中，只考虑路径 $1\sim u$ 以及其非茎上子树，$u$ 前面有 $i$ 个操作的答案，这里操作有相对顺序，但没在操作序列中定位。初始 $g_{1,0}=1$。先考虑 $u$ 插哪，若 $u$ 不是 $X$ 考虑不操作它的方案数，是 $g_{fa_u,i}$，再考虑操作它方案数，插在 $fa_u$ 前任意位置都行，是 $\sum_{k\ge j}{g_{fa_u,k}}$。然后再考虑合并 $u$ 子树的答案，$g_{u,i}f_{u,j}\binom{i+j}j\to g_{u,i+j}$。答案就是 $g_{X,K-1}$。

复杂度 $O(n^2)$。

```
#include<bits/stdc++.h>
#define ShuaiBi main
using namespace std;
typedef long long ll;
const int N=503,mod=1e9+7;
void Add(int &x,int y){((x+=y)>=mod)&&(x-=mod);}
int n,X,K,f[N][N],g[N][N],suf[N][N],siz[N],C[N<<1][N<<1],fa[N],h[N];
vector<int> ji,G[N];
bool in[N];
void init(){
	for(int i=0;i<=2*n;i++){
		C[i][0]=1;
		for(int j=1;j<=i;j++) C[i][j]=(C[i-1][j]+C[i-1][j-1])%mod;
	}
}
void findfa(int x){for(int v:G[x]) if(v^fa[x]) fa[v]=x,findfa(v);}
void dfs(int u){
	f[u][0]=1;
	for(int v:G[u]) if(v^fa[u]){
		dfs(v);
		if(in[v]) continue;
		for(int i=0;i<=siz[u];i++) for(int j=0;j<=siz[v];j++)
			Add(h[i+j],1ll*f[u][i]*f[v][j]%mod*C[i+j][i]%mod);
		siz[u]+=siz[v];
		for(int i=0;i<=siz[u];i++) f[u][i]=h[i],h[i]=0;
	}
	if(!in[u]){
		siz[u]++;
		for(int i=siz[u];i;i--) Add(f[u][i],f[u][i-1]); 
	}
}
int ShuaiBi(){
	scanf("%d%d%d",&n,&K,&X),init();
	for(int i=1,u,v;i<n;i++){
		scanf("%d%d",&u,&v);
		G[u].push_back(v),G[v].push_back(u);
	}
	findfa(1);
	while(X) in[X]=1,ji.push_back(X),X=fa[X];
	int sum=0,len=ji.size();
	dfs(1);
	for(int i=len-1;~i;i--){
		if(i==len-1) g[i][0]=1;
		else{
			for(int j=sum;~j;j--) suf[i][j]=(g[i+1][j]+suf[i][j+1])%mod;
			for(int j=sum;~j;j--) g[i][j]=((i?g[i+1][j]:0)+suf[i][j])%mod;
		}
		for(int x=0;x<=sum;x++) for(int y=0;y<=siz[ji[i]];y++)
			Add(h[x+y],1ll*g[i][x]*f[ji[i]][y]%mod*C[x+y][y]%mod);
		sum+=siz[ji[i]];
		for(int j=0;j<=sum;j++) g[i][j]=h[j],h[j]=0;
	}
	printf("%d\n",g[0][K-1]);
	return 0;
}
```
