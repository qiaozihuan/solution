一个不同且简单的做法。

### 思路
看到多个集合并和求 $\operatorname{mex}$，考虑 `bitset` 可以压常数。在树上询问多条链，考虑树剖和线段树。

直接树剖再建线段树用 `bitset` 维护集合的时间复杂度是 $O(\frac{qV}{w}\log^2n)$（其中 $V$ 是值域），理论无法通过，进行优化。

这里 $q$，$V$，树剖的 $\log n$ 都无法优化，能优化的只有线段树的 $\log n$。

分析什么时候线段树会求一个区间导致消耗 $\log n$，可以发现，只有两种可能：
1. 从 $u$ 跳到 $top_u$ 时计算 $[top_u,u]$。
2. 从 $x$ 跳到 $lca_{u,v}$ 时计算 $[lca_{u,v},x]$。

其中第二种是无法预测和避免的，而第一种比较好预处理，可以直接给每个点都预处理出该 `bitset`。

此时求每个序列就只给第二种情况求一次线段树就行了。

此时理论时间复杂度是 $O(\frac{qV}{w}\log n)$，可以通过......吗？

然后就 MLE 了。

发现对线段树每个节点都开一个 `bitset` 是不可行的。

考虑如何在少开几个 `bitset` 的情况下保持时间复杂度不变。

合并一次 `bitset` 的时间复杂度是 $O(\frac{V}{w})$，如果区间长度小于 $\frac{V}{w}$，我们可以直接枚举，时间复杂度不变。

所以如果线段树上一段区间长度小于等于 $\frac{V}{w}$，就不存任何东西，用到时直接枚举；对于长度大于 $\frac{V}{w}$ 的区间再开 `bitset`。

然后我们就用一个很唐的做法把此题过了，同时代码好写？


### 代码

2.76s/374.30MB/2.45KB
:::info[code]
```cpp line-numbers
#include<bits/stdc++.h>
#define bs_v bitset<V>
using namespace std;
const int N=1e5+5,V=30002,K=(V+63)>>6;
const int T=(N<<2)/K+20;
int n,m,f,a[N],b[N];
int hd[N],to[N<<1],nx[N<<1],ec;
int fa[N],dep[N],sz[N],son[N];
int top[N],dfn[N],tim;
int tid[N<<2],tc;
bs_v pre[N],tr[T];
void add(int u,int v)
{
	to[++ec]=v;
	nx[ec]=hd[u];
	hd[u]=ec;
}
void dfs1(int u,int p)
{
	fa[u]=p;
	dep[u]=dep[p]+1;
	sz[u]=1;
	for(int e=hd[u]; e; e=nx[e])
	{
		int v=to[e];
		if(v==p)
		{
			continue;
		}
		dfs1(v,u);
		sz[u]+=sz[v];
		if(sz[v]>sz[son[u]])
		{
			son[u]=v;
		}
	}
}
void dfs2(int u,int t)
{
	top[u]=t;
	dfn[u]=++tim;
	b[tim]=a[u];
	if(son[u])
	{
		dfs2(son[u],t);
	}
	for(int e=hd[u]; e; e=nx[e])
	{
		int v=to[e];
		if(v!=fa[u]&&v!=son[u])
		{
			dfs2(v,v);
		}
	}
}
int build(int p,int l,int r)
{
	if(r-l+1<K)
	{
		return 0;
	}
	int id=tid[p]=++tc;
	if(l==r)
	{
		tr[id].set(b[l]);
		return id;
	}
	int mid=(l+r)>>1;
	int lc=build(p<<1,l,mid);
	int rc=build(p<<1|1,mid+1,r);
	if(lc)
	{
		tr[id]|=tr[lc];
	}
	else
	{
		for(int i=l; i<=mid; i++)
		{
			tr[id].set(b[i]);
		}
	}
	if(rc)
	{
		tr[id]|=tr[rc];
	}
	else
	{
		for(int i=mid+1; i<=r; i++)
		{
			tr[id].set(b[i]);
		}
	}
	return id;
}
void query(int p,int l,int r,int L,int R,bs_v &res)
{
	if(r-l+1<K)
	{
		for(int i=L; i<=R; i++)
		{
			res.set(b[i]);
		}
		return;
	}
	if(L==l&&R==r)
	{
		res|=tr[tid[p]];
		return;
	}
	int mid=(l+r)>>1;
	if(R<=mid)
	{
		query(p<<1,l,mid,L,R,res);
	}
	else if(L>mid)
	{
		query(p<<1|1,mid+1,r,L,R,res);
	}
	else
	{
		query(p<<1,l,mid,L,mid,res);
		query(p<<1|1,mid+1,r,mid+1,R,res);
	}
}
void query(int L,int R,bs_v &res)
{
	query(1,1,n,L,R,res);
}
void path(int x,int y,bs_v &res)
{
	while(top[x]!=top[y])
	{
		if(dep[top[x]]<dep[top[y]])
		{
			swap(x,y);
		}
		res|=pre[x];
		x=fa[top[x]];
	}
	if(dfn[x]>dfn[y])
	{
		swap(x,y);
	}
	query(dfn[x],dfn[y],res);
}
int main()
{
	ios::sync_with_stdio(false);
	cin.tie(0);
	cout.tie(0);
	cin>>n>>m>>f;
	for(int i=1; i<=n; i++)
	{
		cin>>a[i];
	}
	for(int i=1,u,v; i<n; i++)
	{
		cin>>u>>v;
		add(u,v);
		add(v,u);
	}
	dfs1(1,0);
	dfs2(1,1);
	for(int s=1; s<=n; s++)
	{
		if(top[s]!=s)
		{
			continue;
		}
		bs_v cur;
		for(int u=s; u; u=son[u])
		{
			cur.set(a[u]);
			pre[u]=cur;
		}
	}
	build(1,1,n);
	int last=0;
	while(m--)
	{
		int k;
		cin>>k;
		bs_v res;
		while(k--)
		{
			int x,y;
			cin>>x>>y;
			x^=last*f;
			y^=last*f;
			path(x,y,res);
		}
		int cnt=res.count();
		int mex=(~res)._Find_first();
		cout<<cnt<<" "<<mex<<'\n';
		last=cnt+mex;
	}
	return 0;
}
```
:::
### 优化

然而 $3$ 秒还是太慢了。现在只有预处理能优化，考虑怎么优化预处理。

可以发现在原本的树剖中，除了第一次操作一，其它操作一都是从一个**至少有一条轻边**的点跳到它的 $top$ 的。考虑只对这些点预处理。

由于每个有儿子的节点恰有一个重儿子。若一个节点还存在轻儿子，则其儿子数量至少为 $2$，从而最多只有 $\frac{n-1}{2}$ 个。

这样做比刚才少预处理一半的点，只是对每次查询都要再多查询两次从两个起始点到它的 $top$ 的线段树。总体来说比刚才快很多。

### 代码

1.40s/102.04MB/2.98KB
:::info[code]
```cpp line-numbers
#include<bits/stdc++.h>
#define bs_v bitset<V>
using namespace std;
const int N=1e5+5,V=30002,K=(V+63)>>6;
const int P=N/2+5;
const int T=(N<<2)/K+100;
int n,m,f,a[N],b[N];
int hd[N],to[N<<1],nx[N<<1],ec;
int fa[N],dep[N],sz[N],son[N];
int top[N],dfn[N],tim;
int pid[N],pc;
int tid[N<<2],tc;
bs_v pre[P],tr[T];
namespace IO
{
const int S=1<<20;
char buf[S];
int p=S,len=S;
inline char gc()
{
	if(p==len)
	{
		len=fread(buf,1,S,stdin);
		p=0;
		if(!len)
		{
			return 0;
		}
	}
	return buf[p++];
}
inline int read()
{
	int x=0;
	char c=gc();
	while(c<'0'||c>'9')
	{
		c=gc();
	}
	while(c>='0'&&c<='9')
	{
		x=x*10+c-'0';
		c=gc();
	}
	return x;
}
}
inline void add(int u,int v)
{
	to[++ec]=v;
	nx[ec]=hd[u];
	hd[u]=ec;
}
void dfs1(int u,int p)
{
	fa[u]=p;
	dep[u]=dep[p]+1;
	sz[u]=1;
	int cnt=0;
	for(int e=hd[u]; e; e=nx[e])
	{
		int v=to[e];
		if(v==p)
		{
			continue;
		}
		dfs1(v,u);
		sz[u]+=sz[v];
		cnt++;
		if(sz[v]>sz[son[u]])
		{
			son[u]=v;
		}
	}
	if(cnt>1)
	{
		pid[u]=++pc;
	}
}
void dfs2(int u,int t)
{
	top[u]=t;
	dfn[u]=++tim;
	b[tim]=a[u];
	if(son[u])
	{
		dfs2(son[u],t);
	}
	for(int e=hd[u]; e; e=nx[e])
	{
		int v=to[e];
		if(v!=fa[u]&&v!=son[u])
		{
			dfs2(v,v);
		}
	}
}
void build(int p,int l,int r)
{
	if(r-l+1<K)
	{
		return;
	}
	int mid=(l+r)>>1;
	int ls=p<<1,rs=ls|1;
	build(ls,l,mid);
	build(rs,mid+1,r);
	int id=++tc;
	tid[p]=id;
	bs_v &cur=tr[id];
	if(tid[ls])
	{
		cur|=tr[tid[ls]];
	}
	else
	{
		for(int i=l; i<=mid; i++)
		{
			cur.set(b[i]);
		}
	}
	if(tid[rs])
	{
		cur|=tr[tid[rs]];
	}
	else
	{
		for(int i=mid+1; i<=r; i++)
		{
			cur.set(b[i]);
		}
	}
}
void ask(int L,int R,bs_v &res,int p,int l,int r)
{
	if(L<=l&&r<=R)
	{
		int id=tid[p];
		if(id)
		{
			res|=tr[id];
		}
		else
		{
			for(int i=l; i<=r; i++)
			{
				res.set(b[i]);
			}
		}
		return;
	}
	int mid=(l+r)>>1;
	if(L<=mid)
	{
		ask(L,R,res,p<<1,l,mid);
	}
	if(R>mid)
	{
		ask(L,R,res,p<<1|1,mid+1,r);
	}
}
inline void query(int L,int R,bs_v &res)
{
	ask(L,R,res,1,1,n);
}
inline void path(int x,int y,bs_v &res)
{
	while(top[x]!=top[y])
	{
		int tx=top[x];
		int ty=top[y];
		if(dep[tx]<dep[ty])
		{
			swap(x,y);
			swap(tx,ty);
		}
		int id=pid[x];
		if(id)
		{
			res|=pre[id];
		}
		else
		{
			query(dfn[tx],dfn[x],res);
		}
		x=fa[tx];
	}
	if(dfn[x]>dfn[y])
	{
		swap(x,y);
	}
	query(dfn[x],dfn[y],res);
}
int main()
{
	n=IO::read();
	m=IO::read();
	f=IO::read();
	for(int i=1; i<=n; i++)
	{
		a[i]=IO::read();
	}
	for(int i=1; i<n; i++)
	{
		int u=IO::read();
		int v=IO::read();
		add(u,v);
		add(v,u);
	}
	dfs1(1,0);
	dfs2(1,1);
	for(int s=1; s<=n; s++)
	{
		if(top[s]!=s)
		{
			continue;
		}
		bs_v cur;
		for(int u=s; u; u=son[u])
		{
			cur.set(a[u]);
			int id=pid[u];
			if(id)
			{
				pre[id]=cur;
			}
		}
	}
	build(1,1,n);
	int last=0;
	while(m--)
	{
		int k=IO::read();
		bs_v res;
		while(k--)
		{
			int x=IO::read();
			int y=IO::read();
			if(f)
			{
				x^=last;
				y^=last;
			}
			path(x,y,res);
		}
		int cnt=res.count();
		int mex=(int)(~res)._Find_first();
		printf("%d %d\n",cnt,mex);
		last=cnt+mex;
	}
	return 0;
}
```
:::
