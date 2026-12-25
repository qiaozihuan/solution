## 题目大意
我们需要将 $N$ 个城市划分为 $A$、$B$ 两个国家，其中：
- 1 号城市必须属于 $A$ 国。
- $N$ 号城市必须属于 $B$ 国。
- 其他城市可以自由选择归属。
- 每个城市和每条道路都有对应的得分/扣分规则。

目标是找到一种划分方式，使得总评分最大化。

## 思路
[此处观赏体验更佳](https://blog.csdn.net/2503_92296128/article/details/155981004)

由于题意把整张图分成了两个部分，所以自然就可以想到最小割，也就可以转化成最大流问题。

但是对于某些节点，如果在 $A$ 中会损失 $VB_i$ ；而如果在 $B$ 中则会损失 $VA_i$ 。

所以我们对每个城市都建一条边连接到 $S$ 。

对于样例建出来的图（只有城市和 $S$）就是这样：
![](https://cdn.luogu.com.cn/upload/image_hosting/9px5ebzp.png)

同理，建所有城市到 $T$ 的边。

对于某些边，如果全在 $A$ 中会获得 $EA_i$ 的得分；而如果全在 $B$ 中会获得 $EB_i$ 的得分。

显然，我们没法直接通过连边来解决，所以我们需要两个辅助节点，我们这里称两个辅助节点分别为 $e1_i$，$e2_i$ 。

我们首先建 $S$ 到 $e1_i$ 的边，容量为 $EA_i$，然后建 $e1_i$ 分别到 $u$ 和 $v$ 的边，容量为无穷大。也就是如果 $u$ 和 $v$ 不全在 $A$ 中，那么将损失 $EA_i$。

同理，然后建 $T$ 到 $e2_i$ 的边，容量为 $EB_i$，然后建 $e2_i$ 分别到 $u$ 和 $v$ 的边，容量为无穷大。也就是如果 $u$ 和 $v$ 不全在 $B$ 中，那么将损失 $EB_i$。

最后建 $u$ 到 $v$ 的边，容量为 $EC_i$ 也就是如果这两个节点不属于同一个国家，那么将损失 $EC_i$。

按照样例建出来的图也就是这样：

![](https://cdn.luogu.com.cn/upload/image_hosting/uy8ntltl.png)

现在我们图建好了，最后用总可能得分减去最小割就好了。

这里的 $S$ 也就是源点 0，$T$ 也是汇点（汇点编号一般在所有节点之后，样例图中为 10）。

## AC代码
```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
const ll INF=1e18;
const int MAXN=1e5+5;
const int MAXM=4e6+5;
struct Edge{
	int to,next;
	ll w;
}e[MAXM*10];
int head[MAXN*3],cnt=1;
int n,m,s,t;
int now[MAXN*3],deep[MAXN*3];
ll va[MAXN],vb[MAXN];
ll sum=0;
void add(int u,int v,ll w){
	e[++cnt]={v,head[u],w};
	head[u]=cnt;
	e[++cnt]={u,head[v],0};
	head[v]=cnt;
}
bool bfs(){
	for(int i=0;i<=t;i++)deep[i]=-1;
	queue<int>q;
	q.push(s);
	deep[s]=0;
	now[s]=head[s];
	while(!q.empty()){
		int u=q.front();q.pop();
		for(int i=head[u];i;i=e[i].next){
			int v=e[i].to;
			if(e[i].w>0&&deep[v]==-1){
				deep[v]=deep[u]+1;
				now[v]=head[v];
				if(v==t)return true;
				q.push(v);
			}
		}
	}
	return false;
}
ll dfs(int u,ll flow){
	if(u==t)return flow;
	ll res=0;
	for(int i=now[u];i&&flow;i=e[i].next){
		now[u]=i;
		int v=e[i].to;
		if(e[i].w>0&&deep[v]==deep[u]+1){
			ll k=dfs(v,min(flow,e[i].w));
			if(k==0)deep[v]=-1;
			e[i].w-=k;
			e[i^1].w+=k;
			res+=k;
			flow-=k;
		}
	}
	return res;
}
ll dinic(){
	ll ans=0;
	while(bfs())ans+=dfs(s,INF);
	return ans;
}
int main(){
	ios::sync_with_stdio(false);
	cin.tie(0);
	cin>>n>>m;
	s=0;
	t=n+2*m+1;
	for(int i=2;i<n;i++)cin>>va[i];
	for(int i=2;i<n;i++)cin>>vb[i];
	for(int i=1;i<=n;i++){
		if(i==1){
			add(s,i,INF);
			add(i,t,0);
		}else if(i==n){
			add(s,i,0);
			add(i,t,INF);
		}else{
			add(s,i,va[i]);
			add(i,t,vb[i]);
			sum+=va[i]+vb[i];
		}
	}
	for(int i=1;i<=m;i++){
		int u,v;
		ll ea,eb,ec;
		cin>>u>>v>>ea>>eb>>ec;
		sum+=ea+eb;
		int e1=n+2*i-1;
		int e2=n+2*i;
		add(s,e1,ea);
		add(e1,u,INF);
		add(e1,v,INF);
		add(u,e2,INF);
		add(v,e2,INF);
		add(e2,t,eb);
		add(u,v,ec);
		add(v,u,ec);
	}
	ll min_cut=dinic();
	cout<<sum-min_cut<<endl;
	return 0;
}
```
