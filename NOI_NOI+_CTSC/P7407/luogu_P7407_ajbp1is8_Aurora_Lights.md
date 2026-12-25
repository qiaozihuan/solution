读完题可以发现，由于边数与颜色种类数相等，故想要一条边可以走则一定能将其修改成一种独立的颜色（剩下 $m-1$ 条边最多 $m-1$ 种颜色）。因此在某一节点，想要走一条边，有两种策略：

- 花费 $p$ 的代价修改这条边。
- 花费 $S-p$ 的代价修改与这条边颜色相同的其它边。

但是直接这样建边并不正确。如果现在走了 $a \rightarrow b,b\rightarrow c$ 且两条边颜色相同，第一条采用了策略一，第二条采用了策略二，则第一条边被修改了两次（事实上并不需要）。引入虚点，对于**当前点 $i$ 连接的每种颜色**建立一个虚拟点 $v_c$，并取所有该种颜色的边的另一端点 $u$，执行以下操作：

- 建立 $i\rightarrow v_c$，边权 $0$。
- 建立 $u\rightarrow v_c$，边权 $0$。
- 建立 $v_c\rightarrow u$，边权 $S-p$。

不要忘记建策略一的边（直接在原图上建），建完后跑 Dijkstra 即可。时间复杂度 $O(m\log m)$。


```cpp
#include<iostream>
#include<cstdio>
#include<vector>
#include<algorithm>
#include<queue>
#define N 2000010
#define inf 1e18
#define ll long long
using namespace std;
vector<int> G[N];
int n,m,vis[N],id[N],tot,tot0,cnt;
ll sum0,sum[N],node;
int hd[N];
ll dis[N];
struct E{
    int u,v;
	ll w;
	int col,p,nxt;
}e0[N*2],e[N*2];
bool cmp(int x,int y){
    return e0[x].col<e0[y].col;
}
void add(int u,int v,ll w){
    cnt++;
    e[cnt].v=v;
    e[cnt].w=w;
    e[cnt].nxt=hd[u];
    hd[u]=cnt;
}
void dijk(){
    priority_queue<ll,vector<pair<ll,int> >,greater<pair<ll,int> > > q;
    for(int i=2;i<=node;i++)
        dis[i]=inf;
    q.push(make_pair(dis[1],1));
    while(!q.empty()){
        int u=q.top().second;
        q.pop();
        if(vis[u])continue;
        vis[u]=1;
        for(int i=hd[u];i;i=e[i].nxt){
            int v=e[i].v;
            if(dis[u]+e[i].w<dis[v]){
                dis[v]=dis[u]+e[i].w;
                q.push(make_pair(dis[v],v));
            }
        }
    }
    return;
}
signed main(){
    ios::sync_with_stdio(false);
    cin.tie(0);cout.tie(0);
    int u,v,col,p;
    cin>>n>>m;
    node=n;
    for(int i=1;i<=m;i++){
        cin>>u>>v>>col>>p;
        add(u,v,p);
        add(v,u,p);
        tot0++;
        e0[tot0].u=u,e0[tot0].v=v,e0[tot0].col=col,e0[tot0].p=p,e0[tot0].w=inf;
        G[u].push_back(tot0);
        tot0++;
        e0[tot0].u=v,e0[tot0].v=u,e0[tot0].col=col,e0[tot0].p=p,e0[tot0].w=inf;
        G[v].push_back(tot0);
    }
    for(int i=1;i<=n;i++){
        tot=0;
        for(auto j:G[i])id[++tot]=j;
        sort(id+1,id+tot+1,cmp);
        for(int j=1,k;j<=tot;j=k+1){
            k=j;
            while(k<=tot&&e0[id[k]].col==e0[id[j]].col)k++;
            k--;
            sum[e0[id[j]].col]=0;
            for(int l=j;l<=k;l++)
                sum[e0[id[j]].col]+=e0[id[l]].p;
            node++;
            add(i,node,0);
            for(int l=j;l<=k;l++){
                u=e0[id[l]].u,v=e0[id[l]].v;
                if(u==i)swap(u,v);
                add(node,u,sum[e0[id[j]].col]-e0[id[l]].p);
                add(u,node,0);
            }
        }
    }
    dijk();
    if(dis[n]==inf)cout<<-1;
    else cout<<dis[n];
    return 0;
}
```
