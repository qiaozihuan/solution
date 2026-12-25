### 前言
想了半天的动态维护最小生成树，结果发现 $V\le 10$ 瞬间释然了。

### solution
由于每条边会在某一时间出现，又在某一时间消失，所以考虑将询问与修改离线下来，在时间轴上进行线段树分治。对整棵线段树递归，每到达一个区间加上需要加上的边，离开的时候再倒着删掉这些边。

那么改怎么维护最大边最小呢？考虑维护 $[0,V]$ 的并查集各一个，第 $i$ 个并查集中只加入边权在 $[0,i]$ 中的边。对于每个查询，从小到大遍历并查集，当发现在第 $i$ 个并查集中两点连通时，说明答案为 $i$，退出循环。

注意这里的并查集不能路径压缩，因为存在删边操作，所以需要保留原父亲。这使得我们需要使用启发式合并来控制深度，与线段树分治的模板题类似。总时间复杂度 $O(q \log n V)$。

### 补充一点
为什么需要在线段树上处理增删边而不是之间从前往后扫即可？因为线段树天然具有递归结构，这使得先加入的边会后删除，类似于栈，这样能轻松维护可撤销并查集。否则加边删边乱序，难以维护，可以自己尝试举个例子理解。

### 代码
```cpp
#include <iostream>
#include <cstdio>
#include <vector>
#include <algorithm>
#include <stack>
using namespace std;
int read()
{
	char c=getchar();
	int f=1,x=0;
	while(c<'0'||c>'9')
	{
		if(c=='-') f=-1;
		c=getchar();
	}
	while(c>='0'&&c<='9')
	{
		x=(x<<1)+(x<<3)+(c^'0');
		c=getchar();
	}
	return x*f;
}
void print(int x)
{
	if(x<0)
	{
		putchar('-');
		x=-x;
	}
	if(x>9) print(x/10);
	putchar(x%10+'0');
}
const int N=1e5+5;
int n,m,cnt,q[N][2],ans[N];
stack<pair<int,int>> st[15];
struct node
{
	int u,v,w,t;
}a[N];
bool cmp(node x,node y)
{
	if(x.u==y.u)
	{
		if(x.v==y.v) return x.t<y.t;
		return x.v<y.v;
	}
	return x.u<y.u;
}
struct edge
{
	int u,v,w;
};
struct dsu
{
	int fa[N],sz[N];
	void init()
	{
		for(int i=1;i<=n;i++) fa[i]=i,sz[i]=1;
	}
	int findfa(int x)
	{
		if(x==fa[x]) return x;
		return findfa(fa[x]);
	}
	void merge(int x,int y,int o,int u)
	{
		x=findfa(x);
		y=findfa(y);
		if(x==y) return;
		if(sz[x]<sz[y]) swap(x,y);
		st[o].push(make_pair(u,y));
		fa[y]=x;
		sz[x]+=sz[y];
	}
	void remerge(int x)
	{
		sz[fa[x]]-=sz[x];
		fa[x]=x;
	}
}d[15];
vector<edge> tr[N<<2];
void addedge(int p,int s,int t,int l,int r,int u,int v,int w)
{
	if(s>=l&&t<=r)
	{
		tr[p].push_back((edge){u,v,w});
		return;
	}
	int mid=(s+t)>>1;
	if(l<=mid) addedge(p<<1,s,mid,l,r,u,v,w);
	if(r>mid) addedge(p<<1|1,mid+1,t,l,r,u,v,w);
}
void query(int p,int s,int t)
{
	int mid=(s+t)>>1;
	for(auto it=tr[p].begin();it!=tr[p].end();it++)
	{
		int u=(*it).u,v=(*it).v,w=(*it).w;
		for(int i=w;i<=10;i++) d[i].merge(u,v,i,p);
	}
	if(s==t)
	{
		int u=q[s][0],v=q[s][1];
		if(u)
		{
			ans[s]=-1;
			for(int i=0;i<=10;i++)
			{
				if(d[i].findfa(u)==d[i].findfa(v))
				{
					ans[s]=i;
					break;
				}
			}
		}
	}
	else
	{
		query(p<<1,s,mid);
		query(p<<1|1,mid+1,t);
	}
	for(int i=0;i<=10;i++)
	{
		while(st[i].size()&&st[i].top().first==p)
		{
			d[i].remerge(st[i].top().second);
			st[i].pop();
		}
	}
}
int main()
{
	n=read();
	m=read();
	for(int i=1;i<=m;i++)
	{
		int op=read();
		if(op==2)
		{
			q[i][0]=read()+1;
			q[i][1]=read()+1;
			continue;
		}
		cnt++;
		a[cnt].u=read()+1;
		a[cnt].v=read()+1;
		if(a[cnt].u>a[cnt].v) swap(a[cnt].u,a[cnt].v);
		if(op==0) a[cnt].w=read();
		a[cnt].t=i;
	}
	sort(a+1,a+1+cnt,cmp);
	for(int i=1;i<=cnt;i++)
	{
		if(i<cnt&&a[i].u==a[i+1].u&&a[i].v==a[i+1].v)
		{
			addedge(1,1,m,a[i].t,a[i+1].t,a[i].u,a[i].v,a[i].w);
			i++;
		}
		else addedge(1,1,m,a[i].t,m,a[i].u,a[i].v,a[i].w);
	}
	for(int i=0;i<=10;i++) d[i].init();
	query(1,1,m);
	for(int i=1;i<=m;i++)
	{
		if(q[i][0])
		{
			print(ans[i]);
			putchar('\n');
		}
	}
	return 0;
}
```
