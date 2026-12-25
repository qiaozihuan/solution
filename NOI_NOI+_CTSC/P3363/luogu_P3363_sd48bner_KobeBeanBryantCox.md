# P3363 Cool loves jiaoyi 题解

[题目传送门](https://www.luogu.com.cn/problem/P3363)。

我把这个秒了？？？

## 题意

给 $n$ 条路径，权值为点的个数，钦定 $k$ 条路径，使得某个点在这 $k$ 条路径上，且权值极差最小。

## 思路

考虑离线。按权值从小到大加入这些路径。

考虑维护某段区间，使得只加这段区间的路径，能有至少一个点被覆盖 $k$ 次。

枚举右端点，维护与右端点最近的满足条件的左端点即可，发现都是单调递增的，双指针即可。

发现不用管区间长度恰好为 $k$，因为考虑可以不选区间内没有贡献的路径，极差仍然不变。

所以我们只需要动态维护每个点被覆盖多少次即可。

树剖套线段树，线段树维护区间最大值，查询全局最大值是否为 $k$。

做完了。时间复杂度 $O(m\log^2n)$。

## AC 代码

```cpp
#include<bits/stdc++.h>
#define Code using
#define by namespace
#define wjb std
Code by wjb;
int in()
{
	int k=0,f=1;char c=getchar();
	while(c<'0'||c>'9'){if(c=='-')f=-1;c=getchar();}
	while(c>='0'&&c<='9')k=k*10+c-'0',c=getchar();
	return k*f;
}
void out(int x)
{
	if(x<0)putchar('-'),x=-x;
	if(x<10)putchar(x+'0');
	else out(x/10),putchar(x%10+'0');
}
const int N=5e4+10;
int siz[N],fa[N],son[N],dep[N];
vector<int>e[N];
void build(int u,int f)
{
	fa[u]=f,siz[u]=1,dep[u]=dep[f]+1;
	for(int v:e[u])
	{
		if(v==f)continue;
		build(v,u),siz[u]+=siz[v];
		if(!son[u]||siz[v]>siz[son[u]])son[u]=v;
	}
}
int top[N],dfn[N],cnt=0;
void cut(int u,int fr)
{
	top[u]=fr,dfn[u]=++cnt;
	if(son[u])cut(son[u],fr);
	for(int v:e[u])if(v!=fa[u]&&v!=son[u])cut(v,v);
}
struct Seg
{
	struct node{int l,r,maxx,tag;}tr[N<<2];
	#define lc (x<<1)
	#define rc (x<<1|1)
	void pushup(int x){tr[x].maxx=max(tr[lc].maxx,tr[rc].maxx);}
	void set(int x,int v){tr[x].maxx+=v,tr[x].tag+=v;}
	void pushdown(int x)
	{
		if(!tr[x].tag)return;
		set(lc,tr[x].tag),set(rc,tr[x].tag),tr[x].tag=0;
	}
	void build(int x,int l,int r)
	{
		tr[x].l=l,tr[x].r=r;
		if(l==r)return;
		int mid=(l+r)>>1;
		build(lc,l,mid),build(rc,mid+1,r),pushup(x);
	}
	void modify(int x,int l,int r,int v)
	{
		if(tr[x].l>r||tr[x].r<l)return;
		if(l<=tr[x].l&&tr[x].r<=r)return set(x,v);
		pushdown(x),modify(lc,l,r,v),modify(rc,l,r,v),pushup(x);
	}
}T;
int dis(int u,int v)
{
	int res=dep[u]+dep[v];
	while(top[u]!=top[v])
	{
		if(dep[top[u]]<dep[top[v]])swap(u,v);
		u=fa[top[u]];
	}
	if(dep[u]>dep[v])swap(u,v);
	return res-2*dep[u]+1;
}
void modify(int u,int v,int w)
{
	while(top[u]!=top[v])
	{
		if(dep[top[u]]<dep[top[v]])swap(u,v);
		T.modify(1,dfn[top[u]],dfn[u],w),u=fa[top[u]];
	}
	if(dep[u]>dep[v])swap(u,v);
	T.modify(1,dfn[u],dfn[v],w);
}
struct q
{
	int u,v,dis;
	bool operator<(const q &a)const{return dis<a.dis;}
}a[N];
int main()
{
	int n=in(),m=in(),k=in();
	for(int i=1;i<n;i++)
	{
		int u=in(),v=in();
		e[u].push_back(v),e[v].push_back(u);
	}
	build(1,0),cut(1,1),T.build(1,1,n);
	for(int i=1;i<=m;i++)a[i].u=in(),a[i].v=in(),a[i].dis=dis(a[i].u,a[i].v);
	sort(a+1,a+m+1);int ans=1e9;
	for(int i=1,j=0;i<=m;i++)
	{
		modify(a[i].u,a[i].v,1);
		for(;T.tr[1].maxx==k;j++)ans=min(ans,a[i].dis-a[j].dis),modify(a[j].u,a[j].v,-1);
	}
	if(ans==1e9)out(-1);
	else out(ans);
	return 0;
}
```
