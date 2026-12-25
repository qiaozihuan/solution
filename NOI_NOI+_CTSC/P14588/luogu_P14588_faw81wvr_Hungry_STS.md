模拟赛考到的。

## 题意
给你一棵树，以及一堆操作，操作形如下面的形式。  
1. $u$ 子树内每个点权值加上到 $v$ 的距离。
2. 查询子树权值和。

## 思路
直接维护权值显然不好做，发现每次修改时权值对于父节点的变化好像很有规律，考虑树上差分。

我们约定 $a_u$ 为 $u$ 的权值，$d_u$ 为 $u$ 相较父亲权值的差，$dis(u,v)$ 表示 $u$ 与 $v$ 的距离，$w_u$ 为 $u$ 父边的边权，$siz_u$ 为 $u$ 的子树大小。

修改的时候 $v$ 的位置显然是重要的，我们分 $v$ 在 $u$ 子树内或子树外来讨论。

1. $v$ 不在 $u$ 子树内，此时 $a_u$ 相较父亲多了 $dis(u,v)$，$u$ 子树内所有点都比父亲多 $w_u$。

2. $v$ 在 $u$ 子树内，$a_u$ 仍比父亲多 $dis(u,v)$，在 $u$ 的子树内且不在 $u \to v$ 路径上的点，权值比父亲多 $w_u$，唯一区别就是 $u \to v$ 路径上的点，因为父亲是从当前点过去的，所以权值比父亲少 $w_u$。

在查询时，我们考虑拆贡献，由于维护的是差分，所以每个点 $v \in \operatorname{subtree}_u$ 的权值其实是从根到当前点的 $d$ 之和，此时答案由以下两部分组成。

1. 从根到 $u$，这条链权值在每个 $u$ 子树内的点都能贡献，总贡献就是 $siz_u \times \sum_{v \in \operatorname{path}(1,u)}d_v$。

2. $u$ 子树内每个点 $v$，它的差分对其子树内每个点的权值都有贡献，总贡献就是 $\sum_{v \in \operatorname{subtree}_u} d_v \times siz_v$。

此时我们可以直接请出我们的树剖大人，套上个树剖板子就可以轻松通过了。

## Code
::::success[AC Code]
```cpp
#include<bits/stdc++.h>
#define lson (u<<1)
#define rson ((u<<1)|1)
#define mid ((l+r)>>1)
#define int long long
using namespace std;
const int N=5e5+10;
int n,q,w[N],//input
dep[N],son[N],fa[N],top[N],siz[N],id[N],len[N],dfn[N],cnt,nw[N],//dfs
d1[4*N],d2[4*N],k[4*N],b[4*N],//sgt
sw[N],ss[N],sws[N];//sum
vector<int>e[N];
void dfs1(int u)
{
	siz[u]=1,dep[u]=dep[fa[u]]+1;
	for(auto v:e[u])
	{
		len[v]=len[u]+w[v];
		dfs1(v);
		if(siz[v]>siz[son[u]])son[u]=v;
		siz[u]+=siz[v];
	}
}
void dfs2(int u,int to)
{
	top[u]=to,id[u]=++cnt,dfn[cnt]=u;
	if(son[u])dfs2(son[u],to);
	for(auto v:e[u])if(v!=son[u])dfs2(v,v);
}
void add(int u,int l,int r,int ak,int ab)
{
	d1[u]+=ak*(sw[r]-sw[l-1])+ab*(r-l+1);
	d2[u]+=ak*(sws[r]-sws[l-1])+ab*(ss[r]-ss[l-1]);
	k[u]+=ak,b[u]+=ab;
}
void push_up(int u)
{
	d1[u]=d1[lson]+d1[rson];
	d2[u]=d2[lson]+d2[rson];
}
void push_down(int u,int l,int r)
{
	if(k[u]||b[u])
	{
		add(lson,l,mid,k[u],b[u]);
		add(rson,mid+1,r,k[u],b[u]);
		k[u]=b[u]=0;
	}
}
void update(int u,int l,int r,int L,int R,int ak,int ab)
{
	if(L<=l&&r<=R)
	{
		add(u,l,r,ak,ab);
		return;
	}
	push_down(u,l,r);
	if(L<=mid)update(lson,l,mid,L,R,ak,ab);
	if(R>mid)update(rson,mid+1,r,L,R,ak,ab);
	push_up(u);
}
pair<int,int> query(int u,int l,int r,int L,int R)
{
	if(L<=l&&r<=R)return {d1[u],d2[u]};
	push_down(u,l,r);
	pair<int,int> res={0,0},rl,rr;
	if(L<=mid)
	{
		rl=query(lson,l,mid,L,R);
		res.first+=rl.first;
		res.second+=rl.second;
	}
	if(R>mid)
	{
		rr=query(rson,mid+1,r,L,R);
		res.first+=rr.first;
		res.second+=rr.second;
	}
	return res;
}
void update_l(int x,int y,int k,int b)
{
	while(top[x]!=top[y])
	{
		if(dep[top[x]]<dep[top[y]])swap(x,y);
		update(1,1,n,id[top[x]],id[x],k,b);
		x=fa[top[x]];
	}
	if(dep[x]>dep[y])swap(x,y);
	update(1,1,n,id[x],id[y],k,b);
}
pair<int,int> query_l(int x,int y)
{
	pair<int,int>res={0,0};
	while(top[x]!=top[y])
	{
		if(dep[top[x]]<dep[top[y]])swap(x,y);
		pair<int,int>tr=query(1,1,n,id[top[x]],id[x]);
		res.first+=tr.first,res.second+=tr.second;
		x=fa[top[x]];
	}
	if(dep[x]>dep[y])swap(x,y);
	pair<int,int>tr=query(1,1,n,id[x],id[y]);
	res.first+=tr.first,res.second+=tr.second;
	return res;
}
void update_t(int u,int k,int b)
{
	update(1,1,n,id[u],id[u]+siz[u]-1,k,b);
}
pair<int,int> query_t(int u)
{
	return query(1,1,n,id[u],id[u]+siz[u]-1);
}
int lca(int u,int v)
{
	while(top[u]!=top[v])
	{
		if(dep[top[u]]<dep[top[v]])swap(u,v);
		u=fa[top[u]];
	}
	if(dep[u]>dep[v])swap(u,v);
	return u;
}
signed main()
{
	cin>>n>>q;
	for(int i=2;i<=n;i++)
	{
		cin>>fa[i]>>w[i];
		e[fa[i]].push_back(i);
	}
	dfs1(1);
	dfs2(1,1);
	for(int i=1;i<=n;i++)
	{
		sw[i]=sw[i-1]+w[dfn[i]];
		ss[i]=ss[i-1]+siz[dfn[i]];
		sws[i]=sws[i-1]+siz[dfn[i]]*w[dfn[i]];
	}
	for(int i=1;i<=q;i++)
	{
		int op,x,y;
		cin>>op>>x;
		if(op==1)
		{
			cin>>y;
			int l=lca(x,y),le=len[x]+len[y]-2*len[l];
			if(id[x]<=id[y]&&id[y]<=id[x]+siz[x]-1)
			{
				update_t(x,1,0);
				update(1,1,n,id[x],id[x],1,le);
				update_l(x,y,-2,0);
			}
			else
			{
				update_t(x,1,0);
				update(1,1,n,id[x],id[x],-1,le);
			}
		}
		else
		{
			cout<<query_l(1,x).first*siz[x]+(query_t(x).second-query(1,1,n,id[x],id[x]).second)<<'\n';
		}
	}
	return 0;
}
```
::::
