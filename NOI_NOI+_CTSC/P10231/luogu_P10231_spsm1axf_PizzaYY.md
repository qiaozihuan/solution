## 思路

提供一种较为好理解的方法。

根据题意，一个点 $x$ 合法的条件是 $d_i-dis(i,x)=0$，等同于 $\max(d_i-dis(i,x))=0$，且所有满足 $d_i\neq-1$ 的 $i$ 都可以取到这个最大值。

这一步转化的用处就是将题目变为了一个多源最长路模型。

具体的，每个点 $i$ 初始有一个点权 $d_i$，原图中的边对应一条边权为 $-1$ 的边。跑多源最长路得到的 $D_x$ 就是对应的 $\max(d_i-dis(i,x))$。

考虑怎么维护能取到这个最大值的点。容易发现，可以在跑最长路的同时 bitset 维护。

时间复杂度 $O(\frac{nm}{\omega})$，轻松通过。

## 代码 

注意特判所有的 $d_i=-1$ 的情况。

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N = 5e4+5;
int n,m,a[N];
vector<int> g[N]; 
bitset<N> s[N];
int dis[N];
bool vis[N];
signed main()
{
//	freopen(".in","r",stdin);
//	freopen(".out","w",stdout);
	ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
	cin>>n>>m;
	for(int i = 1,u,v;i<=m;i++)
		cin>>u>>v,g[u].push_back(v),g[v].push_back(u);
	bool fl = 1;
	for(int i = 1;i<=n;i++)
		cin>>dis[i],fl&=(dis[i]==-1);
	if(fl)
	{
		cout<<n<<'\n';
		for(int i = 1;i<=n;i++)
			cout<<i<<' ';
		cout<<'\n';
		return 0;
	}
	priority_queue<pair<int,int>> q;
	int tmp = 0;
	for(int i = 1;i<=n;i++)
	{
		q.push({dis[i],i});
		if(dis[i]!=-1) tmp++,s[i].set(i);
	}
	while(!q.empty())
	{
		int u = q.top().second;q.pop();
		if(vis[u]) continue;
		vis[u] = 1;
		for(auto v:g[u])
		{
			if(dis[u]-1>=dis[v])
			{
				if(dis[u]-1>dis[v]) s[v].reset();
				s[v]|=s[u];
				dis[v] = dis[u]-1;
				q.push({dis[v],v});
			}
		}
	}
	vector<int> ans;
	for(int i = 1;i<=n;i++)
		if(dis[i]==0&&s[i].count()==tmp) ans.push_back(i);
	cout<<ans.size()<<'\n';
	for(auto i:ans) cout<<i<<' '; 
	return 0;
}
```
