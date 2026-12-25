首先一眼顶针肯定是跑最短路的，于是我们按照它上下左右方向滑一次到的位置建边，这个显然是最优的。

然后最重要的一点就在于放了冰块对之后有什么影响。

手玩一下样例，我们发现其实就一个作用，滑过去在滑回来，$2$ 步到相邻的位置，其他方式到达相邻点最少也要花 $3$ 步。

然后跑一遍 dijkstra 就没了，时间复杂度高在建图上，$\mathcal{O}(R^3)$。时限 $3s$，可以通过。

```cpp
#include<bits/stdc++.h>
#define FastIO ios::sync_with_stdio(0);cin.tie(0);cout.tie(0)
#define int long long
#define I using
#define AK namespace
#define this_contest std
I AK this_contest;
const int maxn=1e6+10,maxm=3e3+10,mod=998244353,inf=1e18;
int t,n,m,s,px,py,qx,qy,u,v,w,arr[maxn],dis[maxn],vis[maxn];
char c[maxm][maxm];
vector<pair<int,int> >e[maxn];
struct node
{
	int id,dis;
	bool operator<(const node &x)const
	{
		return dis>x.dis;
	}
};
priority_queue<node>q;
int calc(int x,int y)
{
	return (x-1)*m+y;
}
void init()
{
	for(int i=2;i<n;i++)
	{
		for(int j=2;j<m;j++)
		{
			if(c[i][j]=='.')
			{
				int x=i,y=j;
				while(c[x-1][y]=='.')x--;
				e[calc(i,j)].push_back({calc(x,y),1});
				x=i,y=j;
				while(c[x+1][y]=='.')x++;
				e[calc(i,j)].push_back({calc(x,y),1});
				x=i,y=j;
				while(c[x][y-1]=='.')y--;
				e[calc(i,j)].push_back({calc(x,y),1});
				x=i,y=j;
				while(c[x][y+1]=='.')y++;
				e[calc(i,j)].push_back({calc(x,y),1});
			}
		}
	}
	for(int i=2;i<n;i++)
	{
	    for(int j=2;j<m;j++)
	    {
	    	if(c[i][j]=='.')
	    	{
	    		if(c[i-1][j]=='.')e[calc(i,j)].push_back({calc(i-1,j),2}); 
	    		if(c[i+1][j]=='.')e[calc(i,j)].push_back({calc(i+1,j),2}); 
	    		if(c[i][j-1]=='.')e[calc(i,j)].push_back({calc(i,j-1),2}); 
	    		if(c[i][j+1]=='.')e[calc(i,j)].push_back({calc(i,j+1),2}); 
			}
		}
	}
	return;
}
void dijkstra(int x,int y)
{
	for(int i=1;i<=max(n,m)*max(n,m);i++)dis[i]=inf;
	dis[calc(x,y)]=0;
	q.push({calc(x,y),0});
	while(!q.empty())
	{
	    auto cur=q.top();
		q.pop();
		int x=cur.id;
	    if(cur.dis>dis[x] or vis[x])continue;
        vis[x]=1;
		for(auto v:e[x])
		{
			if(dis[v.first]>dis[x]+v.second)
			{
				dis[v.first]=dis[x]+v.second;
				q.push({v.first,dis[v.first]});
			}
		}
	}
	return;
}
signed main()
{
	FastIO;
	cin>>n>>m;
    for(int i=1;i<=n;i++)for(int j=1;j<=m;j++)cin>>c[i][j];
    cin>>px>>py>>qx>>qy;
    init();
    dijkstra(px,py);
    if(dis[calc(qx,qy)]==inf)cout<<-1;
    else cout<<dis[calc(qx,qy)];
	return 0;
}
```
