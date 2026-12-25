### 题意解析

给定无向图，求点对 $(x,y)$ 间的贪心最短递增子序列长度。

### 做法解析

首先观察到，我们总希望能在一定步数内走到较大的节点。设 $E(x)$ 表示只经过 $\le x$ 的点能到达的最大节点，那么我们总是贪心地消耗步数走到这样的点，因为可以重复走点的缘故，这样总是更优的。

然后，找到一条路径 $(x,y)$，使得 $(x,y)$ 的最大点权最小。设该权值为 $P(x,y)$。那么，反复从 $x$ 走到 $E(x)$，直到 $x \ge P(x,y)$ 为止，是一个最优策略。

设 $e(x)$ 表示 $x$ 邻居的最大值，$G(x)$ 为所有 $v$ 组成的集合，使得从 $x$ 走到 $v$ 的途经点都不超过 $x$。那么，$E(x) = \max_{v\in G(x)} e(v)$。因此按编号从小到大加入所有点，同时用并查集维护算出 $E(x)$。

然后参考 Kruskal 重构树算法做一点改动，把边改成点，每次加入一个点，并查集合并后连接 $x$ 及其邻居，就得到了瓶颈树，$P(x,y)$ 就是树上 $x,y$ 的最近公共祖先。

然后倍增求出步数即可。

### code

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=5e5+10;
struct skew{//斜二进制倍增，可用普通倍增代替
    int fa[N],dep[N],lb[N];
    void build(int n){
        for(int i=n;i>=1;i--){
            int p=fa[i],q=lb[p],r=lb[q];
            dep[i]=dep[p]+1;
            if(!p || dep[p]-dep[q] != dep[q]-dep[r]) lb[i]=p;
            else lb[i]=r;
        }
        return;
    }
    int lift(int i,int x){//求出点i跳到>=x的点需要几步
        int cur=i;
        while(cur<x){
            if(lb[cur]>x) cur=fa[cur];
            else cur=lb[cur];
        }
        return dep[i]-dep[cur]+1;
    }
    int LCA(int u,int v){//最近公共祖先
        if(dep[u]>dep[v]) swap(u,v);
        while(dep[u]<dep[v]){
            if(dep[lb[v]]<dep[u]) v=fa[v];
            else v=lb[v];
        }
        while(u!=v){
            if(lb[u]==lb[v]) u=fa[u],v=fa[v];
            else u=lb[u],v=lb[v];
        }
        return u;
    }
}p1,p2;
vector<int> e[N];
int dsu[N];//并查集
int mx[N];//E(x)
int find(int x){
    return dsu[x]==x?x:dsu[x]=find(dsu[x]);
}
int main(){
    int n,m,q;
    cin>>n>>m>>q;
    for(int i=1;i<=m;i++){
        int u,v;
        cin>>u>>v;
        e[u].push_back(v);
        e[v].push_back(u);
    }
    for(int i=1;i<=n;i++){
        for(int j:e[i]) mx[i]=max(mx[i],j);
    }
    for(int i=1;i<=n;i++) dsu[i]=i;
    for(int i=1;i<=n;i++){
        for(int j:e[i]){
            if(j<i){
                mx[i]=max(mx[i],mx[find(j)]);
                if(find(j)!=i){
                    p2.fa[find(j)]=i;
                    dsu[find(j)]=i;
                }
            }
        }
    }
    for(int i=1;i<=n;i++) p1.fa[i]=mx[i];
    p1.build(n);
    p2.build(n);
    for(int i=1;i<=q;i++){
        int x,y;
        cin>>x>>y;
        cout<<p1.lift(x,p2.LCA(x,y))<<'\n';
    }
}
```
