我不知道为什么题解把这个题描述得无比困难。感觉我的思路很直白。

---------------

**本文中所有次短路均指严格次短路。**

我不会最短路图！

不妨设原图最短路的长度是 $D$。

考虑我们要操作的边必然是最短路的必经之边。否则就会存在一条最短路直接无视操作，以 $D$ 的长度抵达 $n$，这是不好的。要找出这种边可以直接对两头做最短路计数，随机一个模数检查一下经过这条边的最短路数量是否等于总数。当然还要判断经过这条边是不是最短路。

然后考虑第二部分的问题：还要确保存在一条长度为 $D+1$ 的边。考虑任何一条经过操作边的路径长度都至少会达到 $D+2$，所以我们只需确定原图中是否存在一条长度为 $D+1$ 的路径不经过这条边。换而言之，我们只需确定是否所有长度为 $D+1$ 的路径都会经过这条边。

考虑只要存在长度为 $D+1$ 的路径就一定是原图的一个次短路，它在它之上的每一条边上也表现为两头最短路和次短路的结合。于是不妨维护最短路及其计数和次短路及其计数，这样我们就能轻易求出经过某条边且长度为 $D+1$ 的路径条数。

在 Dij 中类似分层图地转移即可。具体来说，更新次短路时将次短路丢进优先队列；更新最短路时因为同时会更新次短路，所以两个一起丢。

```cpp
int tc;
int n,m;
struct edge{
	int v,w,id;
};
vector <edge> p[N];
bool ans[N];
ll dis[2][N][2],cnt[2][N][2];
const int mod=1e9+7;
bool vis[N][2];
#define pli pair<ll,pii>
priority_queue <pli,vector<pli>,greater<pli>> q;
void dijkstra(int st,ll dis[N][2],ll cnt[N][2]){
	fr1(i,1,n) dis[i][0]=dis[i][1]=1e18;
	fr1(i,1,n) cnt[i][0]=cnt[i][1]=0;
	fr1(i,1,n) vis[i][0]=vis[i][1]=0;
	dis[st][0]=0,cnt[st][0]=1;
	q.push(mp(0,mp(st,0)));
	while(!q.empty()){
		int u=q.top().se.fi,type=q.top().se.se;
		q.pop();
		if(vis[u][type]) continue;
		vis[u][type]=1;
		// cout<<u<<" "<<dis[u]<<" "<<cnt[u]<<endl;
		for(auto y:p[u]){
			int v=y.v,w=y.w;
			if(dis[v][0]>dis[u][type]+w){
				tie(dis[v][1],cnt[v][1])=mp(dis[v][0],cnt[v][0]);
				dis[v][0]=dis[u][type]+w,cnt[v][0]=cnt[u][type];
				if(!vis[v][0]) q.push(mp(dis[v][0],mp(v,0)));
				if(!vis[v][1]) q.push(mp(dis[v][1],mp(v,1)));
			}
			else if(dis[v][0]==dis[u][type]+w){
				(cnt[v][0]+=cnt[u][0])%=mod;
			}
			else if(dis[v][1]>dis[u][type]+w){
				dis[v][1]=dis[u][type]+w,cnt[v][1]=cnt[u][type];
				if(!vis[v][1]) q.push(mp(dis[v][1],mp(v,1)));
			}
			else if(dis[v][1]==dis[u][type]+w){
				(cnt[v][1]+=cnt[u][type])%=mod;
			}
		}
	}
}
void solve(){
	cin>>n>>m;
	fr1(i,1,n) p[i].clear();
	fr1(i,1,m) ans[i]=0;
	fr1(i,1,m){
		int u,v,w;
		cin>>u>>v>>w;
		p[u].pb({v,w,i});
		p[v].pb({u,w,i});
	}
	dijkstra(1,dis[0],cnt[0]);
	dijkstra(n,dis[1],cnt[1]);
	int all1=cnt[0][n][1];
	if(dis[0][n][1]!=dis[0][n][0]+1){
		cout<<"0\n\n";
		return;
	}
	fr1(u,1,n){
		for(auto y:p[u]){
			int v=y.v,w=y.w;
			ll t=0;
			if(dis[0][u][0]+dis[1][v][0]+w==dis[0][n][0]) (t+=cnt[0][u][0]*cnt[1][v][0]%mod)%=mod;
			if(dis[0][v][0]+dis[1][u][0]+w==dis[0][n][0]) (t+=cnt[0][v][0]*cnt[1][u][0]%mod)%=mod;
			if(t!=cnt[0][n][0]) continue;
			t=0;
			if(dis[0][u][1]+dis[1][v][0]+w==dis[0][n][0]+1) (t+=cnt[0][u][1]*cnt[1][v][0]%mod)%=mod;
			if(dis[0][u][0]+dis[1][v][1]+w==dis[0][n][0]+1) (t+=cnt[0][u][0]*cnt[1][v][1]%mod)%=mod;
			if(dis[0][v][1]+dis[1][u][0]+w==dis[0][n][0]+1) (t+=cnt[0][v][1]*cnt[1][u][0]%mod)%=mod;
			if(dis[0][v][0]+dis[1][u][1]+w==dis[0][n][0]+1) (t+=cnt[0][v][0]*cnt[1][u][1]%mod)%=mod;
			if(t!=all1) ans[y.id]=1;
		}
	}
	int c=0;
	fr1(i,1,m) c+=(ans[i]);
	cout<<c<<'\n';
	fr1(i,1,m){
		if(ans[i]) cout<<i<<" ";
	}
	cout<<'\n';
}
```
