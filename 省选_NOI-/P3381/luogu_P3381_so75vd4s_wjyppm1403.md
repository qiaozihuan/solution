题解区没有 vector 版本实现的 SSP 算法费用流，这篇题解给出一个做法。

# SSP算法介绍
最小费用最大流就是在最大流的基础上，每条边还有单位流量费用，流经一条边的费用就是流量乘那条边的单位费用，求在最大流的前提下总费用最小。

那我们怎么做到总费用最小？这里我们介绍的 SSP 算法通过贪心的找费用最小的增广路来增广，这样就能保证我们最终求得的费用流一定是最小的，并且求得的也是最小费用最大流。需要注意的是 SSP 算法只能在没有负环的图上使用。

具体实现就是将 EK 或 Dinic 算法的增广路寻找改成最短路算法，若用 SPFA 算法实现，时间复杂度为 $O(nmf)$，其中 $f$ 为最大流。

# vector实现

一般的费用流使用链式前向星来做到快速寻找反向边，vector 的局限性在于此无法快速寻找，如果暴力遍历的时间复杂度，如果是 EK 算法那么时间复杂度将为 $O(n^2m^2)$，会直接炸掉。

那么我们怎么实现呢？其实很简单，只需要记录一下反向边的边号即可，当我们加入一条边之前，邻接表数组里面存的个数为 `adj[u].size()`，它们的下标从 $0\rightarrow size-1$，那么我们新插入一个，一定会被放在 `adj[u].size()` 的位置。

代码实现：

```cpp
struct Edge{
    int v,w,c,id;
};
vector<Edge> adj[MN];

void add(int u,int v,int w,int c){
    int us=adj[u].size(),vs=adj[v].size();// 记录两个下标
    adj[u].push_back({v,w,c,vs});
    adj[v].push_back({u,0,-c,us}); // 费用流的芝士，这里反向边的边权应当为负
}
```

那弧优化呢？其实也很简单，因为我只需要记录当前没有流满的是到哪个点的路径，那么同理即可。

因为 Dinic 算法比较常用，这里下面给出这种实现的完整代码。

```cpp
#include<bits/stdc++.h>
using namespace std;
constexpr int MN=5e3+15;
constexpr int INF=0x3f3f3f3f;
struct Edge{
    int v,w,c,id;
};
int n,m,S,T,mincst,dis[MN],cur[MN];
vector<Edge> adj[MN];
bool vis[MN];

void add(int u,int v,int w,int c){
    int us=adj[u].size(),vs=adj[v].size();
    adj[u].push_back({v,w,c,vs});
    adj[v].push_back({u,0,-c,us});
}

bool spfa(){// SPFA,有后遗症的自行替换
    queue<int> q;
    memset(vis,0,sizeof(vis));
    memset(dis,0x3f,sizeof(dis));
    q.push(S);
    dis[S]=0;
    vis[S]=1;
    while(!q.empty()){
        int u=q.front();
        q.pop();
        vis[u]=0;
        for(auto e:adj[u]){
            if(e.w&&dis[e.v]>dis[u]+e.c){
                dis[e.v]=dis[u]+e.c;
                if(!vis[e.v]){
                    q.push(e.v);
                    vis[e.v]=1;
                }
            }
        }
    }
    memset(cur,0,sizeof(cur));
    return (dis[T]!=INF);
}

int dfs(int u,int lim){
    if(u==T) return lim;
    vis[u]=1;
    int ret=0;
    for(int i=cur[u];i<adj[u].size();i++){
        cur[u]=i;// 弧优化
        int v=adj[u][i].v;
        if(!vis[v]&&adj[u][i].w&&dis[v]==dis[u]+adj[u][i].c){
            int p=dfs(v,min(lim,adj[u][i].w));
            if(!p) dis[v]=INF;
            adj[u][i].w-=p;
            adj[v][adj[u][i].id].w+=p;
            ret+=p;
            lim-=p;
            mincst+=p*adj[u][i].c;// mincst在这里计算
            if(!lim) break;// 若流量为0则优化
        }
    }
    vis[u]=0;
    return ret;
}

int dinic(){
    int ans=0;
    while(spfa()){
        ans+=dfs(S,INF);// 这里和最大流的dinic不太一样，注意一下。
    }
    return ans;
}

int main(){
    cin>>n>>m>>S>>T;
    for(int i=1;i<=m;i++){
        int u,v,w,c;
        cin>>u>>v>>w>>c;
        add(u,v,w,c);
    }
    cout<<dinic()<<" "<<mincst;
    return 0;
}
```

完结撒花( ˘ 3˘)♥
