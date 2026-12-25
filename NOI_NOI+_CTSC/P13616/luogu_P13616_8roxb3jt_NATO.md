可能是你知道平面图的神秘性质你就会了。。。

显然这种枚举团状物肯定是有性质才能做的，你猜它这个团去掉一些边状物的子图节点数应该很小。

有个结论是一个有 $n$ 个点的平面图至多只有 $3n-6$ 条边，证明可以参考 OI Wiki，这里不展开。

那么考虑 $6$ 个点的平面图只有 $12$ 条边，而要求 $15$ 条边，就会有 $-3^2\times 10^6$ 的贡献，而删掉一个点最多减去 $5\times 10^6$ 的边权，但是选择一个至少缺一条边的点删掉可以避免 $-(3^2-2^2)\times 10^6$ 的贡献，故你选的子图至多只有 $5$ 个点。

同样由于至多 $3n-6$ 条边，根据鸽巢原理，你知道一个平面图必然有一个点度数 $\le 5$，故你每次拉最小度数的点枚举包含它的团，删掉它继续做就能枚举所有 $\le 5$ 的团了。

而非团的情况你分析下你最多删多少条边，发现是 $1$ 条，因为如果是两条边，你还是删至少缺一条边的点，可以避免 $-(2^2-1^1)\times 10^6$ 的贡献，最多减掉 $3\times 10^6$ 的边权，所以超过一条边的缺失是不优的。

那么你的图形态是一个团加上一个点向团内除开一个点外的剩余点连边，你发现团内那些剩余点和另外两个点都能组成一个团，枚举团时枚举剩余点集合，对每个剩余点集合找到加入一个点的团边权最大值和次大值，选择这两个点作为另外的两个点即可。

时间复杂度 $O(2^5 n+n\log n)$，反正就是乱实现下就行。

```cpp
#include<bits/stdc++.h>
#define ll int
using namespace std;
ll n,m;
struct ed
{
	ll v,w,next;
}edge[600005];
ll head[100005],cnt;
ll d[100005];
void add(ll u,ll v,ll w)
{
	edge[++cnt].v=v;edge[cnt].w=w;edge[cnt].next=head[u];head[u]=cnt;
	edge[++cnt].v=u;edge[cnt].w=w;edge[cnt].next=head[v];head[v]=cnt;
	++d[u];
	++d[v];
}
struct xp
{
	ll u,d;
	bool operator<(const xp&b)const
	{
		return	(d^b.d)?d<b.d:u<b.u;
	}
};
set<xp>s;
bool vis[100005];
vector<ll>a;
ll e[6][6],es[6];
ll res;
map<vector<ll>,pair<ll,ll>>maxn;
vector<pair<vector<ll>,ll>>tu[100005];
void dfs(ll now,ll s)
{
	if(now==a.size())
	{
		for(ll i=0;i<now;++i)
			if((s>>i)&1)
				if(__builtin_popcount(s&es[i])!=__builtin_popcount(s)-1)
				return;
		ll sum=0;
		for(ll i=0;i<now;++i)
			if((s>>i)&1)
				for(ll j=i+1;j<now;++j)
					if((s>>j)&1)
					sum+=e[i][j];
		res=max(res,sum);
		for(ll u=s;u;u=(u-1)&s)
		{
			if(__builtin_popcount(u)!=__builtin_popcount(s)-1)continue;
			vector<ll>p;
			ll id;
			for(ll i=0;i<now;++i)
				if((u>>i)&1)
				p.emplace_back(a[i]);
				else if((s>>i)&1)
				id=i;
			ll ss=0;
			for(ll i=0;i<now;++i)
				if((u>>i)&1)
				ss+=e[id][i];
			sort(p.begin(),p.end());
			if(maxn[p].first<sum)maxn[p]=make_pair(sum,a[id]);
			tu[a[id]].emplace_back(make_pair(p,ss));
		}
		return;	
	}
	dfs(now+1,s);
	dfs(now+1,s|(1<<now));
}
unordered_map<ll,ll>ew[100005];
int main()
{
	ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);
	cin>>n>>m;
	ll x,y;
	for(ll i=1;i<=n;++i)cin>>x>>y;
	ll u,v,w;
	for(ll i=1;i<=m;++i)cin>>u>>v>>w,add(u,v,w),ew[u][v]=ew[v][u]=w;
	for(ll i=1;i<=n;++i)s.insert((xp){i,d[i]});
	while(!s.empty())
	{
		auto it=*s.begin();s.erase(s.begin());
		ll now=it.u;
		vis[now]=1;
		a.clear();
		a.emplace_back(now);
		for(ll i=head[now];i;i=edge[i].next)
		{
			ll v=edge[i].v;
			if(vis[v])continue;
			a.emplace_back(v);
			s.erase(s.find((xp){v,d[v]}));
			s.insert((xp){v,--d[v]});
		}
		memset(e,0,sizeof(e));
		memset(es,0,sizeof(es));
		for(ll i=0;i<a.size();++i)
			for(ll j=i+1;j<a.size();++j)
				if(ew[a[i]].count(a[j]))
				e[i][j]=e[j][i]=ew[a[i]][a[j]],es[i]|=(1<<j),es[j]|=(1<<i);
		dfs(1,1);
	}
	for(ll i=1;i<=n;++i)
		for(auto it:tu[i])
		if(i!=maxn[it.first].second)
		res=max(res,maxn[it.first].first+it.second-1000000);
	cout<<res;
}
```
