[**原题链接**](https://www.luogu.com.cn/problem/P6880)

------------
## 思路

这里给出一个比其他题解更强的结论：我们需要暴力重跑最短路的边只有 $1$ 到 $n$ 和 $n$ 到 $1$ 最短路上的必经边。

首先说明一点，用暴力松弛的方式实现的 Dijkstra 有 $O(n^2)$ 的时间复杂度，在稠密图上更优。以下记 $dis_{u,v}$ 表示原图上从 $u$ 到 $v$ 的最短路长度。

一个直接的想法是，枚举 $m$ 条边，每次都跑 Dijkstra，时间复杂度 $O(n^2 m)$。注意到很多边并不会使答案更优，尝试减小这个枚举上界。

具体地，若边 $(u,v,c,d)$ 既不是 $1$ 到 $n$ 最短路上的必经边，也不是 $n$ 到 $1$ 最短路上的必经边，那反向之后不会破坏原先的最短路，这是因为存在不覆盖这条边的最短路径，于是直接对原最短路与强制经过这条边的最短路取 $\min$，即 $\min \{ dis_{1,n},dis_{1,v} + c + dis_{u,n} \} + \min \{ dis_{n,1},dis_{n,v} + c + dis_{u,1} \} +d$。

现在考虑最短路上的必经边。

注意到图上从一点到另一点的最短路的必经边集合是所有最短路径的交，而最短路径必然不会经过重复点，因此边数是 $O(n)$ 的，那么必经边的数目也是 $O(n)$ 的，所以暴力重跑最短路即可，这部分的复杂度为 $O(n^3)$。至于找必经边，在做以 $1$ 和 $n$ 为起点的 Dijkstra 时，在成功松弛的点上记录一下前驱边，这些边一定包含了所有必经边（可惜的是，尽管我给出了一个更强的结论，但这并不能优化复杂度，为了代码实现方便，还是把所有前驱边都处理了）。

时间复杂度 $O(n^3+m)$。

------------
## 代码

```cpp
#include<bits/stdc++.h>
#define ll long long
#define ull unsigned long long
#define db double
#define gc getchar
#define pc putchar
#define fs first
#define sc second
#define pii pair<int,int>
#define pli pair<ll,int>
#define pll pair<ll,ll>
#define lowbit(x) (x&(-x))
using namespace std;

ll read()
{
	ll x=0,f=1;
	char ch=gc();
	while(ch<'0'||ch>'9')
	{
		if(ch=='-')f=-1;
		ch=gc();
	}
	while(ch>='0'&&ch<='9')
		x=x*10+(ch^48),ch=gc();
	return x*f;
}
void print(ll x)
{
	if(x<0)pc('-'),x=-x;
	if(x>9)print(x/10);
	pc(x%10+48);
}

const int N=205,M=1e5+5;
const ll INF=1e18;
int n,m,vis[N],ok[M],key[N],col[M];
ll dis[N][N];
struct Edge{
	int u,v,w1,w2;
}E[M];
struct edge{
	int v,w,id;
};
vector<edge>e[N];

void Dijkstra(int s,int op)
{
	for(int i=1;i<=n;i++)
		dis[s][i]=INF,vis[i]=0;
	dis[s][s]=0;
	
	for(int i=1;i<=n;i++)
	{
		int u=0;
		ll mind=INF;
		
		for(int v=1;v<=n;v++)
			if(!vis[v]&&dis[s][v]<mind)
				mind=dis[s][v],u=v;
		
		if(!u)break;
		vis[u]=1;
		
		for(int j=0;j<e[u].size();j++)
		{
			int v=e[u][j].v,w=e[u][j].w,id=e[u][j].id;
			if(!ok[id])continue;
			if(dis[s][u]+w<dis[s][v])
			{
				dis[s][v]=dis[s][u]+w;
				if(!op)key[v]=id;
			}
		}
	}
	
	if(!op)
		for(int i=1;i<=n;i++)
			col[key[i]]=1;
}

int main()
{
//	freopen(".in","r",stdin);
//	freopen(".out","w",stdout);
	
	n=read(),m=read();
	
	for(int i=1;i<=m;i++)
	{
		int u=read(),v=read(),c=read(),d=read();
		e[u].push_back({v,c,i<<1});
		e[v].push_back({u,c,i<<1|1});
		E[i]={u,v,c,d};
		ok[i<<1]=1;
	}
	
	Dijkstra(1,0),Dijkstra(n,0);
	for(int i=2;i<n;i++)
		Dijkstra(i,1);
	
	ll ans=min(INF,dis[1][n]+dis[n][1]);
	
	for(int i=1;i<=m;i++)
	{
		if(col[i<<1])continue;
		
		int u=E[i].u,v=E[i].v,w1=E[i].w1,w2=E[i].w2;
		
		ll D1=min(dis[1][n],dis[1][v]+w1+dis[u][n]),
		D2=min(dis[n][1],dis[n][v]+w1+dis[u][1]);
		
		ans=min(ans,D1+D2+w2);
	}
	
	for(int i=1;i<=m;i++)
	{
		if(!col[i<<1])continue;
		
		ok[i<<1]=0,ok[i<<1|1]=1;
		
		Dijkstra(1,1),Dijkstra(n,1);
		ans=min(ans,dis[1][n]+dis[n][1]+E[i].w2);
		
		ok[i<<1]=1,ok[i<<1|1]=0;
	}
	
	if(ans<INF)print(ans);
	else print(-1);
	
	return 0;
}
```
