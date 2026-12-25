首先一个简单的想法是最小割建模，把两类供电方式看成与 $S$ 或者 $T$ 联通，那么刻画 $S,T$ 不能同时抵达 $u$ 可以考虑翻转一部分图将其刻画为 $S \to u \to T$ 的路径不存在（即标准最小割约束），具体而言对于给出的图 $G$ 建立一正一反两张图 $G^{+},G^{-}$，这两张图上的边割去代价均为 $\infty$，对于**用电设施** $u$ 在这两张图上的 $u^{+},u^{-}$ 连边 $u^{+} \to u^{-}$ 割去代价为 $a_u$ 代表可以以 $a_u$ 的代价放弃这个约束。对于两种类型的发电站分别连 $S \to u^{+}$ 的边和 $u^{-} \to T$ 的边代表选择的变化。

但是我们遇到一个问题，如果 $u^{+}$ 不和 $S$ 联通并且 $u^{-}$ 也不和 $T$ 联通（即哪种发电站都没选）怎么办？

**考虑最小割的性质**，最小割是把所有点集划分为与 $s,t$ 联通的两部分，这代表总有最优方案满足一个点与 $s,t$ 中的某个点联通，也就是如果存在 $s \to u$ 和 $u \to t$ 的边总能保证至多一条被割去。

考虑利用这个性质，对于所有**发电站节点**合并 $u^{+},u^{-}$ 即可，由于题目保证了发电站节点一定是没有入度的所以也不会有奇奇怪怪的问题，那么现在的建模就合法了。

```cpp
#include<bits/stdc++.h>
using namespace std;
const int maxn = 2e5+114;
const int maxm = 2e5+114;
const int inf = 1e9;
int head[maxn],nxt[maxm<<1],to[maxm<<1];
int now[maxn];
int w[maxm<<1];
int cnt;
int tot=1;
void add(int u,int v,int c){
    tot++;
    nxt[tot]=head[u];
    to[tot]=v;
    w[tot]=c;
    head[u]=tot;
    tot++;
    nxt[tot]=head[v];
    to[tot]=u;
    w[tot]=0;
    head[v]=tot;
}
int dis[maxn];
int s,t;
bool BFS(){
    for(int i=1;i<=cnt;i++) dis[i]=inf,now[i]=head[i];
    queue<int> q;
    q.push(s);
    dis[s]=0;
    while(q.size()>0){
        int u=q.front();
        q.pop();
        for(int i=head[u];i;i=nxt[i]){
            int v=to[i];
            if(dis[v]==inf&&w[i]>0){
                dis[v]=dis[u]+1;
                q.push(v);
            }
        }
    }
    return dis[t]<1e9;
}
int dinic(int u,int fl){
    if(u==t) return fl;
    int res=fl;
    for(int i=now[u];i;i=nxt[i]){
        now[u]=i;
        int v=to[i];
        if(w[i]>0&&dis[v]==dis[u]+1){
            int del=dinic(v,min(res,w[i]));
            w[i]-=del;
            w[i^1]+=del;
            res-=del;
        }
        if(res==0) return fl;
    }
    return fl-res;
}
int id[maxn][2];
int n,m;
int d[maxn],a[maxn];
int main(){
    ios::sync_with_stdio(0);
    cin.tie(0),cout.tie(0);
    s=++cnt;
    t=++cnt;
    cin>>n>>m;
    for(int i=1;i<=n;i++){
        cin>>d[i];
        if(d[i]==-1) id[i][0]=++cnt,id[i][1]=++cnt;
        else id[i][0]=id[i][1]=++cnt;
    }
    for(int i=1;i<=n;i++) cin>>a[i];
    for(int i=1;i<=n;i++){
        if(d[i]==0){
            add(s,id[i][0],0);
            add(id[i][1],t,a[i]);
        }else if(d[i]==1){
            add(s,id[i][0],a[i]);
            add(id[i][1],t,0);
        }
    }
    for(int i=1;i<=m;i++){
        int u,v;
        cin>>u>>v;
        add(id[u][0],id[v][0],inf);
        add(id[v][1],id[u][1],inf);
    }
    for(int i=1;i<=n;i++){
        if(d[i]==-1){
            add(id[i][0],id[i][1],a[i]);
        }
    }
    int ans=0;
    while(BFS()==true) ans+=dinic(s,inf);
    cout<<ans<<"\n";
    return 0;
}
```
