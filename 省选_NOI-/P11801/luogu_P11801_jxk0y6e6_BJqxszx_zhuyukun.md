考虑一个贪心：首先我们从 $s$ 把不大于 $s$ 的点全走了，形成一个连通块，接下来，走到一个与连通块直接相连的最大点，并使答案加 $1$。

我们设 $u$ 进行上述操作需要走到与连通块直接相连的最大点是 $v$，则我们可以连边 $(v,u)$。容易发现这会形成一棵树。

具体描述一下这部分怎么求 $v$。我们维护并查集，记录直接连接此集合的最大点。从小到大枚举 $i$，枚举与它相连的点 $j$，若 $j<i$，则合并这两个集合；否则更新 $i$ 的答案。

在这棵树上暴力跳 $s$ 的父亲 $f$，直到 $s,t$ 可以不增加答案走到。可以倍增加速。

考虑如何判断 $s,t$ 能否不增加答案地走到。如果存在一条路径，使得经过的所有点均不超过 $f$，则可以跳。我们使用 kruskal 重构树，搭配树链剖分求 LCA 即可。

时间复杂度：$O((n+q)\log n+m\log m)$。

Code:
```cpp
#include<bits/stdc++.h>
using namespace std;
const int MAXN=5e5+55;
struct edges{
    int u,v,w;
    edges(const int &A=0,const int &B=0,const int &C=0):u(A),v(B),w(C){}
    bool operator<(const edges &oth)const{
        return w<oth.w;
    }
};
int n,m,q,u,v,tot;
int a[MAXN<<1],maxd[MAXN],par[MAXN<<1],siz[MAXN<<1],de[MAXN<<1],hson[MAXN<<1],tp[MAXN<<1],fa[MAXN<<1],ju[20][MAXN];
edges e[MAXN];
vector<int> adj[MAXN],adj2[MAXN],adj3[MAXN<<1];
void init(){
    for(int i=1;i<=n<<1;i++) par[i]=i;
    return;
}
int sfind(const int &x){return par[x]==x?x:par[x]=sfind(par[x]);}
void smerge(int x,int y){
    x=sfind(x),y=sfind(y);
    if(x==y) return;
    par[y]=x;
    maxd[x]=max(maxd[y],maxd[x]);
    return;
}
void kruskal(){//kruskal重构树
    tot=n;
    sort(e+1,e+1+m);
    init();
    for(int i=1;i<=m;i++){
        e[i].u=sfind(e[i].u);
        e[i].v=sfind(e[i].v);
        if(e[i].u==e[i].v) continue;
        a[++tot]=max(a[e[i].u],a[e[i].v]);
        adj3[tot].push_back(e[i].u);
        adj3[tot].push_back(e[i].v);
        par[e[i].u]=par[e[i].v]=tot;
    }
    return;
}
void dfs(const int &u,const int &fath){//对答案倍增
    ju[0][u]=fath;
    for(int i=1;i<=19;i++) ju[i][u]=ju[i-1][ju[i-1][u]];
    for(auto &i:adj[u]) dfs(i,u);
    return;
}
void dfs1(const int &u,const int &fath){//树剖求LCA
    fa[u]=fath;
    siz[u]=1;
    de[u]=de[fath]+1;
    for(auto &i:adj3[u]){
        dfs1(i,u);
        siz[u]+=siz[i];
        if(siz[i]>=siz[hson[u]]) hson[u]=i;
    }
    return;
}
void dfs2(const int &u,const int &top){
    tp[u]=top;
    if(hson[u]) dfs2(hson[u],top);
    for(auto &i:adj3[u]) if(i!=hson[u]) dfs2(i,i);
    return;
}
int lca(int u,int v){
    while(tp[u]!=tp[v]){
        if(de[tp[u]]<de[tp[v]]) swap(u,v);
        u=fa[tp[u]];
    }
    if(de[u]<de[v]) return u;
    return v;
}
int query(int u,const int &v){//求答案
    int res=0,t=a[lca(u,v)];
    if(u>=t) return 1;
    for(int i=19;i>=0;i--){
        if(ju[i][u]==0) continue;
        if(ju[i][u]<t){
            res|=1<<i;
            u=ju[i][u];
        }
    }
    return res+2;
}
int main(){
    ios::sync_with_stdio(false);
    cin.tie(0);
    cout.tie(0);
    cin>>n>>m>>q;
    for(int i=1;i<=n;i++) a[i]=maxd[i]=i;
    for(int i=1;i<=m;i++){
        cin>>u>>v;
        e[i]=edges(u,v,max(u,v));
        if(u!=v){
            adj2[u].push_back(v);
            adj2[v].push_back(u);
        }
    }
    init();
    for(int i=1;i<=n;i++){
        for(auto &j:adj2[i]){
            if(j<i) smerge(i,j);
            else maxd[sfind(i)]=max(j,maxd[sfind(i)]);
        }
        maxd[i]=maxd[sfind(i)];
    }
    for(int i=1;i<=n;i++) if(maxd[i]!=i) adj[maxd[i]].push_back(i);
    kruskal();
    dfs(n,0);
    dfs1(tot,0);
    dfs2(tot,tot);
    while(q--){
        cin>>u>>v;
        cout<<query(u,v)<<'\n';
    }
    return 0;
}
```
