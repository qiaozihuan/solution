我居然能自己想出来这题！

刚开始看到人傻掉了，什么区间加区间减，这么复杂网络流怎么玩。但是简化一下，把整个数组作个差分就可以由区间操作变成两个点操作了。

我们来研究一下一次操作是怎样的。在差分数组上，显然是一数加，一数减，那我们是不是就可以看成某个位置将一个 $1$ 转移到了另一边。那就可以之间这样建边，没转移一个 $1$ 就需要 $c$ 的花费。

我们来研究一下差分数组。如果要满足高度单调不降，发现差分数组中的每个数都需要大于等于 $0$。所以一开始如果有数小于 $0$，就要使用其他位置来填补，直到其等于 $0$。想起我们的最大权闭合子图，对于差分后小于 $0$ 的，将其与 $t$ 连边，边权就是其相反数，意味着需要补全这么多。如果大于 $0$，将 $s$ 与其连边，意味着可以提供那么多的 $1$。

然后就这样建图就可以了。

:::success[code]
```cpp line-numbers
#include <bits/stdc++.h>
using namespace std;
#define int long long
const int N=205;
struct node{int u,v,w,c;};
int n,m,h[N],s,t=N-4,u,v,w,c,dis[N],flag[N],ans,sum;
char opt;
bool vis[N];
vector<node> edges;
vector<int> e[N];
queue<int> q;
void add(int u,int v,int w,int c){
	edges.push_back({u,v,w,c});
	edges.push_back({v,u,0,-c});
	e[u].push_back(edges.size()-2);
	e[v].push_back(edges.size()-1);
}
bool SPFA(){
	memset(dis,0x3f,sizeof dis);
	q.push(s),dis[s]=0;
	while(!q.empty()){
		int u=q.front();q.pop();
		vis[u]=0;
		for(auto to:e[u]){
			int v=edges[to].v;
			if(edges[to].w&&dis[v]>dis[u]+edges[to].c){
				dis[v]=dis[u]+edges[to].c;
				if(!vis[v]) q.push(v),vis[v]=1;
			}
		}
	}
	return dis[t]<1e18;
}
int dfs(int u,int flow){
	if(u==t) return flow;
	int sum=0;
	vis[u]=1;
	for(int i = flag[u];i<e[u].size();i++){
		int v=edges[e[u][i]].v;
		flag[u]=i;
		if(!vis[v]&&dis[v]==dis[u]+edges[e[u][i]].c&&edges[e[u][i]].w){
			int tmp=dfs(v,min(flow,edges[e[u][i]].w));
			edges[e[u][i]].w-=tmp,edges[e[u][i]^1].w+=tmp,sum+=tmp,flow-=tmp,ans+=tmp*edges[e[u][i]].c;
			if(!flow) break;
		}
	}
	vis[u]=0;
	if(!sum) dis[u]=-1;
	return sum;
}
int dinic(){
	int ans=0;
	while(SPFA()){
		memset(flag,0,sizeof flag);
		ans+=dfs(s,1e18);
	}
	return ans;
}
signed main(){
	cin>>n>>m;
	for(int i = 1;i<=n;i++) cin>>h[i];
	add(s,n+1,1e9,0);
	for(int i = n;i>=1;i--) h[i]=h[i]-h[i-1];
	for(int i = 1;i<=n;i++)
		if(h[i]>0)
			add(s,i,h[i],0);
		else
			add(i,t,-h[i],0),sum-=h[i];
	while(m--){
		cin>>opt>>w>>c;
		if(opt=='+')
			for(int i = 1;i<=n-w+1;i++)
				add(i+w,i,1e9,c);
		else
			for(int i = 1;i<=n-w+1;i++)
				add(i,i+w,1e9,c);
	}
	if(dinic()!=sum) return cout<<-1,0;
	cout<<ans;
	return 0;
}
