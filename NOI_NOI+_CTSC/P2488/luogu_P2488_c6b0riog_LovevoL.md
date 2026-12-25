# Solution

显然的费用流，来想怎么刻画限制和代价。

第 $i$ 类产品共需要 $C_i$ 件，这个很好处理，连一条从产品到汇点，容量为 $C_i$，费用为 $0$ 的边即可。

每个人可以做无数个其可以做的产品，但代价并不取决于每个人做某个工作的数量，而是取决于做的总数量，显然代价并不是在这里产生的，故我们从每个人向每个其可做的产品连一条容量为 $inf$，费用为 $0$ 的边。

同时每个做产品的上限是无穷大，故从源点向每个人连一条容量为 $inf$，费用为 $0$ 的边。

最困难的一点来了，如何刻画代价的产生？

别急，先观察数据：$0<W_{i,j}<W_{i,j+1}$，这告诉我们：若有流量到达一个岔路，左边的费用是 $W_{i,j}$，右边的费用是 $W_{i,j+1}$，一定是优先流满左边的边（费用低的边），再流右边的边（费用高的边）。发现这一点恰恰符合分段函数的定义：只有 $x$ 超过上一段的边界，才会进入下一段（此处为感性定义），类比一下只有费用低的边流满，才会流费用高的边，我们可以想到一个合理的建图方案：将表示第 $i$ 个人的点拆成出点和入点，把出入点之间的边拆成 $S_i+1$ 条边，第 $j$ 条边的容量为 $T_{i,j}-T_{i,j-1}$，表示分段函数中这段的横坐标长度；费用为 $W_{i,j}$，表示在该段函数，每多做一份工作会产生 $W_{i,j}$ 点代价。因为对于所有 $W_{i,j}$，总会有 $W_{i,j}<W_{i,j+1}$，所以当有流到达第 $i$ 个人的入点时，肯定会优先流满编号（即上文提到的 $j$）更小的边，恰好符合了题目“分段函数”的要求。

# Code

按以上方式建图，最后跑一遍最小费用最大流即可，此处给出一份 Dinic 实现。

```cpp
#include<bits/stdc++.h>
#define YUANSHEN ios_base::sync_with_stdio(0);
#define QIDONG cin.tie(0);
#define inf 1e14
#define endl '\n'
#define int long long 
using namespace std;
const int maxn=1e6+10;

int n,m,need[maxn],head[maxn],tot=1,cur[maxn],dis[maxn],s,t;

bool vis[maxn];

struct node{int to,nex,w,c;}edge[maxn];

void add(int u,int v,int w,int c){
	edge[++tot]={v,head[u],w,c};
	head[u]=tot;
	edge[++tot]={u,head[v],0,-c};
	head[v]=tot;
}

bool spfa(){
	for(int i=1;i<=t;i++)dis[i]=inf,cur[i]=head[i];
	queue<int> q;
	q.push(s);
	dis[s]=0;
	while(q.size()){
		int u=q.front(); q.pop(); vis[u]=false; 
		for(int i=head[u];i;i=edge[i].nex){
			int v=edge[i].to;
			if(dis[v]>dis[u]+edge[i].c && edge[i].w){
				dis[v]=dis[u]+edge[i].c;
				if(!vis[v])q.push(v),vis[v]=true;
			}
		}
	}
	return dis[t]!=inf;
}

int dfs(int u,int minn){
	if(u==t)return minn;
	int detel=minn;
	vis[u]=true;
	for(int &i=cur[u];i;i=edge[i].nex){
		int v=edge[i].to;
		if(vis[v] || !edge[i].w || dis[v]!=dis[u]+edge[i].c)continue;
		int d=dfs(v,min(edge[i].w,detel));
		detel-=d;
		edge[i].w-=d; edge[i^1].w+=d;
		if(!detel)break;
	}
	vis[u]=false;
	return minn-detel;
}

void solve(){
	int cost=0;
	while(spfa())cost+=dis[t]*dfs(s,inf);
	cout<<cost;
}

int W[10],T[10];


signed main(){
	YUANSHEN QIDONG
	cin>>m>>n;
	s=2*m+n+1,t=s+1;
	for(int i=1;i<=n;i++){int c;cin>>c;add(i+2*m,t,c,0);}
	for(int i=1;i<=m;i++){
		for(int j=1;j<=n;j++){int v;cin>>v;if(v)add(i+m,j+2*m,inf,0);}
		add(s,i,inf,0);
	}
	 
	for(int i=1;i<=m;i++){
		int cnt; cin>>cnt; 
		T[0]=0; T[cnt+1]=inf;
		for(int j=1;j<=cnt;j++)cin>>T[j];
		for(int j=1;j<=cnt+1;j++)cin>>W[j];
		for(int j=1;j<=cnt+1;j++)add(i,i+m,T[j]-T[j-1],W[j]); 
	}
	solve();
	return 0;
} 
```

注：其实也不用拆点，直接把拆好的边放在源点到每个人之间也行，实际的思路是一致的。
