upd：切比雪夫距离写成曼哈顿距离了，感谢巨佬 @zhlzt 指出

最大流等于最小割，平面图最小割等于对偶图最短路。

然后发现两个矩形直接能流过去的流量等于他们的切比雪夫距离。所以 $\Theta(n^2)$ 建图，把两岸看成两个矩形，跑东岸到西岸的最短路就好了。
```
#include<bits/stdc++.h>
using namespace std;
#define ll long long
#define uint unsigned int
#define ull unsigned long long
#define lll __int128
#define db double
#define ld long double
#define fi first
#define se second
#define endl '\n'
#define ainline inline __attribute__((always_inline))
#define inf 0x3f3f3f3f
#define ninf 0xcfcfcfcf
#define infll 0x3f3f3f3f3f3f3f3f
#define ninfll 0xcfcfcfcfcfcfcfcf
#define start_mtest\
	int tcnt;\
	cin>>tcnt;\
	for(int tcase=1;tcase<=tcnt;tcase++)[&]\
	{
#define end_mtest\
	}();
constexpr int N=1010;
int n,s,t,r,c;
vector<pair<int,ll>>G[N];
namespace sssp
{
	bool Vis[N];
	ll Dis[N];
	priority_queue<pair<ll,int>,vector<pair<ll,int>>,greater<pair<ll,int>>>PQ;
	void Dijkstra()
	{
		PQ=priority_queue<pair<ll,int>,vector<pair<ll,int>>,greater<pair<ll,int>>>();
		memset(Vis,0,sizeof(Vis));
		memset(Dis,0x3f,sizeof(Dis));
		Dis[s]=0;
		PQ.push({0,s});
		while(!PQ.empty())
		{
			auto[dis,x]=PQ.top();
			PQ.pop();
			if(Vis[x])continue;
			Vis[x]=1;
			for(auto[y,z]:G[x])
			{
				if(Dis[y]<=dis+z)continue;
				Dis[y]=dis+z;
				PQ.push({dis+z,y});
			}
		}
	}
}
using namespace sssp;
struct rect
{
	int x1,y1,x2,y2;
	void adjust()
	{
		if(x1>x2)swap(x1,x2);
		if(y1>y2)swap(y1,y2);
	}
	friend ll dis(const rect &a,const rect &b)
	{
		int dx=0,dy=0;
		if(a.x2<b.x1)dx=b.x1-a.x2;
		else if(b.x2<a.x1)dx=a.x1-b.x2;
		if(a.y2<b.y1)dy=b.y1-a.y2;
		else if(b.y2<a.y1)dy=a.y1-b.y2;
		return max(dx,dy);
	}
};
rect A[N];
int main()
{
//	freopen("flow/flow20.in","r",stdin);
//	freopen("flow/flow20.out","w",stdout);
	ios::sync_with_stdio(0);
	cin.tie(0);
	cout.tie(0);
	start_mtest
	cin>>r>>c>>n;
	for(int i=1;i<=n+2;i++)G[i].clear();
	for(int i=1;i<=n;i++)
	{
		cin>>A[i].x1>>A[i].y1>>A[i].x2>>A[i].y2;
		A[i].x2++;A[i].y2++;
		A[i].adjust();
	}
	s=n+1;t=s+1;
	for(int i=1;i<=n;i++)
		for(int j=1;j<=n;j++)
			if(i!=j)
			{
				ll x=dis(A[i],A[j]);
				G[i].push_back({j,x});
			}
	ll x=dis((rect){0,0,0,c},(rect){r,0,r,c});
	G[s].push_back({t,x});
	for(int i=1;i<=n;i++)
	{
		ll x=dis((rect){0,0,0,c},A[i]);
		ll y=dis((rect){r,0,r,c},A[i]);
		G[s].push_back({i,x});
		G[i].push_back({t,y});
	}
	Dijkstra();
	cout<<Dis[t]<<endl;
	end_mtest
	return 0;
}
```
