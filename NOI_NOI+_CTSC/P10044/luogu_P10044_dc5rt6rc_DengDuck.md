我的代码在洛谷和 QOJ 都跑到了第二快，码量最短的成绩，当然我的实现其实还是挺垃圾的，欢迎大家优化。

~~我调试了半天然后不知道改哪里就过了。~~

首先很多题解都提到如果入度为 $0$，出度为 $1$ 或者反之，是可以删点的，但是我们其实都知道只要入度或出度为 $0$ 就能删点，不用管另外一个，这样我们能删更多的点。

现在所有点的入度和出度都是正数，考虑 $m-n\leq 1500$，因此我们可以算出平均度数在 $n\geq 10^5$ 之后是很小的，所以应该有一车子的点入度和出度都为 $1$，这个显然可以缩点。

缩了之后可以证明 $n\leq 3000$，于是可以考虑枚举环的一个起点跑 $n$ 轮 Dijkstra，然后统计即可。

```cpp
#include<bits/stdc++.h>
#define LL long long
#define pb push_back
#define Edge pair<int,LL>
#define pLL pair<LL,int>
#define To first
#define W second
using namespace std;
const int N=3e5+5;
const LL Inf=1e18;
set<Edge>E[N],R[N];
LL D[N],Ans=Inf;
int n,m,Vis[N];
inline void Add(int x,int y,LL w){E[x].insert({y,w}),R[y].insert({x,w});}
inline void Del(int x,int y)
{
	E[x].erase(E[x].lower_bound({y,0}));
	R[y].erase(R[y].lower_bound({x,0}));
}
inline void Dij(int x)
{
	priority_queue<pLL,vector<pLL>,greater<pLL> >Q;
	Q.push({D[x]=0,x});
	vector<int>V;V.pb(x);
	while(!Q.empty())
	{
		int x=Q.top().W;Q.pop();
		if(Vis[x])continue;Vis[x]=1;
		for(Edge i:E[x])
		{
			if(D[x]+i.W<D[i.To]&&D[x]+i.W<Ans)
				Q.push({D[i.To]=D[x]+i.W,i.To}),V.pb(i.To);
		}
	}
	for(Edge i:R[x])Ans=min(Ans,D[i.To]+i.W);
	for(int i:V)D[i]=Inf,Vis[i]=0;
}
queue<int>Q;
int main()
{
	scanf("%d%d",&n,&m);
	for(int i=1,x,y,w;i<=m;i++)
	{
		scanf("%d%d%d",&x,&y,&w);
		if(x==y)Ans=min(Ans,w*1ll);
		else Add(x,y,w);
	}
	for(int i=1;i<=n;i++)Q.push(i);
	while(!Q.empty())
	{
		int x=Q.front();Q.pop();
		if(E[x].empty())
		{
			set<Edge>V=R[x];
			for(Edge i:V)Q.push(i.To),Del(i.To,x);
		}
		if(R[x].empty())
		{
			set<Edge>V=E[x];
			for(Edge i:V)Q.push(i.To),Del(x,i.To);
		}
		if(E[x].size()==1&&R[x].size()==1)
		{
			Edge A=*R[x].begin(),B=*E[x].begin();
			Del(A.To,x),Del(x,B.To);
			if(A.To==B.To)
			{
				Ans=min(Ans,A.W+B.W);
				Q.push(A.To);
				continue;
			}
			Add(A.To,B.To,A.W+B.W);
			Q.push(A.To);
		}
	}
	for(int i=1;i<=n;i++)
	{
		if(!E[i].empty())D[i]=Inf;
	}
	for(int i=1;i<=n;i++)
	{
		if(!E[i].empty())Dij(i);
	}
	if(Ans==Inf)puts("-1");
	else printf("%lld\n",Ans);
}
```
