听说 CSP 前发题解可以涨 RP，赶紧来写一篇。

如果你做过 [P11095 [ROI 2021] 旅行 (Day 2)](https://www.luogu.com.cn/problem/P11095) 这道题，那本题就非常简单了，不过阅读本篇题解并不需要先做这道题。  

简要题意：多组询问两点之间两条边不相交路径的边权最大值的最小值。  

首先，看到“两条边不相交路径”，我们立刻想到这就是边双的性质。在一个边双连通分量中，任意两点间都有至少两条边不相交的路径。因此，若两个点 $u$ 和 $v$ 在同一个边双中，则合法方案存在，否则不存在，这时答案就是 $-1$。  

再看到“边权最大值的最小值”，在图论题中，解决这种问题我们通常从小到大加边，钦定当前边就是边权最大的边。在本题中，我们从小往大加边，若加入一条边后，两个点第一次处于同一个边双中，也就意味着之前的边都不能使这两个点间有两条路径，而加入当前边后就可以，又因为我们是从小到大加入边的，所以当前边的边权就是这两个点间两条边不相交的路径的边权最大值的最小值。  

那么接下来就简单了。我们使用两个并查集，分别维护点的连通性和边双连通性。当加入一条边 $(u,v,w)$ 后，点 $u$ 和点 $v$ 由不连通变得连通，那当前边就是原图 MST 上的边，同时此时它一定是一条割边。若点 $u$ 和点 $v$ 已经连通，但还不属于同一个边双连通分量，则 $u$ 所在边双和 $v$ 所在边双以及它们在 MST 上简单路径上的所有边双都会缩成一个边双。你可以理解为将边双缩成点，则图每时每刻都是一棵树，那么在两个边双间加了一条边，树上就有了一个环，这个环当然要再缩成点。当两个边双被合并时，若一个询问的两个点分别属于这两个边双，则该询问的答案就是当前新加边的边权。实现上，我们记录每个边双的根，即这个边双在 MST 上深度最小的节点，然后从 $u$ 和 $v$ 往上跳，将根较深的边双和它的根的父亲所在的边双合并，同时更新满足条件的询问的答案。至于如何更新答案，我们在经典题目 [[NOIP 2013 提高组] 货车运输](https://www.luogu.com.cn/problem/P1967) 的第三篇题解中可以看到一个启发式合并的技巧。具体来说，就是把询问分别打在这两个点上，同时维护一个 $bel$ 数组，表示每个点当前属于哪个边双，这里我们不妨用并查集上的根节点代表这个边双。在合并两个边双时，我们扫描点数少的那个边双里的询问，看一下另一个点当前是否正好属于另一个边双，若是则更新这个询问的答案，否则把这个询问添加到大的那个边双的询问集合中。这样每个询问只会被扫描、合并 $O(\log n)$ 次。

至此我们已经完成了这道题，时间复杂度为 $O(m\log m+n\log n+q\log n)$，空间复杂度线性。

实现的时候注意区分并查集的根和边双在最小生成树上的根。

做完这题之后，再加上一些高妙的数据结构维护技巧，就可以完成开头那道黑题了。

代码里面的注释是我写错过的地方，需要调试的可以参考一下。
:::success[Code]
```cpp
#include<bits/stdc++.h> // 12:34
#define pii pair<int,int>
#define mk make_pair
#define pb push_back
using namespace std;
const int N=1005,M=5e5;
int n,m,q;
struct edge{
    int u,v,w,mark;
}e[M];
bool cmp(edge x,edge y){
    return x.w<y.w;
}
vector<int> dots[N];
vector<pii> qu[N];
int bel[N],root[N],ans[M+5]; // Q->N
struct DSU{
    int fa[N];
    void init(){
        for(int i=1;i<=n;i++) fa[i]=i;
    }
    int find(int x){
        if(fa[x]==x) return x;
        return fa[x]=find(fa[x]);
    }
}D1,D2;
vector<int> T[N];
int fa[N],dep[N];
void dfs(int u){
    dep[u]=dep[fa[u]]+1;
    for(int v:T[u]){
        if(v==fa[u]) continue;
        fa[v]=u;
        dfs(v);
    }
}
int merge(int v,int u,int w){
    if(dots[u].size()<dots[v].size()) swap(u,v);
    for(pii it:qu[v]){
        if(bel[it.first]==u) ans[it.second]=w;
        else qu[u].pb(it); //
    }
    D2.fa[v]=u;
    root[u]=(dep[root[v]]<dep[root[u]]?root[v]:root[u]);
    for(int it:dots[v]) bel[it]=u,dots[u].pb(it); // dots...(u)
    dots[v].clear(),qu[v].clear();
    return u;
}
int main(){
    ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
    cin>>n>>m;
    for(int i=1;i<=m;i++) cin>>e[i].u>>e[i].v>>e[i].w;
    sort(e+1,e+m+1,cmp);
    cin>>q;
    for(int i=1,u,v;i<=q;i++){
        cin>>u>>v;
        qu[u].pb(mk(v,i));
        qu[v].pb(mk(u,i));
        ans[i]=-1;
    }
    D1.init(),D2.init();
    for(int i=1,ru,rv;i<=m;i++){
        ru=D1.find(e[i].u),rv=D1.find(e[i].v);
        if(ru==rv) continue;
        D1.fa[ru]=rv;
        T[e[i].u].pb(e[i].v),T[e[i].v].pb(e[i].u); // u,v -> ru,rv
        e[i].mark=1;
    }
    dfs(1);
    for(int i=1;i<=n;i++) bel[i]=root[i]=i,dots[i].pb(i);
    for(int i=1,u,v;i<=m;i++){
        if(e[i].mark) continue;
        // cout<<e[i].u<<' '<<e[i].v<<'\n';
        u=D2.find(e[i].u),v=D2.find(e[i].v);
        if(u==v) continue;
        while(u!=v){
            if(dep[root[u]]<dep[root[v]]) swap(u,v);
            u=merge(u,D2.find(fa[root[u]]),e[i].w); // root[]
            v=D2.find(v);
        }
    }
    for(int i=1;i<=q;i++) cout<<ans[i]<<'\n';
    return 0;
} // 12:50 xie wan 14:34 guo
```
