原题即对每条边求最大的边权使得其在最小生成树上。

先跑一遍最小生成树。对于一条非树边 $(u,v)$，他需要替代一条树上 $u$ 到 $v$ 的边，因此他的权值最大可以取到树上 $u$ 到 $v$ 的最大边权，再大就不能替代。这一部分可以倍增实现。

对于一条树边，他不能被另一条非树边替代，即这个点最大可以取到所有覆盖这条边的非树边的权值最小值，再大就会被替代。特别地，若没有非树边覆盖了这条边，则这条边的权值可以取到 $10^9$。这一部分可以树上差分，用优先队列维护，延迟删除+启发式合并。

时间复杂度 $O((n+m)\log n+m\log^2m)$，空间复杂度 $O(n\log n)$，可以通过。
:::success[code]
```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=1e5+5,LG=17,M=4e5+5,inf=1e9;
struct Node{
    int u,v,w,id;bool f;
}e[M];
int n,m,dep[N],anc[N][LG],fa[N],maxx[N][LG];
int res[M];
vector<pair<int,int>>g[N];
#define T int,vector<int>,greater<int>
priority_queue<T>add[N],del[N];
int find(int x){return x==fa[x]?x:fa[x]=find(fa[x]);}
void init(){
    sort(e+1,e+m+1,[](Node a,Node b){return a.w<b.w;});
    for(int i=1;i<=n;i++) fa[i]=i;
    for(int i=1;i<=m;i++){
        int u=e[i].u,v=e[i].v;
        int fu=find(u),fv=find(v);
        if(fu==fv) continue ;
        g[u].push_back(make_pair(v,i));
        g[v].push_back(make_pair(u,i));
        fa[fu]=fv,e[i].f=1;
    }
}
void dfs(int x,int fa,int i){
    dep[x]=dep[fa]+1,anc[x][0]=fa,maxx[x][0]=e[i].w;
    for(int i=1;i<LG;i++) anc[x][i]=anc[anc[x][i-1]][i-1],maxx[x][i]=max(maxx[x][i-1],maxx[anc[x][i-1]][i-1]);
    for(auto [y,t]:g[x]) if(y!=fa) dfs(y,x,t);
}
#define jump(a,i) res=max(res,maxx[a][i]),a=anc[a][i]
pair<int,int>LCA(int x,int y){
    if(dep[x]<dep[y]) swap(x,y);
    int p=dep[x]-dep[y],res=0;
    for(int i=0;i<LG;i++) if((p>>i)&1) jump(x,i);
    if(x==y) return make_pair(x,res);
    for(int i=LG-1;~i;i--) if(anc[x][i]!=anc[y][i]) jump(x,i),jump(y,i);
    jump(x,0),jump(y,0);
    return make_pair(x,res);
}
void push(priority_queue<T>&x,priority_queue<T>&y){
    if(x.size()<y.size()) swap(x,y);
    while(!y.empty()) x.push(y.top()),y.pop();
    priority_queue<T>().swap(y);
}
void Gans(int x,int fa,int i){
    for(auto [y,t]:g[x]) if(y!=fa) Gans(y,x,t),push(add[x],add[y]),push(del[x],del[y]);
    while(!del[x].empty()&&del[x].top()==add[x].top()) add[x].pop(),del[x].pop();
    res[e[i].id]=(add[x].empty()?inf:add[x].top());
}
void solve(){
    init();
    dfs(1,0,0);
    for(int i=1;i<=m;i++){
        int u=e[i].u,v=e[i].v,w=e[i].w;
        auto [lca,d]=LCA(u,v);
        if(!e[i].f) res[e[i].id]=d,add[u].push(w),add[v].push(w),del[lca].push(w),del[lca].push(w);
    }
    Gans(1,0,0);
}
signed main(){
    // freopen(".in","r",stdin);
    // freopen(".out","w",stdout);
    ios::sync_with_stdio(0);
    cin.tie(0);
    cin>>n>>m;
    for(int i=1;i<=m;i++){
        int u,v,w;cin>>u>>v>>w;
        e[i]=Node{u,v,w,i,0};
    }
    solve();
    for(int i=1;i<=m;i++) cout<<res[i]<<'\n';
    return 0;
}
```
:::
