不难发现第二类边都是从上往下的。

这说明了从下往上走一定只走第一类边。

显然，如果走了第二类边的话就一定有边被重复走。

这说明当从点 $u$ 到点 $v$ 时一定要先走第一类边到两点的最近公共祖先。

考虑把贡献挂到这个上面算，点到公共祖先的贡献预处理下深度就行了，然后你要解决的问题就是一个点到其左右儿子的子树内所有点距离之和。

那么第一类边显然只会走子树内的，第二类边只会走终点在子树内的，不然就肯定又要走重复的路。

而对于起点在子树内的第二类边是平凡的，否则要去往起点就一定要进过子树的根，考虑转化成子树的根到第二类边的终点的边即可。

然后对子树内所有点和边跑一遍单源最短路处理处距离再求和。

然后对于每个点暴力跳祖先算贡献即可。

由于一条边只会被其终点所有祖先算到，一个点也只会被其所有祖先算到，再算上单源最短路就可以分析出总共的复杂度是 $O(2^n \times n^2)$。

```cpp
#include<bits/stdc++.h>
#define int long long
#define mod 998244353
using namespace std;
const int maxn = 18;
const int maxm = 3e5+114;
const int inf = 1e15+114;
int fa[1ll<<maxn];
int dis[1ll<<maxn];//某个点到其左右子树内点的最短路
int use[1ll<<maxn];
int F[1ll<<maxn][2];//某个点到左右子树最短路和
int G[1ll<<maxn][2];//某个点到左右子树最短路数量
int dep[1ll<<maxn];
int n,m;
int ans;
vector< pair<int,int> > E[maxm];//把第二类道路 u->v 挂到 v 上面
priority_queue< pair<int,int> > q;
void dfs(int u){
    if(u*2>=(1ll<<n)) return ;
    dep[u*2]=dep[u]+fa[u*2];
    dep[u*2+1]=dep[u]+fa[u*2+1];
    dfs(u*2);
    dfs(u*2+1);
}
vector< pair<int,int> > edge[maxm];
vector<int> sz[1ll<<maxn];
void work(int u){
    for(int x:sz[u*2]) sz[u].push_back(x);
    for(int x:sz[u*2+1]) sz[u].push_back(x);
    sz[u].push_back(u);
	for(int x:sz[u]) dis[x]=inf,use[x]=0;
    for(int x:sz[u]){
        if(x!=u){
            edge[x].push_back(make_pair(x/2,fa[x]));
        }
        for(pair<int,int> nxt:E[x]){
            int y=nxt.first,w=nxt.second;
            if(dep[y]>=dep[u]){
                edge[y].push_back(make_pair(x,w));
            }else{
                edge[u].push_back(make_pair(x,dep[u]-dep[y]+w));
            }
        }
    }
    dis[u]=0;
    q.push(make_pair(-dis[u],u));
    while(q.size()>0){
        int u=q.top().second;
        q.pop();
        if(use[u]==1) continue;
        use[u]=1;
        for(pair<int,int> nxt:edge[u]){
            int v=nxt.first,w=nxt.second;
            if(dis[v]>dis[u]+w&&use[v]==0){
                dis[v]=dis[u]+w;
                q.push(make_pair(-dis[v],v));
            }
        }
    }
    for(int x:sz[u*2]){
        F[u][0]+=(dis[x]>=inf?0:dis[x])%mod;
        G[u][0]+=(dis[x]>=inf?0:1);
    }
    for(int x:sz[u*2+1]){
        F[u][1]+=(dis[x]>=inf?0:dis[x])%mod;
        G[u][1]+=(dis[x]>=inf?0:1);
    }
    sz[u*2].clear();
    sz[u*2+1].clear();
    for(int x:sz[u]) edge[x].clear();
    return ;
}
signed main(){
    //freopen("trade.in", "r", stdin);
    //freopen("trade.out", "w", stdout);
    ios::sync_with_stdio(0);
    cin.tie(0);
    cout.tie(0);
    cin>>n>>m;
    for(int i=2;i<=(1ll<<n)-1;i++) cin>>fa[i];
    dfs(1);
    for(int i=1;i<=m;i++){
        int u,v,w;
        cin>>u>>v>>w;
        E[v].push_back(make_pair(u,w));
    }
    for(int i=(1ll<<n)-1;i>=1;i--){
        if(i*2+1<=(1ll<<n)-1) work(i);
        else sz[i].push_back(i); 
    }
    for(int i=1;i<=(1ll<<n)-1;i++){
        int u=i,type=i%2;
        u/=2;
        ans=(ans+F[i][0]+F[i][1])%mod;
        while(u!=0){
            ans=(ans+((dep[i]-dep[u])%mod))%mod;
            ans=(ans+((dep[i]-dep[u])%mod)*G[u][type^1])%mod;
            ans=(ans+F[u][type^1])%mod;
            type=u%2;
            u/=2;
        }
    }
    cout<<ans<<'\n';
    return 0;
}
```
