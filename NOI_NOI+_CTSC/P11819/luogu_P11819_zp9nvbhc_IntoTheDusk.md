先跑 $n$ 次 Dijkstra 求出全源最短路。

之后，我们发现，当我们要算 $(u,v)$ 之间的最短路的时候，如果存在一个点 $k$，使得 $u$ 到 $k$ 的最短路和 $k$ 到 $u$ 的最短路都是准确的，那么 $(u,v)$ 之间的最短路的计算就是准确的。

我们令 $f_{i,j}$ 表示原图上点 $i$ 到点 $j$ 的最短路上可能经过的点的集合。考虑动态维护集合 $S_u$ 表示从点 $u$ 出发到哪些点的最短路是准确的，$T_u$ 表示哪些点到 $u$ 的最短路是准确的。则当我们想要更新 $(u,v)$ 的时候，只需要检查 $f_{u,v} \cap S_u \cap T_v$ 是否为空集即可。这可以用 bitset 更新。

初始时，我们枚举每一条边 $(u,v)$。若 $(u,v)$ 之间的连边本身就是点 $u$ 到点 $v$ 的最短路，那么我们应该把 $u$ 加入 $T_v$，$v$ 加入 $S_u$。

直接开一个 $n^3$ 的 bitset 是开不下的，所以可以遍历到 $u$ 的时候再算 $f_{u,v}$。时间复杂度 $\mathcal{O}\left(\frac{n^2m}{\omega}\right)$。

```cpp
#include <bits/stdc++.h>
#define int long long
#define PII pair<long long,long long>
#define fi first
#define se second
using namespace std;
const int N=2010;
const int INF=0x3f3f3f3f3f3f3f3f;
bitset<N>sp[N],a[N],b[N];
int n,m,dis[N][N],og[N][N];
vector<PII>g[N];
bool vis[N];
void dijkstra(int S,int* dis){
    priority_queue<PII,vector<PII>,greater<PII>>q;
    for(int i=1;i<=n;i++) dis[i]=INF,vis[i]=false;
    dis[S]=0;q.push({dis[S],S});
    while(!q.empty()){
        int u=q.top().se;q.pop();
        if(vis[u]) continue;
        vis[u]=true;
        for(auto xx:g[u]){
            int v=xx.fi,w=xx.se;
            if(dis[u]+w<dis[v]){
                dis[v]=dis[u]+w;
                if(!vis[v]){
                    q.push({dis[v],v});
                }
            }
        }
    }
}
void dfs(int u,int S){
    sp[u][u]=1;if(vis[u]) return;
    for(PII xx:g[u]){
        int v=xx.fi,w=xx.se;
        if(dis[S][u]+w==dis[S][v]){
            sp[v]|=sp[u];
            dfs(v,S);
        }
    }
    vis[u]=true;
}
signed main(){
    //freopen("flo56.in","r",stdin);
    //freopen("floyd.out","w",stdout);
    ios::sync_with_stdio(false);cin.tie(0);
    cin>>n>>m;
    for(int i=1;i<=n;i++){
        for(int j=1;j<=n;j++){
            og[i][j]=INF;
        }
        og[i][i]=0;
    }
    for(int i=1;i<=m;i++){
        int u,v,w;cin>>u>>v>>w;
        g[u].push_back({v,w});
        og[u][v]=min(og[u][v],w);
    } 
    for(int i=1;i<=n;i++) dijkstra(i,dis[i]);
    for(int i=1;i<=n;i++){
        for(auto xx:g[i]){
            if(og[i][xx.fi]==dis[i][xx.fi]){
                a[i][xx.fi]=1;
                b[xx.fi][i]=1;
            }
        }
        a[i][i]=1;b[i][i]=1;
    }
    int ans=n*n;
	for(int i=1;i<=n;i++){
	    for(int j=1;j<=n;j++) sp[j].reset();
	    vector<int>nd;
	    for(int j=1;j<=n;j++){
	        if(dis[i][j]<INF) nd.push_back(j);
		}
	    sort(nd.begin(),nd.end(),[&](int a,int b){
	        return dis[i][a]<dis[i][b];
	    });
	    for(int u:nd){
	        sp[u].set(u);
	        for(auto xx:g[u]){
	            int v=xx.fi,w=xx.se;
	            if(dis[i][u]+w==dis[i][v]){
	                sp[v]|=sp[u];
	            }
	        }
	    }
	    for(int j=1;j<=n;j++){
	        if((sp[j]&a[i]&b[j]).count()||dis[i][j]==INF||i==j){
	            a[i][j]=1;
	            b[j][i]=1;
	            ans--;
	        }
	    }
	}
    cout<<ans<<'\n';
    return 0;
}
```
