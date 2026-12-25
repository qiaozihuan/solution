https://www.luogu.com.cn/problem/P17320

令 $x,y,z$ 表示依次选择的节点。

考虑 $z$ 的策略一定是选择 $y$ 的邻居中，子树最大的。注意要减去 $x$ 重复贡献。  
那么 $y$ 自然想让 $z$ 变小，这个东西就很像重心，每次我们往当前决策 $z$ 走一步看会不会变小，会变小就走过去。  
现在就是变成，每次去掉 $x$ 的子树/子树补，求重心的最大子树大小。  
这不就是 P5666 [CSP-S 2019] 树的重心 吗！！

复习一下：
* $siz_u\ge \frac{n}{2}$ 的节点构成一条祖先链，重心是最深的那个。
* 按照 dfn 排序，则 $a_{\left\lceil\frac{n}{2}\right\rceil}$ 一定是重心的子孙。

现在相当于取 dfn 的一个区间/前后缀并，中位数也是好找的，就是区间中点。
然后一直倍增直到重心大小对了就好了。


::::success[code]
```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long LL;
const LL N=1e5+10;
LL n,dfn[N],Dt,L[N],R[N],mx[N],siz[N],mx2[N],cur[N],f[N];
vector<int> e[N];
int F[N][17];
void dfs(LL u,LL fa)
{
	F[u][0]=fa; L[u]=++Dt,dfn[Dt]=u;
	for(int i=1;i<17;i++) F[u][i]=F[F[u][i-1]][i-1];
	siz[u]=1;
	for(auto v:e[u]) if(v!=fa) dfs(v,u),mx[u]=max(mx[u],siz[v]),siz[u]+=siz[v];
	R[u]=Dt;
}
int ask[N];
void dfs2(LL u,LL fa)
{
	LL zxz=n-siz[u];
	for(auto v:e[u]) if(v!=fa) mx2[v]=max(mx2[v],zxz),zxz=max(zxz,siz[v]);
	reverse(e[u].begin(),e[u].end());
	zxz=0;
	for(auto v:e[u]) if(v!=fa) mx2[v]=max(mx2[v],zxz),zxz=max(zxz,siz[v]);
	for(auto v:e[u]) if(v!=fa) cur[u]=mx2[v],dfs2(v,u);
	if(ask[u])
	{
		int y=ask[u];
		f[u]=min(f[u],max(mx[y],cur[y]+siz[u]));
	}
}
#define SIZ(u) (siz[u]-(L[u]<=L[x]&&L[x]<=R[u])*siz[x])
int main()
{
	scanf("%lld",&n);
	for(int i=1,u,v;i<n;i++)
	{
		scanf("%d%d",&u,&v);
		e[u].push_back(v),e[v].push_back(u);
	}
	dfs(1,1);
	LL ans=0;
	for(int x=1;x<=n;x++)
	{
		LL &res=f[x]; res=N;
		for(auto v:e[x])
		{
			if(v==F[x][0])
			{
				int len=L[x]-1+n-R[x],y;
				len=(1+len)/2;
				if(len<L[x]) y=dfn[len];
				else y=dfn[R[x]+len-(L[x]-1)];
				for(int i=16;i>=0;i--) if(2*SIZ(F[y][i])<(n-siz[x])) y=F[y][i];
				if(2*SIZ(y)<(n-siz[x])) y=F[y][0];
				if(L[y]<=L[x]&&L[x]<=R[y]) ask[x]=y;
				else res=min(res,max(mx[y]+siz[x],n-siz[y]));
			}
			else
			{
				int y=dfn[(L[v]+R[v])/2];
				for(int i=16;i>=0;i--) if(siz[F[y][i]]*2<siz[v]) y=F[y][i];
				if(siz[y]*2<siz[v]) y=F[y][0];
				res=min(res,max(mx[y],siz[v]-siz[y])+n-siz[v]);
			}
		}
	}
	dfs2(1,0);
	for(int i=1;i<=n;i++) ans=max(ans,f[i]);
	printf("%lld",ans);
	return 0;
}
```
::::
