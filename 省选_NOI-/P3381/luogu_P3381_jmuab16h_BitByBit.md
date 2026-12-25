最小费用最大流就是在最大流的基础上，每条边还有单位流量费用，流经一条边的费用就是流量乘那条边的单位费用，求在最大流的前提下总费用最小。这里使用一种 SSP（Successive Shortest Path）算法，就是贪心找单位费用最小的增广路进行增广。需要注意的是 SSP 只能在没有负环的图上使用。具体实现就是把 Edmonds-Karp 或 Dinic 的 BFS 找增广路换成最短路找单位费用最小的增广路。使用 SPFA 求最短路的 SSP 时间复杂度为 $\Theta(nmf)$，其中 $f$ 为最大流。基于 Dinic 的实现：
```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long
#define inf 0x3f3f3f3f
#define infll 0x3f3f3f3f3f3f3f3f
#define N 5010
#define M 100010
int n,m,s,t,tot=1;
ll maxflow,mincost;
int Head[N],Son[M],Next[M];
ll Cap[M],Cost[M];
deque<int>Q;
int Cur[N];
ll Dis[N];
bool Vis[N];
inline void add(int x,int y,int a,int b)
{
	Son[++tot]=y;
	Cap[tot]=a;
	Cost[tot]=b;
	Next[tot]=Head[x];
	Head[x]=tot;
}
bool spfa()//spfa求最短路
{
	memset(Dis,0x3f,sizeof(Dis));
	memset(Vis,0,sizeof(Vis));
	memcpy(Cur,Head,sizeof(Cur));
	Q.clear();
	Q.push_back(s);
	Dis[s]=0;
	Vis[s]=1;
	while(!Q.empty())
	{
		int x=Q.front();
		Q.pop_front();
		Vis[x]=0;
		for(int i=Head[x];i;i=Next[i])
		{
			int y=Son[i];
			if(Cap[i]&&Dis[y]>Dis[x]+Cost[i])
			{
				Dis[y]=Dis[x]+Cost[i];
				if(!Vis[y])
				{
					Q.push_back(y);
					Vis[y]=1;
				}
			}
		}
	}
	return Dis[t]^infll;
}
ll dfs(int x,ll flow)//dfs增广
{
	if(x==t)return flow;
	Vis[x]=1;
	ll res=0;
	for(int i=Cur[x];i&&flow;i=Next[i])
	{
		int y=Son[i];
		Cur[x]=i;
		if(!Vis[y]&&Cap[i]&&Dis[y]==Dis[x]+Cost[i])
		{
			ll k=dfs(y,min(flow,Cap[i]));
			if(!k)Dis[y]=infll;
			Cap[i]-=k;
			Cap[i^1]+=k;
			res+=k;
			flow-=k;
			mincost+=k*Cost[i];//直接在这里记录费用
		}
	}
	Vis[x]=0;
	return res;
}
void Dinic(void)//Dinic算法
{
	while(spfa())maxflow+=dfs(s,infll);
}
int main()
{
	ios::sync_with_stdio(0);
	cin.tie(0);
	cout.tie(0);
	cin>>n>>m>>s>>t;
	for(int i=1;i<=m;i++)
	{
		int x,y,a,b;
		cin>>x>>y>>a>>b;
		add(x,y,a,b);
		add(y,x,0,-b);
//这里反向边的容量为0，费用是负的。
	}
	Dinic();
	cout<<maxflow<<' '<<mincost;
	return 0;
}
```
