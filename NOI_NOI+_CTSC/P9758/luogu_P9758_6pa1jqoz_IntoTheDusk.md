考虑建立出最短路径树，则我们首先必然只能选 $1 \sim n$ 的链上的边，否则最短路一定不变。

记 $P_{u,v}$ 为 $u$ 到 $v$ 在树上的路径的边的集合。对于每一条非树边 $(u,v,w)$，若 $\operatorname{dis}(1,u)+w+\operatorname{dis}(v,n)=\operatorname{dis}(1,n)$，则说明 $P_{1,n} \cap P_{u,v}$ 上的边不能选，因为选了之后最短路不变；如果 $\operatorname{dis}(1,u)+w+\operatorname{dis}(v,n)=\operatorname{dis}(1,n)+1$，则说明  $P_{1,n} \cap P_{u,v}$ 上的边可能可以选。

于是直接用树上差分对于可能可以选的边和不能选的边打上标记并判定即可。时间复杂度线性对数。

```cpp
#include <bits/stdc++.h>
#define int long long
#define PII pair<long long,long long>
#define fi first
#define se second
using namespace std;
const int N=3e5+10;
const int B=21;
const int INF=0x3f3f3f3f3f3f3f3f;
int n,m,w[N],dis[2][N],f[N][B],d[N],cnt[2][N];
vector<PII>G[N];
vector<int>g[N];
bool vis[2][N];
PII e[N],es[N];
void dijkstra(int S,int op){
	for(int i=0;i<=n;i++){
		vis[op][i]=0;dis[op][i]=INF;
		if(op) e[i]={0,0};
	}
	priority_queue<PII,vector<PII>,greater<PII>>q;
	dis[op][S]=0;q.push({dis[op][S],S});
	while(!q.empty()){
		int u=q.top().se;q.pop();
		if(vis[op][u]) continue;
		vis[op][u]=true;
		for(auto xx:G[u]){
			int v=xx.fi,id=xx.se;
			if(dis[op][u]+w[id]<dis[op][v]){
				dis[op][v]=dis[op][u]+w[id];
				if(op) e[v]={u,id};
				q.push({dis[op][v],v});
			}
		}
	}
}
void dfs(int u,int fa){
	d[u]=d[fa]+1;
	f[u][0]=fa;
	for(int i=1;i<=20;i++) f[u][i]=f[f[u][i-1]][i-1];
	for(int v:g[u]){
		if(v==fa) continue;
		dfs(v,u);
	}
}
int lca(int u,int v){
	if(d[u]<d[v]) swap(u,v);
	for(int i=20;i>=0;i--){
		if(d[f[u][i]]>=d[v]) u=f[u][i];
	}
	if(u==v) return u;
	for(int i=20;i>=0;i--){
		if(f[u][i]!=f[v][i]) u=f[u][i],v=f[v][i];
	}
	return f[u][0];
}
void dfs1(int u,int fa){
	for(int v:g[u]){
		if(v==fa) continue;
		dfs1(v,u);
		cnt[0][u]+=cnt[0][v];
		cnt[1][u]+=cnt[1][v];
	}
}
void solve(){
	cin>>n>>m;
	for(int i=0;i<=n;i++){
		G[i].clear();g[i].clear();
		d[i]=0;memset(f[i],0,sizeof(f[i]));
		cnt[0][i]=cnt[1][i]=0;
	}
	for(int i=1;i<=m;i++){
		cin>>es[i].fi>>es[i].se>>w[i];
		G[es[i].fi].push_back({es[i].se,i});
		G[es[i].se].push_back({es[i].fi,i});
	}
	dijkstra(1,1);dijkstra(n,0);
	vector<bool>c(m+1);
	for(int i=2;i<=n;i++){
		g[e[i].fi].push_back(i);
		c[e[i].se]=true;
	}
	dfs(1,0);
	for(int i=1;i<=m;i++){
		if(c[i]) continue;
		int u=es[i].fi,v=es[i].se;
		int xx=min(dis[1][u]+w[i]+dis[0][v],dis[1][v]+w[i]+dis[0][u]);
		if(xx==dis[1][n]){
			cnt[0][u]++,cnt[0][v]++,cnt[0][lca(u,v)]-=2;
		}
		if(xx==dis[1][n]+1){
			cnt[1][u]++,cnt[1][v]++,cnt[1][lca(u,v)]-=2;
		}
	}
	dfs1(1,n);
	int cur=n;
	vector<int>ans;
	while(cur!=1){
		if(cnt[0][cur]==0&&cnt[1][cur]!=0){
			ans.push_back(e[cur].se);
		}
		cur=f[cur][0];
	}
	sort(ans.begin(),ans.end());
	cout<<ans.size()<<'\n';
	for(auto xx:ans) cout<<xx<<" ";
	cout<<'\n';
}
signed main(){
	freopen("vaction.in","r",stdin);
	freopen("vaction.out","w",stdout);
	ios::sync_with_stdio(false);cin.tie(0);
	int T=1;cin>>T;
	while(T--) solve();
	return 0;
}
```

笑点解析：被搬到校内模拟赛的时候题面里写的文件名是 `vaction` 但实际评测却是用了 `vacation` 作为文件名，100 -> 0。
