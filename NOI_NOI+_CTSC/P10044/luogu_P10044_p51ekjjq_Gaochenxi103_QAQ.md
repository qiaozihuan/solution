## 做法
首先观察题目性质，保证是一个弱连通图，且 $m-n\le 1500$。已知的最小环计算复杂度 $O(m(n+m)\log n)$ 或 $O(n^3)$ 的。于是考虑是否可以删除一些不必要的点来缩小范围。

如果一个点不在最小环上，那么就可以把它和与它相连的边删去。所以有了我们第一个优化，删除所有入度或出度为 $0$ 的点。这里直接拓扑式的删除即可。

::::info[代码示例]
```cpp
//P 是正图 P_ 是反图
queue<int>q;
for(int i=1;i<=n;i++)if(!min(ind[i],ond[i]))q.push(i);
while(q.size())
{
    int i=q.front();
    q.pop();
    if(canc[i])continue;
    canc[i]=1;
    if(!ind[i])//不存在入度 
    {
        for(auto v:P[i])
        {
            ind[v]--;
            if(!ind[v])q.push(v);
        }
    }
    else//不存在入度
    {
        for(auto v:P_[i])
        {
            ond[v]--;
            if(!ond[v])q.push(v);
        }
    }
}
```
::::

如果一个点只有一条入度和一条出度。形如 $u\to x\to v$，那么可以将 $x$ 及其相连边删去。在 $u,v$ 之间连一条原先两条边权之和的边。不过这里要注意的是，如果这步操作形成了自环。那么就直接更新答案。

::::info[代码示例]
```cpp
memset(ond,0,sizeof ond);
memset(ind,0,sizeof ind);
for(auto i:g)
{
	int u=i.u,v=i.v,w=i.w;
	if(canc[u]||canc[v])continue;
	ond[u]++;
	ind[v]++;
	pre[v]={u,w};
	nxt[u]={v,w};
}
for(int i=1;i<=n;i++)
{
	if(canc[i])continue;
	if(ind[i]==1&&ond[i]==1)
	{
		if(pre[i].first==i)
		{
			ans=min(ans,pre[i].second);
		}
		else if(nxt[i].first==i)
		{
			ans=min(ans,nxt[i].second);
		}
		else if(pre[i].first==nxt[i].first) ans=min(ans,pre[i].second+nxt[i].second);

		canc[i]=1;
		int w=pre[i].second+nxt[i].second;
		g.push_back({pre[i].first,nxt[i].first,w});

		nxt[pre[i].first].first=nxt[i].first;
		nxt[pre[i].first].second=w;
		pre[nxt[i].first].first=pre[i].first;
		pre[nxt[i].first].second=w;
	}
}
}
```
::::

此时图上只存在度为 $3$ 即以上的点了。设现在有 $m'$ 条边 $n'$ 个点。那么就有 $2m'\ge 3n'$。而因为图弱连通，所以删除一个点也至少要删除一条边。所以 $m'-n'\le 1500$。解得 $n'\le 3000,m'\le 4500$。

于是在新图上跑 $O(m(n+m)\log n)$ 的最小环模版即可。即 $O(m)$ 的枚举每条边考虑从 $u\to v$，然后跑不考虑 $(u,v)$ 的 $v$ 到 $u$ 最短路即可。

## 代码
::::success[Accepted code]
```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
const int N=3e5+10;
const int inf=3e18;
struct S{
	int u,v,w;
};
int n,m,ind[N],ond[N];
pair<int,int> pre[N],nxt[N];
bool canc[N];
vector<S>g; 
vector<pair<int,int>>G[N]; 
int siz;
int mp[N];
int dis[N],vis[N];
int dij(int x,int y)
{
	for(int i=1;i<=siz;i++)dis[i]=inf,vis[i]=0;
	dis[y]=0;
	priority_queue<pair<int,int>, vector<pair<int,int>>, greater<pair<int,int>>> q;
	q.push({0,y});
	while(q.size())
	{
		int u=q.top().second;
		q.pop();
		if(vis[u])continue;
		vis[u]=1;
		for(auto v:G[u])
		{
			if(u==x&&v.first==y)continue;
			if(dis[v.first]>dis[u]+v.second)
			{
				dis[v.first]=dis[u]+v.second;
				q.push({dis[v.first],v.first});
			}
		}
	}
	return dis[x];
}
int ans=inf;
vector<int>P[N],P_[N];
void init()
{
	queue<int>q;
	for(int i=1;i<=n;i++)if(!min(ind[i],ond[i]))q.push(i);
	while(q.size())
	{
		int i=q.front();
		q.pop();
		if(canc[i])continue;
		canc[i]=1;
		if(!ind[i])//不存在入度 
		{
			for(auto v:P[i])
			{
				ind[v]--;
				if(!ind[v])q.push(v);
			}
		}
		else
		{
			for(auto v:P_[i])
			{
				ond[v]--;
				if(!ond[v])q.push(v);
			}
		}
	}
	memset(ond,0,sizeof ond);
	memset(ind,0,sizeof ind);
	for(auto i:g)
	{
		int u=i.u,v=i.v,w=i.w;
		if(canc[u]||canc[v])continue;
		ond[u]++;
		ind[v]++;
		pre[v]={u,w};
		nxt[u]={v,w};
	}
	for(int i=1;i<=n;i++)
	{
		if(canc[i])continue;
		if(ind[i]==1&&ond[i]==1)
		{
			
			if(pre[i].first==i)
			{
				ans=min(ans,pre[i].second);
			}
			else if(nxt[i].first==i)
			{
				ans=min(ans,nxt[i].second);
			}
			else if(pre[i].first==nxt[i].first) ans=min(ans,pre[i].second+nxt[i].second);

			canc[i]=1;
			int w=pre[i].second+nxt[i].second;
			g.push_back({pre[i].first,nxt[i].first,w});
			nxt[pre[i].first].first=nxt[i].first;
			nxt[pre[i].first].second=w;
			pre[nxt[i].first].first=pre[i].first;
			pre[nxt[i].first].second=w;
		}
	}
}
signed main()
{
    ios::sync_with_stdio(0);
    cin.tie(0);
    cout.tie(0);
	cin>>n>>m;
	for(int i=1;i<=m;i++)
	{
		int u,v,w;cin>>u>>v>>w;
		g.push_back({u,v,w});
		P[u].push_back(v);
		ond[u]++;
		P_[v].push_back(u);
		ind[v]++;
	}
	init();
	vector<S>f;
    assert(siz<=3000);
	for(auto t:g)
	{
		int u=t.u;
		int v=t.v;
		int w=t.w;
		if(canc[u]||canc[v])continue;
		if(u==v)
		{
			ans=min(ans,w);
			continue;
		}
		if(!mp[u])mp[u]=++siz;
		if(!mp[v])mp[v]=++siz;
		G[mp[u]].push_back({mp[v],w});
		f.push_back(t);
	}
    assert(f.size()<=4500);//边数超过 4500
	for(auto t:f)
	{
		ans=min(ans,t.w+dij(mp[t.u],mp[t.v]));
	}
	if(ans==inf)cout<<"-1\n";
	else cout<<ans<<"\n";
    return 0;
}
```
::::
