# Solution

双倍经验：[餐巾计划问题](https://www.luogu.com.cn/problem/P1251)

发现这个题求最小花费，而且限制（行动）贼多，自然想到用**费用流**解决。

一个一个地刻画条件：

- 每天可以购买新毛巾，花费为 $f$——从源点向每天连一条容量为 $\infty$，费用为 $f$ 的边。
- 第 $i$ 天需要 $n_i$ 条毛巾，没有花费——从第 $i$ 天向第汇点连一条容量为 $n_i$，费用为 $0$ 的边。
- 每天可以对毛巾消毒（坑点：第 $i$ 天去消毒，第 $i+a+1$ 天才能拿到），对于这个限制，我们发现不能直接把第 $i$ 和 $i+a+1$ 天相连，因为这样会导致流量不够。此时我们发现无论第 $i$ 天的毛巾是怎么来的，晚上总会剩下 $n_i$ 条毛巾，于是我们考虑**拆点**，将每天拆成两个点：早上和晚上（$i$ 和 $i+n$），把所有消毒的决策放在晚上的点进行。于是我们可以从 $i+n$ 向 $i+a+1$ 连一条容量为 $\infty$，费用为 $fa$ 的边，表示每天晚上可以对剩余的毛巾消毒，同时，每天晚上只会有 $n_i$ 条毛巾，所以从源点向每个表示晚上的点连一条容量为 $n_i$，费用为 $0$ 的边。对于 $B$ 类消毒的建图，与上述的 $A$ 类消毒的建图完全一致。
- 还有一点，对于用完剩下的毛巾，其实是可以留着以后再洗的，所以我们用容量为 $\infty$，费用为 $0$ 的边连接第 $i$ 个到第 $i+1$ 个晚上，表示第 $i$ 天的毛巾留着以后洗。

# Code

按照上述思路建图，然后跑最小费用最大流即可，给出一份 Dinic 实现。

```cpp
#include<bits/stdc++.h>
#define YUANSHEN ios_base::sync_with_stdio(0);
#define QIDONG cin.tie(0);
#define inf 1e14
#define endl '\n'
#define int long long 
using namespace std;
const int maxn=1e6+10;

int n,a,b,f,fa,fb,head[maxn],cur[maxn],dis[maxn],tot=1,s,t;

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
				if(!vis[v])vis[v]=true,q.push(v);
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
		int d=dfs(v,min(detel,edge[i].w));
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

signed main(){
	YUANSHEN QIDONG
	cin>>n>>a>>b>>f>>fa>>fb; s=2*n+1,t=s+1;
	for(int i=1;i<=n;i++){
		int need; cin>>need;
		add(s,i,inf,f); 
		add(s,i+n,need,0); 
		add(i,t,need,0);
	}
	for(int i=1;i<n;i++)add(i+n,i+1+n,inf,0);
	for(int i=1;i<=n;i++){
		if(i+a+1<=n)add(i+n,i+a+1,inf,fa);
		if(i+b+1<=n)add(i+n,i+b+1,inf,fb);
	}	
	solve();
	return 0;
} 
```
