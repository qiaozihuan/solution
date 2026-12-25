# 题解 P11852 \[TOIP 2023] 公路

[题目链接](https://www.luogu.com.cn/problem/P11852)

题意：

> 给一个连通无向图，边有边权。有 $q$ 次询问，每次询问给定两个点 $x,y$，问删去若干条边后使得点 $x,y$ 在同一个边双连通分量的情况下剩余边的最大值最小多少？若无解，输出 - 1。

众所周知，一个边双连通分量中没有桥。根据这个性质进行思考，先建出最小生成树，此时所有树边均为桥。可以发现添加一条连接 $x,y$ 的非树边可以将最小生成树上 $x,y$ 路径的所有树边都不再是桥，同时该边加入后自身不是桥。对于每条树边，记录权值最小的使它不再是桥的边的权值，对于每次询问，给定 $x,y$，答案即为点 $x,y$ 路径上权值的最大值。这个可以用树剖解决。

树剖具体怎么做呢？可以考虑从权值大的边开始，直接将路径上所有边赋值为该权值，因为如果此后有权值更小的非树边能覆盖的话，这个更大的权值会被覆盖。

但是还有一种情况，给定的 $x,y$ 在最小生成树的路径上边的最大值大于树剖算出的答案，此时答案是前者。可以用 Kruskal 重构树以高效速度计算，但由于 $n\leq 10^3$，暴力计算也可通过。

代码如下：

```cpp
#include<iostream>
#include<algorithm>
#include<vector>
using namespace std;
struct daan{
	int u,v,ct;
}line[1000001];
struct tree{
	int bh,fbh,dep,fa,siz,son,top;
}g[1001];
struct Seg{
	int data,lan;
}a[8001];
struct ask{
	int u,v;
};
int n,m,d[1001],bh,q,lstroot,lg[1001][1001];
vector<ask>v[1001];
int getfather(int x)//并查集三巨头 
{
	while(d[x]!=x)
	  x=d[x]=d[d[x]];
	return x;
}
void union1(int j,int k)
{
	d[getfather(j)]=getfather(k); 
}
bool same(int j,int k)
{
	return getfather(j)==getfather(k);
}
bool cmp(daan j,daan k)//用于排序 
{
	return j.ct<k.ct;
}
void dfs1(int x,int fa)//树剖预处理 
{
	g[x].fa=fa;
	g[x].dep=g[fa].dep+1;
	g[x].siz=1;
	int mx=0;
	for(int z=0;z<v[x].size();z++)
	{
		if(v[x][z].u==fa)
		  continue;
		dfs1(v[x][z].u,x);
		if(g[v[x][z].u].siz>mx)
		{
			mx=g[v[x][z].u].siz;
			g[x].son=v[x][z].u;
		}
		g[x].siz+=g[v[x][z].u].siz;
	}
}
void dfs2(int x,int top)//树剖预处理 
{
	g[x].top=top;
	bh++;
	g[x].bh=bh;
	g[bh].fbh=x;
	if(g[x].son!=0)
	  dfs2(g[x].son,top);
	for(int z=0;z<v[x].size();z++)
	{
		if(v[x][z].u==g[x].fa||v[x][z].u==g[x].son)
		  continue;
		dfs2(v[x][z].u,v[x][z].u);
	}
}
void build(long long l,long long r,long long p)//初始化 
{
	a[p].data=1e9+1;//赋初值，表示目前添加的边无法使它不再是桥 
	if(l==r)
	  return;
	long long mid=(l+r)>>1;
	build(l,mid,p<<1);
	build(mid+1,r,((p<<1)|1));
}
void pushdown(long long p)//懒标记下传 
{
	if(a[p].lan!=0)
	{
		a[p<<1].lan=a[p<<1].data=a[((p<<1)|1)].lan=a[((p<<1)|1)].data=a[p].lan;
		a[p].lan=0;
	}
}
void updata(int l,int r,int p,int lb,int ub,int val)//区间赋值 
{
	if(lb<=l&&r<=ub)
	{
		a[p].lan=val;
		a[p].data=val;
		return;
	}
	pushdown(p);
	int mid=(l+r)>>1;
	if(lb<=mid)
	  updata(l,mid,p<<1,lb,ub,val);
	if(ub>mid)
	  updata(mid+1,r,((p<<1)|1),lb,ub,val);
	a[p].data=max(a[p<<1].data,a[((p<<1)|1)].data);
}
int query(int l,int r,int p,int lb,int ub)//区间查询 
{
	if(lb<=l&&r<=ub)
	  return a[p].data;
	pushdown(p);
	int mid=(l+r)>>1,ret=0;
	if(lb<=mid)
	  ret=query(l,mid,p<<1,lb,ub);
	if(ub>mid)
	  ret=max(ret,query(mid+1,r,((p<<1)|1),lb,ub));
	return ret;
}
void U(int x,int y,int val)//树剖 
{
	while(g[x].top!=g[y].top)
	{
		if(g[g[x].top].dep<g[g[y].top].dep)
		  swap(x,y);
		updata(1,n,1,g[g[x].top].bh,g[x].bh,val);
		x=g[g[x].top].fa;
	}
	if(g[x].dep>g[y].dep)
	  swap(x,y);
	updata(1,n,1,g[x].bh+1,g[y].bh,val);
}
int Q(int x,int y)
{
	int ret=0;
	while(g[x].top!=g[y].top)
	{
		if(g[g[x].top].dep<g[g[y].top].dep)
		  swap(x,y);
		ret=max(ret,query(1,n,1,g[g[x].top].bh,g[x].bh));
		x=g[g[x].top].fa;
	}
	if(g[x].dep>g[y].dep)
	  swap(x,y);
	ret=max(ret,query(1,n,1,g[x].bh+1,g[y].bh));
	return ret;
}
void dfs3(int x,int fa,int dep,int anc)//暴力算所有点两两在最小生成树上路径边权的最大值 
{
	lg[anc][x]=dep;
	for(int z=0;z<v[x].size();z++)
	{
		if(v[x][z].u==fa)
		  continue;
		dfs3(v[x][z].u,x,max(dep,v[x][z].v),anc);
	}
}
int main()
{
	ios::sync_with_stdio(0);
	cin.tie(0);
	cout.tie(0);
	cin>>n>>m;
	for(int z=1;z<=n;z++)
	  d[z]=z;
	for(int z=1;z<=m;z++)
	  cin>>line[z].u>>line[z].v>>line[z].ct;
	sort(line+1,line+1+m,cmp);
	for(int z=1;z<=m;z++)
	{
		if(same(line[z].u,line[z].v))
		  continue;
		union1(line[z].u,line[z].v);
		v[line[z].u].emplace_back((ask){line[z].v,line[z].ct});//建树 
		v[line[z].v].emplace_back((ask){line[z].u,line[z].ct});
		line[z].ct=1e9+1;
	}
	dfs1(1,0);
	dfs2(1,1);
	for(int z=1;z<=n;z++)//暴力算 
	  dfs3(z,0,0,z);
	sort(line+1,line+1+m,cmp);
	build(1,n,1);
	for(int z=m-n+1;z>0;z--)
	  U(line[z].u,line[z].v,line[z].ct);//从权值大的边开始赋值，这样权值小的边就可以覆盖更劣解 
	cin>>q;
	for(int z=1;z<=q;z++)
	{
		int j,k;
		cin>>j>>k;
		if(Q(j,k)==1e9+1)
		  cout<<"-1\n";
		else
		  cout<<max(lg[j][k],Q(j,k))<<"\n";
	}
	return 0;
}
```
