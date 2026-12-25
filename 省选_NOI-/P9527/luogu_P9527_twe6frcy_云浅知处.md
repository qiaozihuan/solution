对于修改，如果修改了和 $u$ 距离不超过 $D$ 的一个点 $v$，我们发现在 $\text{LCA}(u,v)$ 处计算贡献似乎不可避免地要带上 log。设 $\text{dist}(u,v)=x\le D$，我们考虑在 $\text{LCA}$ 的 $\lfloor\frac{D-x}{2}\rfloor$ 级祖先 $p$ 的位置计算贡献。

那么要求 $\text{dist}(u,p)+\text{dist}(p,v)=D$ 或者 $D-1$。可以发现，这样的确能不重不漏地统计完所有贡献。具体来说，对每个点 $u$ 我们记录 $f_{u,i}$ 表示 $u$ 子树内和他距离为 $i$ 的所有点进行的修改。修改时我们枚举 $u$ 的祖先 $p$，将 $f_{p,D-\text{dist}(u,p)}$ 和 $f_{p,D-1-\text{dist}(u,p)}$ 计入这次贡献。查询时枚举 $v$ 的祖先 $p$，把 $f_{p,\text{dist}(u,p)}$ 累计进答案。

有一个细节是 $\text{LCA}$ 可能不存在 $\lfloor\frac{D-x}{2}\rfloor$ 级祖先，我们在根节点往上再加 $D$ 个点即可。

总复杂度 $O((N+Q)D)$。常数非常小，目测应该比点分树的 $O((N+Q)\log^2N)$ 做法要快很多。

```cpp
#include<bits/stdc++.h>

#define ll long long
#define mk make_pair
#define fi first
#define se second

using namespace std;

inline int read(){
	int x=0,f=1;char c=getchar();
	for(;(c<'0'||c>'9');c=getchar()){if(c=='-')f=-1;}
	for(;(c>='0'&&c<='9');c=getchar())x=x*10+(c&15);
	return x*f;
}

template<typename T>void cmax(T &x,T v){x=max(x,v);}
template<typename T>void cmin(T &x,T v){x=min(x,v);}

const int N=3e5+5;
const int D=45;

int n,mod,f[N][D],fa[N],a[N];
void mul(int &x,int v){x=1ll*x*v%mod;}
vector<int>G[N];
void dfs(int u){
	for(int v:G[u])if(v!=fa[u])fa[v]=u,dfs(v);
}

signed main(void){

	n=read(),mod=read();
	for(int i=2;i<=n;i++){
		int u=read(),v=read();
		G[u].emplace_back(v),G[v].emplace_back(u);
	}
	int lim=40,root=n+lim;
	for(int i=n+1;i<n+lim;i++)G[i+1].emplace_back(i);G[n+1].emplace_back(1);
	for(int i=1;i<=n;i++)a[i]=read();
	dfs(root);
	
	for(int i=1;i<=n+lim;i++)for(int j=0;j<D;j++)f[i][j]=1;
	
	int q=read();
	for(int _=1;_<=q;_++){
		int op=read();
		if(op==1){
			int x=read(),d=read(),w=read();
			for(int i=0;i<=d;i++){
				mul(f[x][d-i],w);
				if(i<d)mul(f[x][d-i-1],w);
				x=fa[x];
			}
		}
		if(op==2){
			int x=read(),res=a[x];
			for(int i=0;i<=lim;i++)mul(res,f[x][i]),x=fa[x];
			cout<<res<<'\n';
		}
	}

	return 0;
}
```
