### 题意
有 $k$ 轮操作，每次给定一张无向图，拥有毛绒玩具的小朋友一定会向相邻的节点传递他的毛绒玩具，并且同一时刻一个人不能拥有超过 $1$ 个毛绒玩具，问初始时最多有多少人能拥有毛绒玩具。
### 分析
首先考虑只有一轮操作的情况。因为每个人只能拥有一个毛绒玩具，所以每个人只能接受一个毛绒玩具。把每个人拆成操作前的人和操作后的人，就形成一张二分图。题目求的就是二分图最大匹配。然后跑网络流就可以。  
当有 $k$ 轮时就建 $k$ 张二分图然后拼到一起，可以想象成昨天的人把一个毛绒玩具传给今天的同一个人。因此图看起来是这样的：
![](https://cdn.luogu.com.cn/upload/image_hosting/n1bu8919.png)
其中红色圈起来的是同一个人的两部分。因为每个人只能拥有一个毛绒玩具，所以昨天的人和今天的人之间建容量为 $1$ 的边，然后给定的无向图中相邻的两个点操作前和操作后的点之间建容量为 $1$ 的边。源点和第一次操作前的点连边，最后一次操作后的点和汇点连边，然后跑最大流就可以了。
### code
```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long
#define infll 0x3f3f3f3f3f3f3f3f
#define N 200010
#define M 1000010
int n,m,s,t,tot=1;
ll maxflow;
int Head[N],Son[M],Next[M];
ll Cap[M];
deque<int>Q;
int Cur[N];
ll Dis[N];
inline void add(int x,int y,ll z)
{
	Son[++tot]=y;
	Cap[tot]=z;
	Next[tot]=Head[x];
	Head[x]=tot;
}
bool bfs(void)
{
	memset(Dis,0x3f,sizeof(Dis));
	memcpy(Cur,Head,sizeof(Cur));
	Q.clear();
	Q.push_back(s);
	Dis[s]=0;
	while(!Q.empty())
	{
		int x=Q.front();
		Q.pop_front();
		for(int i=Head[x];i;i=Next[i])
		{
			int y=Son[i];
			if(Cap[i]>0&&Dis[y]==infll)
			{
				Q.push_back(y);
				Dis[y]=Dis[x]+1;
				if(y==t)return 1;
			}
		}
	}
	return 0;
}
ll dfs(int x,ll flow)
{
	if(x==t)return flow;
	ll res=0;
	for(int i=Cur[x];i&&flow;i=Next[i])
	{
		int y=Son[i];
		Cur[x]=i;
		if(Cap[i]>0&&Dis[y]==Dis[x]+1)
		{
			ll k=dfs(y,min(flow,Cap[i]));
			if(!k)Dis[y]=infll;
			Cap[i]-=k;
			Cap[i^1]+=k;
			res+=k;
			flow-=k;
		}
	}
	return res;
}
void Dinic(void)
{
	while(bfs())maxflow+=dfs(s,infll);
}
int main()
{
	ios::sync_with_stdio(0);
	cin.tie(0);
	cout.tie(0);
	int k;
	cin>>k>>n;
	s=n*(k+1<<1)+1;
	t=n*(k+1<<1)+2;//建超级源点和汇点
	for(int i=1;i<=n;i++)
	{
		add(s,i,1);
		add(i,s,0);
	}
	for(int i=1;i<=k;i++)
	{
		int p=((i<<1)-1)*n,q=(i<<1)*n;
		cin>>m;
		for(int j=1;j<=m;j++)
		{
			int x,y;
			cin>>x>>y;
			add(x+p,y+q,1);
			add(y+q,x+p,0);
		 	add(y+p,x+q,1);
			add(x+q,y+p,0);
//操作前和操作后建边
		}
	}
	for(int i=1;i<=k+1;i++)
	{
		int p=((i<<1)-2)*n,q=((i<<1)-1)*n;
		for(int j=1;j<=n;j++)
		{
			add(j+p,j+q,1);
			add(j+q,j+p,0);
		}//昨天的自己和今天的自己建边
	}
	int p=n*((k<<1)+1);
	for(int i=1;i<=n;i++)
	{
		add(i+p,t,1);
		add(t,i+p,0);
	}
	Dinic();
//这里我用Dinic算法求最大流
	cout<<maxflow;
	return 0;
}
```
