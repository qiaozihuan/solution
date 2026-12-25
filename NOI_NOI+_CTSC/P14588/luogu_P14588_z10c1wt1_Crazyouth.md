好难写。

## 手稿

![image](https://cdn.luogu.com.cn/upload/image_hosting/om1hk4ql.png)

## 电子版

考虑树上差分，令 $d_u=a_u-a_{fa_u}$（特别地，$d_1=a_1$，并且由于这个东西不好用线段树维护，我们后面单独将它列出来）。那么对于一个 $u$ 点的 $a$ 值可以用到根路径求和得到，即 $a_u=\displaystyle\sum_{x\in \operatorname{path}(u,1)}d_x$（$\operatorname{path}$ 表示两点间的路径），用 $d$ 的定义展开后面就可以证明。

考虑表示一下询问的东西。令 $u$ 为询问节点，则相当于在问：

$$
\begin{aligned}
&\sum_{v\in\operatorname{subtree}_u}a_v\\
&=\sum_{v\in\operatorname{subtree}_u}\left(\left(\sum_{x\in \operatorname{path}(u,1),x\ne 1}d_x\right)+a_1\right)\\
&=sz_u\times a_1+\left(\sum_{v\in\operatorname{subtree}_u}d_v\times sz_v\right)+\left(\sum_{v\in\operatorname{path}(fa_u,1),v\ne 1}d_v\right)\times sz_u
\end{aligned}
$$

其中 $\operatorname{subtree}_u$ 表示 $u$ 的子树，$sz_u$ 表示 $|\operatorname{subtree}_u|$。上式的后两项等号可以拆贡献推得，具体地，考虑每一个点的 $d$ 值只能在它的子树和 $u$ 的子树的交中有贡献，分 $v$ 在子树内外讨论一下可得。现在问题明确了，我们需要维护两棵线段树，一棵存 $d_v\times sz_v$，一棵存 $d_v$，然后上树剖解决链上求和。

现在来考虑修改。依旧分讨：

- 情况 $1$：$y\notin \operatorname{subtree}_x$，对以下两种点进行讨论：
1. 设 $t\in\operatorname{subtree}_x,t\ne x$，此时 $t$ 和 $fa_t$ 都加上到 $y$ 距离后 $t$ 的 $a$ 值比 $fa_t$ 的 $a$ 值多了 $w_t$，故 $d_t\leftarrow d_t+w_t$。
2. 设 $t=x$，此时 $fa_t$ 的 $a$ 值没变，$t$ 的变了，于是 $d_t\leftarrow d_t+\operatorname{dist}(t,y)$。
- 情况 $2$：$y\in \operatorname{subtree}_x$，对三种点讨论：
1. 设 $t\in \operatorname{path}(y,x),t\ne x$，则 $t$ 比 $fa_t$ 少增加了 $w_t$，故 $d_t\leftarrow d_t-w_t$。
2. 设 $t\in \operatorname{subtree}_x,t\notin\operatorname{path}(y,x)$，则同情况 $1$ 的 $1$ 分支，有 $d_t\leftarrow d_t+w_t$。
3. 设 $t=x$，则同情况 $1$ 的 $2$ 分支，有 $d_t\leftarrow d_t+\operatorname{dist}(t,y)$。

:::info[如何用线段树维护区间的每一个 $t$ 都加上 $w_t$？]

考虑像普通线段树一样进行 update，但是遇到被完全覆盖的区间时加上 $sum_t-sum_{s-1}$，其中 $[s,t]$ 为线段树区间，$sum$ 为 $w$ 值以 dfn 序为下标的前缀和（用来维护 $\sum d$）或 $w\times sz$ 值以 dfn 序为下标的前缀和（用来维护 $\sum d\times sz$）。线段树初始为空。

:::

关于 $a_1$ 的维护，我们只需要对那些 $x=1$ 的修改直接加上它和 $y$ 之间的距离即可。

使用树剖套线段树，总复杂度 $O(n\log^2n)$，给了 4s 能过。

## AC Code
```cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long
const int N=5e5+10;
int fa[N],w[N],dep[N],rdep[N],sz[N],son[N],top[N],dfn[N],mxdfn[N],dfncnt=0,n,q,rk[N];
vector<int> G[N];
// d = a_u - a_fa
int tr[N<<2][2],sum[N][2];// tr0 = \sum d, tr1 = \sum d*s
int lz[N<<2][2];
void dfs1(int u)
{
	dep[u]=dep[fa[u]]+1;
	rdep[u]=rdep[fa[u]]+w[u];
	sz[u]=1;
	for(auto v:G[u])
	{
		dfs1(v);
		sz[u]+=sz[v];
		if(sz[son[u]]<sz[v]) son[u]=v;
	}
}
void dfs2(int u,int t)
{
	top[u]=t;
	dfn[u]=mxdfn[u]=++dfncnt;
	rk[dfncnt]=u;
	if(son[u]) dfs2(son[u],t),mxdfn[u]=max(mxdfn[u],mxdfn[son[u]]);
	for(auto v:G[u]) if(v!=son[u])
	{
		dfs2(v,v);
		mxdfn[u]=max(mxdfn[u],mxdfn[v]);
	}
}
void upd(int l,int r,int f,int type,int s=1,int t=n,int p=1)
{
	if(!l) l++;
	if(l>r) return;
	if(l<=s&&t<=r)
	{
		tr[p][type]+=f*(sum[t][type]-sum[s-1][type]);
		lz[p][type]+=f;
		return;
	}
	int m=s+t>>1;
	if(lz[p][type])
	{
		lz[p<<1][type]+=lz[p][type];
		lz[p<<1|1][type]+=lz[p][type];
		tr[p<<1][type]+=lz[p][type]*(sum[m][type]-sum[s-1][type]);
		tr[p<<1|1][type]+=lz[p][type]*(sum[t][type]-sum[m][type]);
		lz[p][type]=0;
	}
	if(l<=m) upd(l,r,f,type,s,m,p<<1);
	if(r>m) upd(l,r,f,type,m+1,t,p<<1|1);
	tr[p][type]=tr[p<<1][type]+tr[p<<1|1][type];
}
void upd2(int k,int x,int s=1,int t=n,int p=1)
{
	if(s==t)
	{
		tr[p][0]+=x;
		tr[p][1]+=x*sz[rk[k]];
		return;
	}
	int m=s+t>>1;
	for(int type=0;type<2;type++)
	if(lz[p][type])
	{
		lz[p<<1][type]+=lz[p][type];
		lz[p<<1|1][type]+=lz[p][type];
		tr[p<<1][type]+=lz[p][type]*(sum[m][type]-sum[s-1][type]);
		tr[p<<1|1][type]+=lz[p][type]*(sum[t][type]-sum[m][type]);
		lz[p][type]=0;
	}
	if(k<=m) upd2(k,x,s,m,p<<1);
	else upd2(k,x,m+1,t,p<<1|1);
	tr[p][0]=tr[p<<1][0]+tr[p<<1|1][0];
	tr[p][1]=tr[p<<1][1]+tr[p<<1|1][1]; 
}
int qry(int l,int r,int type,int s=1,int t=n,int p=1)
{
	if(!l) l++; 
	if(l>r) return 0;
	if(l<=s&&t<=r) return tr[p][type];
	int m=s+t>>1;
	if(lz[p][type])
	{
		lz[p<<1][type]+=lz[p][type];
		lz[p<<1|1][type]+=lz[p][type];
		tr[p<<1][type]+=lz[p][type]*(sum[m][type]-sum[s-1][type]);
		tr[p<<1|1][type]+=lz[p][type]*(sum[t][type]-sum[m][type]);
		lz[p][type]=0;
	}
	int ans=0;
	if(l<=m) ans=qry(l,r,type,s,m,p<<1);
	if(r>m) ans+=qry(l,r,type,m+1,t,p<<1|1);
	return ans;
}
inline int lca(int u,int v)
{
	while(top[u]!=top[v])
	{
		if(dep[top[u]]<dep[top[v]]) swap(u,v);
		u=fa[top[u]];
	}
	return (dfn[u]<dfn[v]?u:v);
}
inline int dist(int u,int v)
{
	return rdep[u]+rdep[v]-2*rdep[lca(u,v)];
}
inline int qpath(int x,int type=0)
{
	int ret=0;
	while(top[x]!=1)
	{
		ret+=qry(dfn[top[x]],dfn[x],type);
		x=fa[top[x]];
	}
	ret+=qry(1,dfn[x],type);
	return ret;
}
inline void updpath(int x,int y,int f,int type)
{
	while(top[x]!=top[y])
	{
		upd(dfn[top[x]],dfn[x],f,type);
		x=fa[top[x]];
	}
	upd(dfn[y],dfn[x],f,type);
}
signed main()
{
	ios::sync_with_stdio(0);
	cin.tie(0);
	int a1=0;
	cin>>n>>q;
	for(int i=2;i<=n;i++) cin>>fa[i]>>w[i],G[fa[i]].push_back(i);
	dfs1(1);
	dfs2(1,1);
	for(int i=1;i<=n;i++) sum[i][0]=sum[i-1][0]+w[rk[i]],sum[i][1]=sum[i-1][1]+w[rk[i]]*sz[rk[i]];
	while(q--)
	{
		int opt,x,y;
		cin>>opt>>x;
		if(opt==1)
		{
			cin>>y;
			if(lca(x,y)==x)
			{
				upd(dfn[x]+1,mxdfn[x],1,0);
				upd(dfn[x]+1,mxdfn[x],1,1);
				updpath(y,x,-2,0);
				updpath(y,x,-2,1);
				upd(dfn[x],dfn[x],2,0);
				upd(dfn[x],dfn[x],2,1);
				if(x==1) a1+=rdep[y];
				else upd2(dfn[x],rdep[y]-rdep[x]);
			}
			else
			{
				upd(dfn[x]+1,mxdfn[x],1,0);
				upd(dfn[x]+1,mxdfn[x],1,1);
				upd2(dfn[x],dist(x,y));
			}
		}
		else
		{
			cout<<qry(dfn[x]+1,mxdfn[x],1)+qpath(x)*sz[x]+a1*sz[x]<<'\n';
		}
	}
}
