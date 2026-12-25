[![](https://img.shields.io/badge/Luogu-P6768-blue?style=for-the-badge&logo=luogu)](https://www.luogu.com.cn/problem/P6768)

## Solution

是最少时间，考虑二分。如果 $u$ 到 $v$ 的最短路小于等于 $mid$，那奶牛一定可以在限定时间内从 $u$ 到 $v$，建一条边。接下来就是裸的网络流。将每个牛棚拆成两个点，源点连左部分，边权为田地上剩的牛。然后上面可以在 $mid$ 内到达的点对左连右，边权设为正无穷，也就是道路没有奶牛数量限制。最后是右部分连汇点，边权为雨棚的容量。在跑的时候判断最终的最大流是否等于总奶牛数即可。

Corner Case：题目有重边。连边时自己可以连自己（意思是留着不动）。

最短路部分可使用 Floyd 预处理实现。
:::success[code]
```cpp line-numbers
#include <bits/stdc++.h>
using namespace std;
#define int long long
struct node{int u,v,w;};
int n,m,u,v,w,a[205],b[205],dp[205][205],s,t=501,l,r=1e18,flag[505],d[505],ans=-1,sum;
vector<node> edges;
vector<int> e[505];
queue<int> q;
void add(int u,int v,int w){
	edges.push_back({u,v,w});
	edges.push_back({v,u,0});
	e[u].push_back(edges.size()-2);
	e[v].push_back(edges.size()-1);
}
bool bfs(){
	memset(d,0,sizeof d);
	while(!q.empty()) q.pop();
	q.push(s),d[s]=1;
	while(!q.empty()){
		int u=q.front();q.pop();
		for(auto to:e[u]){
			int v=edges[to].v;
			if(!d[v]&&edges[to].w){
				d[v]=d[u]+1;
				q.push(v);
				if(v==t) return 1;
			}
		}
	}
	return 0;
}
int dfs(int u,int flow){
	if(u==t) return flow;
	int sum=0;
	for(int i = flag[u];i<e[u].size();i++){
		flag[u]=i;
		int v=edges[e[u][i]].v;
		if(d[v]==d[u]+1&&edges[e[u][i]].w){
			int tmp=dfs(v,min(flow,edges[e[u][i]].w));
			flow-=tmp,sum+=tmp,edges[e[u][i]].w-=tmp,edges[e[u][i]^1].w+=tmp;
			if(!flow) break;
		}
	}
	if(!sum) d[u]=-1;
	return sum;
}
int dinic(){
	int ans=0;
	while(bfs()){
		memset(flag,0,sizeof flag);
		ans+=dfs(s,1e18);
	}
	return ans;
}
signed main(){
	cin>>n>>m;
	for(int i = 1;i<=n;i++)
		for(int j = 1;j<=n;j++)
			if(i!=j)
				dp[i][j]=2e18;
	for(int i = 1;i<=n;i++) cin>>a[i]>>b[i],sum+=a[i];
	for(int i = 1;i<=m;i++) cin>>u>>v>>w,dp[u][v]=dp[v][u]=min(dp[u][v],w);
	for(int k = 1;k<=n;k++)
		for(int i = 1;i<=n;i++)
			for(int j = 1;j<=n;j++)
				dp[i][j]=min(dp[i][j],dp[i][k]+dp[k][j]);
	while(l<=r){
		int mid=l+r>>1;
		for(int i = s;i<=t;i++) e[i].clear();
		edges.clear();
		for(int i = 1;i<=n;i++) add(s,i,a[i]),add(i+n,t,b[i]);
		for(int i = 1;i<=n;i++)
			for(int j = 1;j<=n;j++)
				if(dp[i][j]<=mid)
					add(i,j+n,1e10);
		if(dinic()==sum) r=mid-1,ans=mid;
		else l=mid+1;
	}
    cout<<ans;
	return 0;
}
