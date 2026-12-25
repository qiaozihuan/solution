把平方括号内拆成一堆 2 的幂次的和，再把平方拆开。对于 $(x\oplus y)^2$，相当于就是枚举两个在 $(x\oplus y)$ 为 1 的位置 $i,j$，并产生 $2^{i+j}$ 的贡献。

考虑在外层枚举 $i,j$，计算这个对的答案，我们设 $cnt_{u,0/1,0/1}$，表示 $u$ 子树到它距离 $\le k$ 的点中，第 $i$ 位为 0/1，第 $j$ 位为 0/1，的个数。

那么 $ans_u=\sum 2^{i+j}(cnt_{u,0,0}\cdot cnt_{u,1,1}+cnt_{u,0,1}\cdot cnt_{u,1,0})$。

那么就是要计算 $cnt_u$ 即可，套路地，对于距离信息，我们直接使用长链启发式合并，我们设 $f_{u,d}$ 表示 $u$ 子树中距离 $u$ 恰好为 $d$ 的点个数，对于长儿子直接继承，对于轻儿子暴力合并即可。由于我们需要查询 $d\le k$ 的和，所以把 $f$ 的定义改为后缀和即可。

时间复杂度 $O(n\log ^2V)$。

# Code

```cpp
#include<bits/stdc++.h>
#define ull unsigned long long
using namespace std;
//
const int maxn=1e5+10;
int n,k;
ull ans[maxn];
int a[maxn];
vector<int>G[maxn];
int fa[maxn],mxd[maxn],son[maxn];
void dfs(int u){
	mxd[u]=0;
	for(int v:G[u]){
		dfs(v);
		if(mxd[v]+1>mxd[u])mxd[u]=mxd[v]+1,son[u]=v;
	}
}
int dfn[maxn],dfnid[maxn];
int *f[2][2][maxn];
int tmpf[maxn*4],posf;
void dfs(int u,int topf){
	dfn[u]=++dfn[0];dfnid[dfn[u]]=u;
	if(u==topf){
		for(int ox=0;ox<2;ox++)for(int oy=0;oy<2;oy++){
			f[ox][oy][u]=tmpf+posf;
			posf+=mxd[u]+1;
		}
	}
	if(son[u]){
		for(int ox=0;ox<2;ox++)for(int oy=0;oy<2;oy++)f[ox][oy][son[u]]=f[ox][oy][u]+1;
		dfs(son[u],topf);
	}
	for(int v:G[u]){
		if(v==son[u])continue ;
		dfs(v,v);
	}
}
int main(){
	cin>>n>>k;
	for(int i=1;i<=n;i++)cin>>a[i];
	for(int i=2;i<=n;i++){
		cin>>fa[i];
		G[fa[i]].push_back(i);
	}
	dfs(1),dfs(1,1);
	for(int x=0;x<30;x++)for(int y=0;y<30;y++){
		memset(tmpf,0,sizeof(tmpf));
		for(int id=n;id>=1;id--){
			int u=dfnid[id];
			for(int v:G[u]){
				if(v==son[u])continue ;
				for(int ox=0;ox<2;ox++)for(int oy=0;oy<2;oy++){
					for(int i=0;i<=mxd[v];i++)f[ox][oy][u][i+1]+=f[ox][oy][v][i];
				}
			}
			f[(a[u]>>x)&1][(a[u]>>y)&1][u][0]++;
			if(mxd[u])for(int ox=0;ox<2;ox++)for(int oy=0;oy<2;oy++)f[ox][oy][u][0]+=f[ox][oy][u][1];
			if(mxd[u]<=k){
				ans[u]+=(1ull<<x)*(1ull<<y)*(1ull*f[0][0][u][0]*f[1][1][u][0]);
				ans[u]+=(1ull<<x)*(1ull<<y)*(1ull*f[0][1][u][0]*f[1][0][u][0]);
			}else{
				ans[u]+=(1ull<<x)*(1ull<<y)*(1ull*(f[0][0][u][0]-f[0][0][u][k+1])*(f[1][1][u][0]-f[1][1][u][k+1]));
				ans[u]+=(1ull<<x)*(1ull<<y)*(1ull*(f[0][1][u][0]-f[0][1][u][k+1])*(f[1][0][u][0]-f[1][0][u][k+1]));
			}
		}
	}
	for(int i=1;i<=n;i++)cout<<ans[i]<<'\n';
	cout<<'\n';
	
	return 0;
}
```
