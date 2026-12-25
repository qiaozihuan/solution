[题目传送门](https://www.luogu.com.cn/problem/P9758)。

这道题的思路应该很好想吧。

## 思路

令 $d$ 为原图中 $1$ 到 $n$ 的最短路，我们定义最短路图 $G'$ 为原图 $G$ 的子图，且对于 $G'$ 任意从 $1$ 到 $n$ 的路径权值均为 $d$，次短路图也是类似。

首先建出最短路图，假设其长度为 $d_1$，那么被修改的边一定是最短路图上的边。

然后求出原图的次短路，假设其长度为 $d_2$，那么有解的条件是 $d_2-1=d_1$。

再建出原图的次短路图，很显然的，要修改的边一定是最短路图上的割边（不是割边的话那么一定存在另一条最短路径），且不是次短路图上的割边。

跑两次 Tarjan 即可，代码很简短。

```cpp
#include <bits/stdc++.h>
#define ll long long
#define mk make_pair
using namespace std;

const int Maxn=3e5+7;
const ll inf=1e12;
int T,n,m;
ll dis[Maxn][3];
bool tag[Maxn];
struct node{
    int v,w,id;
};
int dfn[Maxn],tot,low[Maxn];
vector<node>vec[Maxn],e[Maxn];

inline void Init(){
    for(int i=1;i<=m;i++) vec[i].resize(0),
                          tag[i]=0;
}

void DFS(int u,ll val){
    if(u==1) return ;
    for(auto [v,w,id]:vec[u]){
        if(dis[v][1]+w==val){
            e[v].push_back(node{u,w,id});
            e[u].push_back(node{v,w,id});
            DFS(v,dis[v][1]);
        }
        if(dis[v][2]+w==val){
            e[v].push_back(node{u,w,id});
            e[u].push_back(node{v,w,id});
            DFS(v,dis[v][2]);
        }
    }
}
void Tarjan(int u,int ft,bool flg){
    dfn[u]=low[u]=++tot;
    for(auto [v,w,id]:e[u]){
        if(v==ft) continue;
        if(!dfn[v]){
            Tarjan(v,u,flg);
            low[u]=min(low[u],low[v]);
            if(low[v]>dfn[u]) tag[id]=flg;
        }
        else if(dfn[v]<dfn[u]) low[u]=min(low[u],dfn[v]);
    }
}

int main(){
    scanf("%d",&T);
    while(T--){
        scanf("%d%d",&n,&m);
        Init();
        for(int i=1;i<=m;i++){
            int u,v,w;
            scanf("%d%d%d",&u,&v,&w);
            vec[u].push_back(node{v,w,i});
            vec[v].push_back(node{u,w,i});
        }
        priority_queue<pair<ll,int>,vector<pair<ll,int> >,greater<pair<ll,int> > >q;
        for(int i=1;i<=n;i++) dis[i][1]=dis[i][2]=inf;
        dis[1][1]=0;
        q.push(mk(0,1));
        while(!q.empty()){
            int u=q.top().second;
            ll val=q.top().first;
            q.pop();
            for(auto [v,w,id]:vec[u]){
                if(dis[v][1]>val+w){
                    dis[v][2]=dis[v][1];
                    dis[v][1]=val+w;
                    q.push(mk(dis[v][1],v));
                    q.push(mk(dis[v][2],v));
                }
                else if(dis[v][2]>val+w&&dis[v][1]<val+w){
                    dis[v][2]=val+w;
                    q.push(mk(dis[v][2],v));
                }
            }
        }
        if(dis[n][1]!=dis[n][2]-1){
            printf("0\n");
            continue;
        }
        for(int i=1;i<=n;i++) dfn[i]=low[i]=0,e[i].resize(0);
        DFS(n,dis[n][1]);
        tot=0;
        Tarjan(1,0,1);
        for(int i=1;i<=n;i++) dfn[i]=low[i]=0,e[i].resize(0);
        DFS(n,dis[n][2]);
        tot=0;
        Tarjan(1,0,0);

        vector<int>ans;
        for(int i=1;i<=m;i++) if(tag[i]) ans.emplace_back(i);
        printf("%d\n",(int)ans.size());
        for(auto i:ans) printf("%d ",i);
        puts("");
    }
    return 0;
}
```
