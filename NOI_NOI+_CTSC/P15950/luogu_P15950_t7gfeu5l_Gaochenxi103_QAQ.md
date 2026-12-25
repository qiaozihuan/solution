拓扑性质和题目的巧妙结合。
## 做法
一上来感觉这个查询的反馈十分有限。

观察到特殊性质 $1$ 是一个链，可以通过比较两点之间的出边数量来确定两个端点，然后将这两个点在以后的查询中都标为 $1$ 变相的删掉了两点对其它点出度的贡献。然后就可以一层一层的还原这个链了。

发现这个过程本质上是一个拓扑。什么时候拓扑会无法还原，原图不是一个 DAG。如果存在环，不同的顺序不会影响通电电阻的数量；就无法确定具体的连边情况。于是，如果拓扑无法处理完，说明无解。

因此，在有解的情况下。原图一定是一个 DAG；结合性质 $1$，由此想到用拓扑来处理。

---

拓扑无非就是要实现两个功能。

1. 判断 $u$ 当前入度是否为 $0$。
2. 找到并判断 $u$ 的出度点 $v$，在删除 $u$ 后是否不存在入度。

对于第一个，直接 $O(n)$ 枚举每个点判断。将全 $0$ 状态，和只有当前判断点 $u$ 为 $0$ 两种状态作比较。因为全 $0$ 一定不存在通电，而第二中只有在 $u$ 有入度的情况下才会存在通电。

对于第二个。将拓扑已处理的点称为蓝点，未处理称做红点。将红点存到 $S$ 里面，发现容易判断 $S$ 中是否存在被 $u$ 连向的点。

于是可以用分治的方式每次划分集合 $S$ 为两半。最后 $|S'|=1$ 且其中存在被 $u$ 连向的点时即找到一个 $v$。

假如已经判断在除去 $u$ 后 $v$ 是否没有入度。对于有入度的情况，将 $v$ 假如考虑队列即可。

::::info[判断 $S$ 中是否存在被 $u$ 连向的点]
```cpp
vector<int>a(n,1);
vector<int>b(n,1);
for(auto v:S)a[v]=b[v]=0;
for(int i=0;i<n;i++)
{
    if(vis[i])//拓扑已处理点
    {
        a[i]=b[i]=0;
    }
}
b[u]=1;
if(query(a,b)==0)return;
```

将 $S$ 和拓扑已处理点所有赋为 $0$ 其他为 $1$。这样贡献通电的只可能是其它点连向 $S$ 中的。（拓扑已处理点不可能存在已处理点外的入度）

然后把 $u$ 赋为 $1$。因为此时 $u$ 是新考虑的拓扑点，它的所有出度要么被赋值为 $1$，要么在 $S$ 里面。而如果在 $S$ 里面存在，会新增通电数量。
::::

::::info[判断在除去 $u$ 后 $v$ 是否没有入度]
```cpp
vector<int>d(n,0);
vector<int>c(n,1);
for(int i=0;i<n;i++)
{
    if(vis[i]||i==v)
    {
        c[i]=0;
    }
}
if(query(c,d)==0)//不存在其它入度了
{
    q.push(v);
}
```
将所有拓扑已处理点和 $v$ 赋为 $0$，其余的为 $1$。如果 $v$ 有未处理的入度，则会存在通电。如果不存在说明没有其它入度了。

::::

拓扑会考虑到每个边，每个边处理后都做一遍分治。因此查询次数为 $O(n+m\log n)$。
## 代码
::::success[Accepted code]
```cpp
#include<bits/stdc++.h>
using namespace std;
#include "voltage.h"
const int N=510;
int n,m;
bool vis[N];
void ans(int u,int v)
{
	answer(u,v);
}
bool check0(int u)
{
	vector<int>a(n,1);
	vector<int>b(n,1);
	b[u]=0;
	return query(a,b)==0;
}
queue<int>q;
void dfs(vector<int>inner,int rt)
{
	if(!inner.size())return ;
	vector<int>a(n,1);
	vector<int>b(n,1);
	for(auto v:inner)a[v]=b[v]=0;
	for(int i=0;i<n;i++)
	{
		if(vis[i])
		{
			a[i]=b[i]=0;
		}
	}
	b[rt]=1;
	if(query(a,b)==0)return;
	if(inner.size()==1)
	{
		ans(rt,inner.back());
		
		vector<int>d(n,0);
		vector<int>c(n,1);
		for(int i=0;i<n;i++)
		{
			if(vis[i]||i==inner.back())
			{
				c[i]=0;
			}
		}
		if(query(c,d)==0)
		{
			q.push(inner.back());
		}
		return ;
	} 
	int mid=inner.size()/2;
	vector<int>l,r;
	for(auto v:inner)
	{
		if(l.size()<mid)
		{
			l.push_back(v);
		}
		else 
		{
			r.push_back(v);
		}
	}
	dfs(l,rt);
	dfs(r,rt);
}
bool solve(int N,int M)
{
	n=N,m=M;
	for(int i=0;i<n;i++)
	{
		if(check0(i))
		{
			q.push(i);
		}
	}
	
	while(q.size())
	{
		int u=q.front();q.pop();
		vis[u]=1;
		vector<int>S;
		for(int i=0;i<n;i++)
		{
			if(!vis[i])S.push_back(i);
		}
		dfs(S,u);
	}
	
	for(int i=0;i<n;i++)
	{
		if(!vis[i])
		{
			return false;
		}
	}
	return true;
}
```
::::
