[题目传送门](https://www.luogu.com.cn/problem/P2173)

## 读题

我们一上来就注意到颜色数量 $C$ 极其小的范围，且任何操作或询问都没有复杂的跨颜色行为。\
对于这种每个边（或者点）存在极有限的状态，且状态之间没什么联系的情况下，可以尝试往分层的方向去想。

## 思考

对于这道题，我们发现甚至对每一个颜色都建 $n$ 个点，连边时只用在对应颜色的那 $n$ 个点之间建边就好了，而且题目要求的图有一个很好的性质：

> **当我们将一种颜色的图单独抽离出来时，它一定是一个森林（甚至是由许多链构成的）**。

那我们的的操作就变成了在几个森林里建边删边，链上询问，我们~~惊讶地~~发现 **LCT** 完美适配这样的问题。

## 主操作

我们只需要一个能维护链上最大值的 LCT 就行了。\
对于每种操作化为以下问题：

1. 改变每种颜色的图里 $x$ 的权值。
2. 删除 $(u,v)$ 原本颜色的图中的 $(u,v)$ 并在颜色为 $w$ 的图中建 $(u,v)$ 这条边。
3. 在颜色为 $c$ 的图中查询 $u → v$ 路径上点的最大值。

对于操作 2，想要求 $(u,v)$ 原本的颜色，建立一个 set 作为边集，存储边的端点，颜色，因为保证没有重边，所以每次按照端点查询，得到对应边的颜色后删除再加入就好了

## 合法性

但到这里还没完，题目还有一堆要判断的合法性，让我们依次化解：

- "No such edge."：每次更改前在 set 中查询边是否存在就行。
- "Success." 特殊情况：若改色前后颜色相同则相当于没有修改，自然属于修改成功了。
- "Error 1."：建立点度数数组，若度数已经是 2 了则不合法。
- "Error 2."：LCT 是可以做到并查集的功能的，若在连边之前两点就已经连通（在同一并查集）了，则不合法。
- "-1"：同上，若查询时两点不连通（不在同一并查集），则不合法。

至此所有操作完成，题目得解。

## Code

```cpp
#include<iostream>
#include<set>
using namespace std;
struct TREE{
	int fa,son[2],val,maxx,lz;
}t[110005];
struct edge{
	int x,y,c;
	bool operator<(const edge& b) const
	{
		if(x==b.x)
			return y<b.y;
		return x<b.x;
	} 
};
set<edge> s;
void pushup(int x){
	t[x].maxx=max(t[x].val,max(t[t[x].son[0]].maxx,t[t[x].son[1]].maxx));
}
int csum[10005][11];
int isr(int x)
{
	int f=t[x].fa;
	if(x==t[f].son[0])
		return 0;
	if(x==t[f].son[1])
		return 1;
	return -1;
}
void pushdown(int x)
{
	if(!t[x].lz)
		return;
	swap(t[x].son[0],t[x].son[1]);
	t[t[x].son[0]].lz^=1;
	t[t[x].son[1]].lz^=1;
	t[x].lz=0;
}
void pushall(int x)
{
	if(isr(x)!=-1)
		pushall(t[x].fa);
	pushdown(x);
}
void rotate(int x)
{
	int y=t[x].fa;
	int z=t[y].fa;
	int q=isr(x);
	int p=isr(y);
	int u=t[x].son[q^1];
	if(p!=-1)
		t[z].son[p]=x;
	t[x].fa=t[y].fa;
	t[u].fa=y;
	t[y].son[q]=u;
	t[x].son[q^1]=y;
	t[y].fa=x;
	pushup(y);
	pushup(x);
}
void splay(int x)
{
	pushall(x);
	while(isr(x)!=-1)
	{
		int y=t[x].fa;
		if(isr(x)==isr(y))
			rotate(y);
		rotate(x);
	}
}
void access(int x)
{
	int k=0;
	while(x)
	{
		splay(x);
		t[x].son[1]=k;
		pushup(x);
		k=x;
		x=t[x].fa;
	}
}
void makeroot(int x)
{
	access(x);
	splay(x);
	t[x].lz^=1;
	pushdown(x);
}
int findroot(int x)
{
	access(x);
	splay(x);
	while(t[x].son[0])
	{
		pushdown(x); 
		x=t[x].son[0];
	}
	return x;
}
void link(int x,int y)
{
	makeroot(x);
	if(findroot(y)==x)
		return;
	t[x].fa=y;
}
void cut(int x,int y)
{
	makeroot(x);
	access(y);
	splay(y);
	if(t[x].fa==y&&t[x].son[1]==0&&t[y].son[0]==x)
		t[y].son[0]=t[x].fa=0;
}
void change(int x,int k)
{
	splay(x);
	t[x].val=k;
	pushup(x);
}
int query(int x,int y)
{
	makeroot(x);
	access(y);
	splay(y);
	return t[y].maxx;
}
int main()
{
	int n,m,c,k;
	cin>>n>>m>>c>>k;
	for(int i=1;i<=n;i++)
	{
		cin>>t[i].val;
		for(int j=0;j<=c;j++)
			t[i+j*n].val=t[i].val;
	}
	for(int i=1;i<=m;i++)
	{
		int u,v,w;
		csum[u][w]++;
		csum[v][w]++;
		cin>>u>>v>>w;
		s.insert({min(u,v),max(u,v),w});
		link(u+n*w,v+n*w);
	}
	while(k--)
	{
		int opt,x,y,z;
		cin>>opt;
		if(opt==0)
		{
			cin>>x>>y;
			for(int i=0;i<c;i++)
				change(x+i*n,y);
		}
		else if(opt==1)
		{
			cin>>x>>y>>z;
			auto l=s.find({min(x,y),max(x,y),0});
			if(l==s.end())
			{
				cout<<"No such edge."<<endl;
				continue;
			}
			int k=(*l).c;
			if(k==z)
			{
				cout<<"Success."<<endl;
				continue;
			}
			if(csum[x][z]==2||csum[y][z]==2)
			{
				cout<<"Error 1."<<endl;
				continue;
			}
			if(findroot(x+n*z)==findroot(y+n*z))
			{
				cout<<"Error 2."<<endl;
				continue;
			}
			cout<<"Success."<<endl;
			csum[x][z]++;
			csum[y][z]++;
			csum[x][k]--;
			csum[y][k]--;
			s.erase(l);
			s.insert({min(x,y),max(x,y),z});
			cut(x+k*n,y+k*n);
			link(x+n*z,y+n*z);
		}
		else
		{
			cin>>z>>x>>y;
			if(findroot(x+n*z)!=findroot(y+n*z))
			{
				cout<<-1<<endl;
				continue;
			}
			cout<<query(x+n*z,y+n*z)<<endl;
		}
	}
	return 0;
}
```
