首先，问题可以转换为最短路径问题和最大流问题的结合。每个田地的牛数和雨棚的容量决定了牛的转移难度，而田地之间的路径和通过时间决定了牛可以在多短的时间内到达其他田地。在给定的时间限制下，我们要判断是否能够将所有牛分配到合适的雨棚中。

第一步是利用 Floyd 求解每两个田地之间的最短路径，接下来，我们要使用二分法来猜测最小的时间。在每次二分过程中，我们猜测一个时间值，判断在该时间范围内是否可以完成所有牛的转移。

为了实现这一点，我们需要将问题转化为最大流模型来进行判断。最大流模型的构建过程如下：每块田地上的牛可以看作源点，雨棚可以看作汇点，连接源点和汇点的边表示田地上的牛和雨棚的容量限制。在二分的时间范围内，若两块田地之间的最短路径小于或等于当前猜测的时间，我们就在图中为它们建立一条容量为无穷的边，表示牛可以在这个时间内从一块田地移动到另一块田地的雨棚。

当所有田地和雨棚都连接好后，我们使用最大流来检查当前流量是否等于田地上牛的总数。如果流量达到牛的总数，说明在当前时间内可以完成牛的转移，否则需要继续调整时间范围进行二分。

如果没有找到合适的时间范围，说明无法将牛们在规定的时间内转移到雨棚中，输出`-1`。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
const int N = 5418;
int n,m;

namespace flow
{
	int s,t;
	vector<int> a[4*N];
	struct node
	{
		int t, w, extra;
	} edge[N*100];
	int cnt=1;
	int dis[4*N];
	int ans;
	int ansedge;
	int toed[N*100];
	int to[N*100];
	bool bfs()
	{
		queue<int> q;
		bitset<N> v;
		int tmp;
		v.reset();
		q.push(s);
		v[s] = 1;
		dis[s] = 1 << 30;
		while(!q.empty())
		{
			tmp = q.front();
			// cout << tmp << '\n';
			q.pop();
			for (int i = 0; i < a[tmp].size();i++)
			{
				if (v[edge[a[tmp][i]].t] || edge[a[tmp][i]].extra == 0)
					continue;
				// cout << tmp << ' ' << edge[a[tmp][i]].t << ' ' << edge[a[tmp][i]].extra << '\n';
				v[edge[a[tmp][i]].t] = 1;
				dis[edge[a[tmp][i]].t] = min(dis[tmp], edge[a[tmp][i]].extra);
				toed[edge[a[tmp][i]].t] = tmp;
				to[edge[a[tmp][i]].t] = a[tmp][i];
				if (edge[a[tmp][i]].t == t)
					return 1;
				q.push(edge[a[tmp][i]].t);
			}
		}
		return 0;
	}
	void work()
	{
		int tmp, ex, ed;
		while (bfs())
		{
			tmp = t, ex = dis[t];
			// cout << ans << ' ' << ex << '\n';
			while (1)
			{
				ed = to[tmp];
				tmp = toed[tmp];
				edge[ed].extra -= ex;
				edge[ed ^ 1].extra += ex;
				if(tmp==s)
					break;
			}
			ans += ex;
		}
	}
	void clear()
	{
		for(int i=1;i<=n*3+1;i++)
		{
			a[i].clear();
			dis[i]=0;
		}
		ansedge=0;
		cnt=1;
		ans=0;
	}
	void add(int x,int y,int z)
	{
		// cout<<x<<' '<<y<<' '<<z<<'\n';
		edge[++cnt] = {y, z, z};
		a[x].push_back(cnt);
		edge[++cnt] = {x, z, 0};
		a[y].push_back(cnt);
		// cout<<"ok";
	}
}
namespace mindist
{
	struct edge
	{
		int t,w;
	};
	vector<edge> a[N];
	struct node
	{
		int x,dis;
	};
	int dist[N];
	bool operator<(node x,node y)
	{
		return x.dis>y.dis;
	}
	priority_queue<node> q;
	void add(int x)
	{
		for(auto i:a[x])
		{
			if(dist[i.t]>dist[x]+i.w)
			{
				dist[i.t]=dist[x]+i.w;
				q.push({i.t,dist[i.t]});
			}
		}
	}
	void add(int x,int y,int w)
	{
		a[x].push_back({y,w});
	}
	void work(vector<int> ss,vector<int> ww)
	{
		memset(dist,0x3f,sizeof dist);
		for(int i=0;i<(int)ss.size();i++)
		{
			dist[ss[i]]=ww[i];
			q.push({ss[i],dist[ss[i]]});
		}
		int x,y;
		while(!q.empty())
		{
			x=q.top().x,y=q.top().dis;
			q.pop();
			if(dist[x]==y)add(x);
		}
	}
}int mew[N],lim[N];
int d[N][N];
int sum;
bool check(int x)
{
	flow::clear();
	for(int i=1;i<=n;i++)
	{
		for(int j=1;j<=n;j++)
		{
			if(d[i][j]<=x)
			{
				flow::add(i+n,j+1+2*n,10000);
			}
		}
	}
	flow::s=1,flow::t=5*n;
	for(int i=1;i<=n;i++)
	{
		flow::add(flow::s,i+n,mew[i]);
		flow::add(i+1+2*n,flow::t,lim[i]);
	}
	flow::work();
	// cout<<x<<' '<<flow::ans<<' '<<sum<<'\n';
	return flow::ans==sum;
}
signed main()
{
	cin>>n>>m;
	for(int i=1;i<=n;i++)
	{
		cin>>mew[i]>>lim[i];
		sum+=mew[i];
	}
	int x,y,z;
	for(int i=1;i<=n;i++)
	{
		for(int j=1;j<=n;j++)
		{
			d[i][j]=1e18+1;
		}
	}
	for(int i=1;i<=n;i++)d[i][i]=0;
	for(int i=1;i<=m;i++)
	{
		cin>>x>>y>>z;
		d[x][y]=d[y][x]=min(d[x][y],z);
	}
	for(int mid=1;mid<=n;mid++)
	{
		for(int j=1;j<=n;j++)
		{
			for(int i=1;i<=n;i++)
			{
				d[i][j]=min(d[i][j],d[i][mid]+d[mid][j]);
			}
		}
	}
	for(int j=1;j<=n;j++)
	{
		for(int i=1;i<=n;i++)
		{
			for(int mid=1;mid<=n;mid++)
			{
				d[i][j]=min(d[i][j],d[i][mid]+d[mid][j]);
			}
		}
	}
	// for(int i=1;i<=n;i++)
	// {
	// 	for(int j=1;j<=n;j++)
	// 	{
	// 		cout<<i<<' '<<j<<' '<<d[i][j]<<'\n';
	// 	}
	// }
	// cout<<d[1][n]<<'\n';
	int l=0,r=1e17,mid,ans=998244353;
	while(l<=r)
	{
		mid=(l+r)>>1;
		if(check(mid))
		{
			ans=mid;
			r=mid-1;
		}
		else
		{
			l=mid+1;
		}
	}
	if(ans!=998244353)cout<<ans;
	else cout<<-1;
}
```
