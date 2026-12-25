# 网络流 最小割

## 思路
拿到题目，先观察，会发现是让我们求出最少要割掉的点的数量。

很容易想到是网络流算法求最小割，dinic 即可。

## 建图
然后开始思考建图。

首先，因为要割去的是点，所以需要运用 __点转边__ 的技巧。

具体地，将一个节点 $x$ 拆成两个节点 $x$ 和 $x+n$，并从 $x+n$ 向 $x$ 连边。

对于一条原图中的有向边 $(x,y)$，我们从 $x$ 向 $y+n$ 连一条边权为原边权的边。

这样一来，只要 $x+n$ 向 $x$ 连的边容量被用尽，从原图中 $x$ 出去的边就再也不能被流过，相当于割去了这个点。

在本题中，由于割掉每个点的贡献都是 $1$,所以从 $x+n$ 向 $x$ 连边边权应当为 $1$。

但要注意一个坑点，题目描述中说打来求救电话的农场 __没有被摧毁__ ，所以对于这些点，连的边权应该改为 $+\infty$，具有防止割掉的意义。

然后对原图中的边 $(x,y)$，由于是无向图，所以应从 $x$ 向 $y+n$ 和 $y$ 向 $x+n$ 都连边，边权也为 $+\infty$，因为割断的是点而不是边。

源点即为题中所给的 $1$ 号点，而由于没有一个汇点，我们应新建一个汇点 $t$，由所有求救的点向 $t$ 连边权为 $+\infty$ 的一条边。

这样一来，当网络流正常结束时，没有一个点能到达 $t$，相当于 $1$ 号点不能到达所有求救的点。

注意不要将 $t$ 和其他点的编号冲突，例如我一开始将其设为 $n+1$，只有 $33$ 分。

## 代码
以下为代码参考。
```cpp
#include <bits/stdc++.h>
using namespace std;
typedef long long ll;
const int N=6e3+5,M=5e4+5;
const ll inf=1e18;
int n,m,p,s,t,x,y,head[N],now[N],to[M<<1],ne[M<<1],d[N],tot=1;
ll z,w[M<<1],ans;
bool rep[N];
void add(int a,int b,ll c)
{
	tot++;
	ne[tot]=head[a],head[a]=tot,to[tot]=b,w[tot]=c;
}
bool bfs()
{
	queue<int> q;
	memset(d,0,sizeof(d));
	d[s]=1;
	now[s]=head[s];
	q.push(s);
	while (!q.empty())
	{
		int k=q.front();
		q.pop();
		if (k==t)return 1;
		for (int i=head[k];i;i=ne[i])
		{
			if (d[to[i]] || !w[i])continue;
			now[to[i]]=head[to[i]],d[to[i]]=d[k]+1;
			q.push(to[i]); 
		}
	}
	return 0;
}
ll dinic(int k,ll flow)
{
	if (k==t)return flow;
	ll ret=0;
	for (int i=now[k];i && flow>0;i=ne[i])
	{
		now[k]=i;
		if (!w[i] || d[to[i]]!=d[k]+1)continue;
		ll get=dinic(to[i],min(flow,w[i]));
		if (!get)d[to[i]]=0;
		flow-=get,ret+=get;
		w[i]-=get,w[i^1]+=get;
	}
	return ret;
}
int main()
{
	scanf("%d%d%d",&n,&m,&p);
	s=1,t=2*n+1;
	while (m--)
	{
		scanf("%d%d",&x,&y);
		add(x,y+n,inf),add(y+n,x,0),add(y,x+n,inf),add(x+n,y,0);
	}
	while (p--)
	{
		scanf("%d",&x),rep[x]=1;
	}
	for (int i=1;i<=n;i++)
	{
		if (rep[i])add(i+n,i,inf),add(i,i+n,0),add(i,t,inf),add(t,i,0);
		else add(i+n,i,1),add(i,i+n,0);
	}
	while (bfs())
	{
		ans+=dinic(s,inf);
	}
	printf("%lld",ans);
	return 0;
}
```
