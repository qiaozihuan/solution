[题目传送门](https://www.luogu.com.cn/problem/P6961)。

设新最短路长度为 $s$，它的第 $k$ 大边长度为 $x$。如果 $k>l$，则 $x=0$。

此时路径长度为 $\displaystyle \sum \max(0,w-x)$，等价于 $\displaystyle \sum_{i=1}^{k} (w-x)=s-kx$，即 $\displaystyle s=\sum_{i=1}^{k} (w-x)+kx$。

当 $k>l$ 时，我们已经令 $x=0$，对答案没有影响。

所以我们只需要枚举 $x$，然后跑最短路即可。

:::info[代码]
```cpp line-numbers
#include <bits/stdc++.h>
using namespace std;
typedef long long ll;
const int N=3e3+10;
const ll INF=0x3f3f3f3f3f3f3f3f;
int n,m,k;
struct node{
	int u;
    ll d;
};
bool operator<(const node &a,const node &b){
	return a.d>b.d;
}
struct Edge{
	int v,w,w2;
};
int w[N];
vector<Edge>G[N];
bool vis[N];
ll dis[N];
ll ans=INF;
void dijkstra(int s){
	for(int i=1;i<=n;i++){
		vis[i]=0;
		dis[i]=INF;
	}
	priority_queue<node>q;
	q.push({s,0});
	dis[s]=0;
	while(!q.empty()){
		int u=q.top().u;
		q.pop();
		if(vis[u])continue;
		vis[u]=1;
		for(auto e:G[u]){
			if(dis[e.v]>dis[u]+e.w2){
				dis[e.v]=dis[u]+e.w2;
				q.push({e.v,dis[e.v]});
			}
		}
	}
}
int main(){
	cin>>n>>m>>k;
	for(int i=1;i<=m;i++){
		int u,v;
		cin>>u>>v>>w[i];
		G[u].push_back({v,w[i],w[i]});
		G[v].push_back({u,w[i],w[i]});
	}
	sort(w,w+1+m);
	for(int i=0;i<=m;i++){
		int x=w[i];
		for(int u=1;u<=n;u++){
			for(auto &e:G[u]){
				e.w2=max(0,e.w-x);
			}
		}
		dijkstra(1);
		ans=min(ans,dis[n]+1ll*k*x);
	}
	cout<<ans;
	return 0;
}
```
:::
