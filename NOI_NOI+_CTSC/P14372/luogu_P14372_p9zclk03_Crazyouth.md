## 分析

我的代码在 loj 上过了，洛谷评测机太菜了 #50 一直被卡，破防了。

发现 $\sum Y\le 10^5$，考虑对大于等于特定阈值 $B$ 的 $Y$ 直接 $O(n)$ 暴力求，因为这样的询问数量不超过 $\frac {10^5} B$ 个，总复杂度是等同于 $O(\frac {qn} b)$ 的。暴力是相当于求到达一个点的最远点，建反图然后用 topo 跑 dp 就行了。

对于严格小于 $B$ 的 $Y$ 询问，考虑预处理每个点反图上距离最远的 $B$ 个点。具体地，每个点维护最远的 $B$ 个点，那么一个点的这 $B$ 个点，只能从它连出去的边的那些点的 $B$ 个转移过来。预处理是 $O(nB\log B)$ 的，询问是 $O(qB)$ 的。

两边复杂度合一起根号平衡一下发现 $B$ 理论上在 $\frac {nq}{17n+q}$ 附近应该最优，实测 $B$ 在 $[70,74]$ 是比较快的。

## AC Code
```cpp
#include <bits/stdc++.h>
using namespace std;
const int N=1e5+10;
int block;
basic_string<int> G[N],tp;
basic_string<pair<int,int>> st[N];
int vis[N],f[N],now[N],in[N],vis2[N],mxw[N];
void dfs(int u,int type)
{
	if(vis[u]) return;
	vis[u]=1;
	if(type)
	st[u].push_back({0,u}),tp.push_back(u),mxw[u]=0;
	for(auto v:G[u])
	{
		dfs(v,type);
		if(type)
		for(auto [w,x]:st[v])
		{
			if(!mxw[x])
			tp.push_back(x);
			mxw[x]=max(mxw[x],w+1);
		}
	}
	if(!type) return;
	for(auto x:tp) st[u].push_back({mxw[x],x}),mxw[x]=0;
	tp.clear();
	sort(st[u].begin(),st[u].end(),greater<pair<int,int>>());
	st[u].erase(unique(st[u].begin(),st[u].end()),st[u].end());
	if(st[u].size()>block) st[u].resize(block);
}
int main()
{
	ios::sync_with_stdio(0);
	cin.tie(0);
	int n,m,q;
	cin>>n>>m>>q;
	block=73;
	for(int i=1;i<=m;i++)
	{
		int u,v;
		cin>>u>>v;
		G[v].push_back(u);
	}
	for(int i=1;i<=n;i++) if(!vis[i]) dfs(i,1);
	memset(vis,0,sizeof vis);
	while(q--)
	{
		int t,y;
		cin>>t>>y;
		if(y<block)
		{
			for(int i=1;i<=y;i++) cin>>now[i],vis2[now[i]]=1;
			for(auto [w,u]:st[t]) if(!vis2[u])
			{
				cout<<w<<'\n';
				goto E;
			}
			cout<<-1<<'\n';
			E:;
			for(int i=1;i<=y;i++) vis2[now[i]]=0;
		}
		else
		{
			for(int i=1;i<=y;i++) cin>>now[i],vis2[now[i]]=1;
			int mx=-1;
			dfs(t,0);
			for(int i=1;i<=n;i++)
			{
				if(!vis[i]) continue;
				for(auto j:G[i]) if(vis[j]) in[j]++;
			}
			queue<int> q;
			for(int i=1;i<=n;i++) if(vis[i]&&!in[i]) q.push(i);
			while(q.size())
			{
				int u=q.front();
				q.pop();
				if(!vis2[u]) mx=max(mx,f[u]);
				for(auto v:G[u])
				{
					f[v]=max(f[v],f[u]+1);
					if(!--in[v]) q.push(v);
				}
			}
			cout<<mx<<'\n';
			for(int i=1;i<=y;i++) vis2[now[i]]=0;
			for(int i=1;i<=n;i++) if(vis[i]) f[i]=in[i]=vis[i]=0;
		}
	}
}
