前言：一开始以为是板题，然后发现寄飞了。

------

首先，可以发现要求维护三个操作：

1. 加边。
2. 单点修改点权。
3. 查询两点间割点点权和并置为零。

显然，如果保证是一个森林，那就是 LCT 的裸题，那么就要考虑如何维护割点。

考虑维护圆方树，那么两点间的路径上的圆点就是割点，又变成了 LCT 裸题，而圆方树的维护也不难，对于每次加入的一条边，如果端点不连通就直接连边，否则将圆方树上两点间的路径边断开，并将路径上的点连向一个新的方点（这样最后维护的多半不是一颗圆方树，但是满足两点间的路径上的“圆点”（即 $1$ 到 $n$ 的点）都是原图的割点）。

这样操作，会使树高变为树高减路径长度再加回 $3$（大概理解一下这个，个人感觉和并查集很像，区别在于一个连向新建的点，一个连向原有的根节点），那么总的操作次数为 $\mathcal{O}(n)$ 级别，复杂度即为 $\mathcal{O}(n \log n)$。

还有一种方法，就是对于这条路径在 LCT 上 Splay 打一个 tag，表示这条路径要被清空连向另一个点，这样就是很正常的 LCT ，并且常数更小。

代码如下（直接断边）：

``````cpp
#include<bits/stdc++.h>
using namespace std;

struct tre
{
	int son[2];
	int fa;
	long long size,tot,tag,tag1;
}t[2000001];
int cnt;
inline int getlr(int x){return (t[t[x].fa].son[1]==x);}
inline int isroot(int x){return (t[t[x].fa].son[0]!=x and t[t[x].fa].son[1]!=x);}
inline void pushup(int x)
{
	t[x].size=t[t[x].son[0]].size+t[t[x].son[1]].size+t[x].tot;
}
inline void pushdown(int x)
{
	if(t[x].tag)
	{
		swap(t[x].son[0],t[x].son[1]);
		if(t[x].son[0])t[t[x].son[0]].tag^=1;
		if(t[x].son[1])t[t[x].son[1]].tag^=1;
		t[x].tag=0;
	}
	if(t[x].tag1)
	{
		t[t[x].son[0]].size=0;
		t[t[x].son[1]].size=0;
		t[t[x].son[0]].tot=0;
		t[t[x].son[1]].tot=0;
		t[t[x].son[0]].tag1|=1;
		t[t[x].son[1]].tag1|=1;
		t[x].tag1=0;
	}
	pushup(x);
}
inline void update(int x)
{
	if(!isroot(x))update(t[x].fa);
	pushdown(x);
}
inline void rotate(int x)
{
	if(isroot(x))return;
	int y=t[x].fa,z=t[y].fa,k=getlr(x),kk=getlr(y);
	if(!isroot(y))t[z].son[kk]=x;
	t[x].fa=z;t[y].fa=x;
	t[t[x].son[k^1]].fa=y;
	t[y].son[k]=t[x].son[k^1];
	t[x].son[k^1]=y;
	pushup(y);pushup(x);pushup(z);
}
inline void splay(int x)
{
	update(x);
	if(isroot(x))return;
	for(int f=t[x].fa;f=t[x].fa,(!isroot(x));rotate(x))
	{
		if(!isroot(f))rotate(getlr(x)==getlr(f)?f:x);
	}
}
inline int access(int x)
{
	int p;
	for(p=0;x;p=x,x=t[x].fa)
	{
		splay(x);t[x].son[1]=p;pushup(x);
	}
	return p;
}
inline void makeroot(int x)
{
	x=access(x);
	t[x].tag^=1;
}
inline void split(int x,int y)
{
	makeroot(x);access(y);
}
inline int find(int x)
{
	access(x);
	splay(x);
	pushdown(x);
	while(t[x].son[0])x=t[x].son[0],pushdown(x);
	splay(x);
	return x;
}
stack<int> stk;
inline void dfs(int x)
{
	pushdown(x);
	if(t[x].son[0])dfs(t[x].son[0]);
	stk.push(x);
	if(t[x].son[1])dfs(t[x].son[1]);
}
inline void cut(int x,int y)
{
	int fx=find(x),fy=find(y);
	if(fx!=fy)return;
	split(x,y);splay(x);splay(y);
	if(t[x].fa!=y)return;
	if(t[x].son[getlr(x)^1])return;
	pushdown(y);
	t[x].fa=t[y].son[getlr(x)]=0;
	pushup(y);
}
int n,m;
inline void link(int x,int y)
{
	int fx=find(x),fy=find(y);
	if(fx==fy)
	{
		split(x,y);
		splay(y);
		++cnt;
		while(!stk.empty())stk.pop();
		dfs(y);
		while(!stk.empty())
		{
			int x=stk.top();stk.pop();
			link(cnt+n,x);
			if(stk.empty())
			{
				break;
			}
			cut(x,stk.top());
		}
		return;
	}
	makeroot(x);
	splay(x);
	t[x].fa=y;
}
inline long long query(int x,int y)
{
	int fx=find(x),fy=find(y);
	if(fx!=fy)return 0;
	split(x,y);
	splay(y);
	pushdown(y);pushup(y);
	long long ret=t[y].size;
	t[y].size=t[y].tot=0;
	t[y].tag1|=1;
	return ret;
}
long long lastans=0;
int main()
{
	scanf("%d%d",&n,&m);
	while(m--)
	{
		int opt;long long x,y;scanf("%d%lld%lld",&opt,&x,&y);
		x^=lastans%n;
		if(x>n)x%=n;
		if(!x)x=1;
		y^=lastans%n;
		if(y>n)y%=n;
		if(!y)y=1;
		if(opt==1)
		{
			link(x,y);
			continue;
		}
		if(opt==2)
		{
			makeroot(x);
			splay(x);
			t[x].tot+=y;
			pushup(x);continue;
		}
		if(opt==3)
		{
			lastans=query(x,y);
			printf("%lld\n",lastans);
		}
	}
	return 0;
}
``````

另一份打 tag 的代码：

``````cpp
#include<bits/stdc++.h>
using namespace std;

struct tre
{
	int son[2];
	int fa;
	long long size,tot,tag,tag1;
	int tag2;
}t[2000001];
int cnt;
inline void link(int x,int y);
inline int getlr(int x){return (t[t[x].fa].son[1]==x);}
inline int isroot(int x){return (t[t[x].fa].son[0]!=x and t[t[x].fa].son[1]!=x);}
inline void pushup(int x)
{
	t[x].size=t[t[x].son[0]].size+t[t[x].son[1]].size+t[x].tot;
}
inline void pushdown(int x)
{
	if(t[x].tag)
	{
		swap(t[x].son[0],t[x].son[1]);
		if(t[x].son[0])t[t[x].son[0]].tag^=1;
		if(t[x].son[1])t[t[x].son[1]].tag^=1;
		t[x].tag=0;
	}
	if(t[x].tag1)
	{
		t[t[x].son[0]].size=0;
		t[t[x].son[1]].size=0;
		t[t[x].son[0]].tot=0;
		t[t[x].son[1]].tot=0;
		t[t[x].son[0]].tag1|=1;
		t[t[x].son[1]].tag1|=1;
		t[x].tag1=0;
	}
	if(t[x].tag2)
	{
		t[t[x].son[0]].tag2=t[x].tag2;
		t[t[x].son[1]].tag2=t[x].tag2;
		t[t[x].son[0]].fa=t[x].son[0]=0;
		t[t[x].son[1]].fa=t[x].son[1]=0;
		t[x].fa=t[x].tag2;
		t[x].tag2=0;
	}
	pushup(x);
}
inline void update(int x)
{
	if(!isroot(x))update(t[x].fa);
	pushdown(x);
}
inline void rotate(int x)
{
	if(isroot(x))return;
	int y=t[x].fa,z=t[y].fa,k=getlr(x),kk=getlr(y);
	if(!isroot(y))t[z].son[kk]=x;
	t[x].fa=z;t[y].fa=x;
	t[t[x].son[k^1]].fa=y;
	t[y].son[k]=t[x].son[k^1];
	t[x].son[k^1]=y;
	pushup(y);pushup(x);pushup(z);
}
inline void splay(int x)
{
	update(x);
	if(isroot(x))return;
	for(int f=t[x].fa;f=t[x].fa,(!isroot(x));rotate(x))
	{
		if(!isroot(f))rotate(getlr(x)==getlr(f)?f:x);
	}
}
inline int access(int x)
{
	int p;
	for(p=0;x;p=x,x=t[x].fa)
	{
		splay(x);t[x].son[1]=p;pushup(x);
	}
	return p;
}
inline void makeroot(int x)
{
	x=access(x);
	t[x].tag^=1;
}
inline void split(int x,int y)
{
	makeroot(x);access(y);
}
inline int find(int x)
{
	access(x);
	splay(x);
	pushdown(x);
	while(t[x].son[0])x=t[x].son[0],pushdown(x);
	splay(x);
	return x;
}
stack<int> stk;
inline void dfs(int x)
{
	pushdown(x);
	if(t[x].son[0])dfs(t[x].son[0]);
	stk.push(x);
	if(t[x].son[1])dfs(t[x].son[1]);
}
inline void cut(int x,int y)
{
	int fx=find(x),fy=find(y);
	if(fx!=fy)return;
	split(x,y);splay(x);splay(y);
	if(t[x].fa!=y)return;
	if(t[x].son[getlr(x)^1])return;
	pushdown(y);
	t[x].fa=t[y].son[getlr(x)]=0;
	pushup(y);
}
int n,m;
inline void link(int x,int y)
{
	int fx=find(x),fy=find(y);
	if(fx==fy)
	{
		split(x,y);
		splay(y);
		++cnt;
		t[y].tag2=cnt+n;
		
		return;
	}
	makeroot(x);
	splay(x);
	t[x].fa=y;
}
inline long long query(int x,int y)
{
	int fx=find(x),fy=find(y);
	if(fx!=fy)return 0;
	split(x,y);
	splay(y);
	pushdown(y);pushup(y);
	long long ret=t[y].size;
	t[y].size=t[y].tot=0;
	t[y].tag1|=1;
	return ret;
}
long long lastans=0;
int main()
{
	scanf("%d%d",&n,&m);
	while(m--)
	{
		int opt;long long x,y;scanf("%d%lld%lld",&opt,&x,&y);
		x^=lastans%n;
		if(x>n)x%=n;
		if(!x)x=1;
		y^=lastans%n;
		if(y>n)y%=n;
		if(!y)y=1;
		if(opt==1)
		{
			link(x,y);
			continue;
		}
		if(opt==2)
		{
			makeroot(x);
			splay(x);
			t[x].tot+=y;
			pushup(x);continue;
		}
		if(opt==3)
		{
			lastans=query(x,y);
			printf("%lld\n",lastans);
		}
	}
	return 0;
}
``````
