## 分析

删边最短路。

::::warning[定义]

设 $\operatorname{dis}(u,v)$ 为 $u,v$ 的最短路，$\operatorname{w}(u,v)$ 为 $(u,v)$ 这条边的边权。

::::

对于一条边 $(u,v)$，如果它不在 $1$ 到 $n$ 的最短路上，那么它对答案没有影响。也就是说需要维护的只有在 $1$ 到 $n$ 最短路上的边。

先求出 $1,n$ 到所有点的距离，特判一下如果一开始 $1,n$ 之间就无法到达全输出 `T_T` 即可。

构造一棵从 $1$ 出发的最短路树。很明显需要维护的边都在最短路树上。

当我们断掉一个需要维护的边 $(u,v)$，它会把整棵最短路树分成两颗树，此时需要一条路径把两棵树连起来这样 $1,n$ 之间才会有通路。

而这条路径只会有一条边。证明如下。

::::info[证明]

如果一条边已经在树上，这条边不会把两棵树连起来，因此我们只考虑非树边。

对于一条非树边，如果它连接的两点 $(u,v)$ 在同一颗树内，那么 $u,v$ 之间的最短路并不是这条边，不会产生贡献。因此连接同一棵树内的两点的边不会在这个路径内，因此路径上只会有一条连接在两棵树的边。

::::

我们对于每一条需要维护的边找哪些边可能会产生贡献不好找，因此可以反过来想，对于每一条非树边，找它可能会对哪些边产生贡献。

很明显，一条非树边 $(u,v)$ 只会对树上 $u,v$ 的路径上的边产生贡献。

这时仍需要分类讨论：
- 当断边在 $\operatorname{lca}(u,v),u$ 的路径上时，这条边产生的贡献为 $\operatorname{dis}(1,v)+\operatorname{w}(u,v)+\operatorname{dis}(u,n)$。
- 当断边在 $\operatorname{lca}(u,v),v$ 的路径上时，这条边产生的贡献为 $\operatorname{dis}(1,u)+\operatorname{w}(u,v)+\operatorname{dis}(v,n)$。

对于每一条树边，取 $\min$ 即可。

也就是说，我们需要维护路径取最小值，单点查询。

很容易想到直接树剖即可。（可以顺手把 $\operatorname{lca}(u,v)$ 也给求了）

树剖操作的是点权，那么我们可以把对边 $(u,v)$ 的操作转化为对 $u,v$ 深度较大的点的操作。

求 $\operatorname{dis}(1/n,i)$、求最短路树以及求最短路上的边可以用 Dijkstra 来求。

复杂度为 $O((n+m)  \log n)$。

### 代码
```cpp
#include<bits/stdc++.h>
using namespace std;
const long long mod1=998244353;
const long long mod2=1000000007; 
const long long inf=0x3f3f3f3f3f3f3f3f;
struct nodedot{
	vector<pair<long long,pair<long long,long long> > >e;
	long long dis;
	long long dis1,disn;
	bool vis;
	pair<long long,pair<long long,long long> >mptfa;
}dot[300001];
struct nodecut{
	long long val;
	vector<long long>e;
	long long fa,hson;
	long long dfn;
	long long dep;
	long long siz;
	long long stringtop;
}Treecut[300001];
struct nodeStree{
	long long l,r,mins;
	long long tagmin;
}Stree[1200001];
long long n,m;
bool intree[300001];
bool inminroad[300001];
vector<pair<pair<long long,long long>,long long> >edge;

void init();
void domemset();
long long read();
void write(long long x);

priority_queue<pair<long long,long long>,vector<pair<long long,long long> >,greater<pair<long long,long long> > >q;
void dij(long long sta,bool flag)
{
	for(int i=1;i<=n;i++)
		dot[i].dis=inf,dot[i].vis=0;
	dot[sta].dis=0;
	q.push({0,sta});
	while(!q.empty())
	{
		long long x=q.top().second;
		q.pop();
		if(dot[x].vis==1)
			continue;
		dot[x].vis=1;
		for(int i=0;i<dot[x].e.size();i++)
		{
			long long v=dot[x].e[i].second.first,w=dot[x].e[i].second.second,id=dot[x].e[i].first;
			if(dot[x].dis+w<dot[v].dis)
			{
				if(flag==1)
					dot[v].mptfa={id,{x,w}};
				dot[v].dis=dot[x].dis+w;
				q.push({dot[v].dis,v});
			}
		}
	}
	for(int i=1;i<=n;i++)
		if(sta==1)
			dot[i].dis1=dot[i].dis;
		else
			dot[i].disn=dot[i].dis;
	return ;
}

void dfs1(long long x)
{
	Treecut[x].dep=Treecut[Treecut[x].fa].dep+1;
	Treecut[x].val=inf;
	Treecut[x].siz=1;
	for(int i=0;i<Treecut[x].e.size();i++)
	{
		long long v=Treecut[x].e[i];
		if(v==Treecut[x].fa)
			continue;
		Treecut[v].fa=x;
		dfs1(v);
		Treecut[x].siz+=Treecut[v].siz;
		if(Treecut[v].siz>Treecut[Treecut[x].hson].siz)
			Treecut[x].hson=v;
	}
	return ;
}
long long tot=0;
void dfs2(long long x,long long stringtop)
{
	Treecut[x].dfn=++tot;
	Treecut[x].stringtop=stringtop;
	if(Treecut[x].hson!=0)
		dfs2(Treecut[x].hson,stringtop);
	for(int i=0;i<Treecut[x].e.size();i++)
	{
		long long v=Treecut[x].e[i];
		if(v==Treecut[x].fa||v==Treecut[x].hson)
			continue;
		dfs2(v,v);
	}
	return ;
}

void pushdown(long long s)
{
	Stree[s*2].mins=min(Stree[s*2].mins,Stree[s].tagmin);
	Stree[s*2+1].mins=min(Stree[s*2+1].mins,Stree[s].tagmin);
	Stree[s*2].tagmin=min(Stree[s*2].tagmin,Stree[s].tagmin);
	Stree[s*2+1].tagmin=min(Stree[s*2+1].tagmin,Stree[s].tagmin);
	Stree[s].tagmin=inf;
	return ;
}
void pushup(long long s)
{
	Stree[s].mins=min(Stree[s*2].mins,Stree[s*2+1].mins);
	return ;
}
void build(long long l,long long r,long long s)
{
	Stree[s].l=l;Stree[s].r=r;Stree[s].mins=Stree[s].tagmin=inf;
	if(l==r)
		return ;
	long long mid=(l+r)>>1;
	build(l,mid,s*2);build(mid+1,r,s*2+1);
	return ;
}
void mmin(long long l,long long r,long long sum,long long s)
{
	if(l>r)
		swap(l,r);
	if(Stree[s].l>r||Stree[s].r<l)
		return ;
	if(Stree[s].l>=l&&Stree[s].r<=r)
	{
		Stree[s].mins=min(Stree[s].mins,sum);
		Stree[s].tagmin=min(Stree[s].tagmin,sum);
		return ;
	}
	pushdown(s);
	mmin(l,r,sum,s*2);mmin(l,r,sum,s*2+1);
	pushup(s);
	return ;
}
long long ffind(long long l,long long r,long long s)
{
	if(l>r)
		swap(l,r);
	if(Stree[s].l>r||Stree[s].r<l)
		return inf;
	if(Stree[s].l>=l&&Stree[s].r<=r)
		return Stree[s].mins;
	pushdown(s);
	return min(ffind(l,r,s*2),ffind(l,r,s*2+1));
}

long long findlca(long long x,long long y)
{
	while(Treecut[x].stringtop!=Treecut[y].stringtop)
	{
		if(Treecut[Treecut[x].stringtop].dep<Treecut[Treecut[y].stringtop].dep)
			swap(x,y);
		x=Treecut[Treecut[x].stringtop].fa;
	}
	if(Treecut[x].dep<Treecut[y].dep)
		swap(x,y);
	return y;
}
void minroad(long long x,long long lca,long long sum)
{
	while(Treecut[x].stringtop!=Treecut[lca].stringtop)
	{
		mmin(Treecut[x].dfn,Treecut[Treecut[x].stringtop].dfn,sum,1);
		x=Treecut[Treecut[x].stringtop].fa;
	}
	if(x!=lca)
		mmin(Treecut[lca].dfn+1,Treecut[x].dfn,sum,1);
	return ;
}

void fun()
{
	domemset();
	n=read();m=read();
	edge.push_back({{0,0},0});
	for(int i=1;i<=m;i++)
	{
		long long x=read(),y=read(),z=read();
		dot[x].e.push_back({i,{y,z}});
		dot[y].e.push_back({i,{x,z}});
		edge.push_back({{x,y},z});
	}
	dij(1,1);dij(n,0);
	long long tmp=n;
	if(dot[1].disn==inf)
	{
		for(int i=1;i<=m;i++)
			putchar('T'),putchar('_'),putchar('T'),putchar('\n');
		return ;
	}
//	for(int i=1;i<=n;i++)
//	{
//		long long id=dot[i].mptfa.first;
//		cout<<id<<endl<<i<<" "<<dot[i].mptfa.second.first<<" "<<dot[i].mptfa.second.second<<endl;
//		cout<<edge[id].first.first<<" "<<edge[id].first.second<<" "<<edge[id].second<<endl;
//	}
	while(tmp!=1)
	{
		long long id=dot[tmp].mptfa.first,x=edge[id].first.first,y=edge[id].first.second;
		if(tmp==x)
			tmp=y;
		else if(tmp==y)
			tmp=x;
		inminroad[id]=1;
	}
	for(int i=2;i<=n;i++)
	{
		long long x=i,y=dot[i].mptfa.second.first,id=dot[i].mptfa.first;
		Treecut[x].e.push_back(y);
		Treecut[y].e.push_back(x);
		intree[id]=1;
	}
	dfs1(1);
	dfs2(1,1);
//	for(int i=1;i<=n;i++)
//	{
//		cout<<i<<endl;
//		cout<<Treecut[i].fa<<" "<<Treecut[i].hson<<" "<<Treecut[i].dfn<<" "<<Treecut[i].siz<<" "<<Treecut[i].dep<<" "<<Treecut[i].stringtop<<endl;
//		for(int j=0;j<Treecut[i].e.size();j++)
//			cout<<Treecut[i].e[j]<<" ";
//		cout<<endl; 
//	}
	build(1,n,1);
	for(int i=1;i<=m;i++)
	{
		if(intree[i]==1)
			continue;
		long long u=edge[i].first.first,v=edge[i].first.second,w=edge[i].second,lca=findlca(u,v);
		minroad(u,lca,dot[v].dis1+w+dot[u].disn);
		minroad(v,lca,dot[u].dis1+w+dot[v].disn);
	}
	for(int i=1;i<=m;i++)
	{
		if(inminroad[i]==0)
		{
			write(dot[1].disn);putchar('\n');
			continue;
		}
		long long u=edge[i].first.first,v=edge[i].first.second,awa;
		if(Treecut[u].dep>Treecut[v].dep)
			awa=u;
		else
			awa=v;
		long long qwq=ffind(Treecut[awa].dfn,Treecut[awa].dfn,1);
		if(qwq==inf)
			putchar('T'),putchar('_'),putchar('T'),putchar('\n');
		else
			write(qwq),putchar('\n');
	}
	return ;
}


int main()
{
//	freopen(".in","r",stdin);
//	freopen(".out","w",stdout);
	srand(time(NULL));
	init();
//	t=read();
//	for(int i=1;i<=t;i++)
//	while(1)
		fun();
	return 0;
}
void init()
{
	
	return ;
}
void domemset()
{

	return ;
}
long long read()
{
	long long x=0,f=1;
	char ch=getchar();
	while(ch<'0'||ch>'9')
	{
		if(ch=='-')
			f=-1;
		ch=getchar();
	}
	while(ch>='0'&&ch<='9')
	{
		x=(x<<3)+(x<<1)+(ch^'0');
		ch=getchar();
	}
	return x*f;
}
void write(long long x)
{
	if(x<0)
		putchar('-'),x=-x;
	if(x>=10)
		write(x/10);
	putchar((x%10)^'0');
	return ;
}
```
