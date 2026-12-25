先用 $n$ 次 Dijkstra 求出所有点对之间的距离，如果存在一条最短路只有一条边那么显然这个点对可以被正确求出。

否则，考虑 $y=u,z=v$ 时枚举中转点 $x$ 的过程，必须存在一个可能的中转点 $w$ 满足 $d_{u,w}+d_{w,v}=d_{u,v}$ 且 $(u,w),(w,v)$ 均能被正确算出。

用 `bitset` 维护对一个 $u$ 能被正确算出的所有 $(u,v)$ 和所有 $(v,u)$；同时在转移的时候再做一遍 `Dijkstra` 找出对一个 $(u,v)$ 所有可能的中转点（这个如果在第一次做 Dijkstra 时存下来空间会爆），只需对三个 bitset 取交集就可以得出结果。

时间复杂度 $O(\frac{n^3}{w}+nm\log m)$。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long
const ll N=2007,M=3007;
struct edge{ll to,w,nxt;}e[M];
ll n,m,hd[N],nE,dis[N],ans,vis[N],d[N][N],W[N][N];
priority_queue<pair<ll,ll> > pq;
bitset<N> F[N],G[N],X[N];
void add(int u,int v,int w){e[++nE]=(edge){v,w,hd[u]};hd[u]=nE;}
void Dijkstra(int s){
	memset(vis,0,sizeof(vis));memset(dis,0x3f,sizeof(dis));
	for (int i=1;i<=n;++i) X[i].reset();
	dis[s]=0;pq.push(make_pair(-dis[s],s));
	while(!pq.empty()){
		ll u=pq.top().second;pq.pop();
		if (vis[u]) continue;
		vis[u]=1;
		for (ll v,w,i=hd[u];i;i=e[i].nxt) if (!vis[v=e[i].to]){
			if (dis[v]>dis[u]+(w=e[i].w)){dis[v]=dis[u]+w;pq.push(make_pair(-dis[v],v));X[v]=X[u];X[v].set(u);}
			else if (dis[v]==dis[u]+w){
				X[v]|=X[u];X[v].set(u);
			}
		}
	}
}
int main(){
	ios::sync_with_stdio(false);cin.tie(0);cout.tie(0);memset(W,0x3f,sizeof(W));
	cin>>n>>m;
	for (ll u,v,w,i=1;i<=m;++i){
		cin>>u>>v>>w;add(u,v,w);W[u][v]=min(W[u][v],w);
	}
	for (int i=1;i<=n;++i){
		Dijkstra(i);
		for (int j=1;j<=n;++j) d[i][j]=dis[j];
	}
	for (int u=1;u<=n;++u){
		for (int v=1;v<=n;++v){
			if (u==v||d[u][v]==W[u][v]){F[u][v]=G[v][u]=1;}
		}
	}
	for (int u=1;u<=n;++u){
		Dijkstra(u);
		for (int v=1;v<=n;++v) if (!F[u][v]){
			if (!(F[u]&G[v]&X[v]).none()) F[u][v]=G[v][u]=1;
			else ++ans;
		}
	}
	cout<<ans<<endl;
	return 0;
}
```
