:::::info[Hint 1]
观察题目在询问什么。本题应该往什么方向考虑？
::::success[Answer]
题目需要统计以某个点为一个端点的，满足特定条件的路径条数。可以考虑点分治。
::::
:::::

:::::info[Hint 2]
考虑当前分治重心 $u$。能否将路径满足的条件转化成一个只与路径端点相关，无需考虑路径中经过的点的条件？
::::success[Answer]
题目中给出的条件是，对于路径 $u \to v$ ，存在 $w \in \text{path}(u,v)$，$T_w \le \text{dis}(u,w)$。其中 $\text{dis}(u,v)$ 定义为路径 $u \to v$ 经过的边数。

但是这个条件不好用点分治做，我们不妨令 $val_i = \min\limits_{w \in \text{path}(i,u)} T_w - \text{dis}(w,u)$，$val'_i = \min\limits_{w \in \text{path}(i,u)} T_w - \text{dis}(i,w)$，则位于分治重心的两个不同子树的两点 $i,j$ 构成的路径 $i \to j$ 满足条件，当且仅当 $\text{dis}(i,u)+\text{dis}(u,j) \le D$ 且下面两个条件中至少一个成立：

- $val'_i \le 0$。这意味着一个满足 $T_w \le \text{dis}(i,w)$ 的 $w$ 位于 $i \to u$ 的路径上。

- $\text{dis}(i,u) \ge val_j$。这意味着一个满足 $T_w \le \text{dis}(i,w) = \text{dis}(i,u)+\text{dis}(u,w)$ 的 $w$ 位于 $u \to j$ 的路径上。

现在该条件仅与 $i,j$ 相关，且 $\text{dis}(i,u)$、$val$ 与 $val'$ 都能在一次 dfs 内方便地求出。
::::
:::::

:::::info[Hint 3]
如何使用数据结构维护上述条件？
::::success[Answer]
特殊处理 $val'_i \le 0$ 的条件。

将 $(\text{dis}(u,j),val_j)$ 看作平面上一个点 $(x,y)$，每次查询 $x \le D-\text{dis}(i,u)$ 且 $y \le \text{dis}(i,u)$ 的点的个数，这是一个经典的二维数点问题。

最终时间复杂度 $O(N \log^2 N)$。可能需要卡常。
::::
:::::

::::success[code]
```cpp
struct node{
    int x,dis,w,w_;
};
int lb(int x){
    return x&(-x);
}
struct BIT{
    int c[maxn],N;
    void init(int n){
        N=n;
        for(int i=1;i<=n;i++) c[i]=0;
    }
    void upd(int x,int k){
        for(;x<=N;x+=lb(x)) c[x]+=k;
    }
    int query(int x){
        int sum=0;
        for(;x;x-=lb(x)) sum+=c[x];
        return sum;
    }
}tr,tr_;
struct queries{
    int x,y,id;
};
struct CountPoint2D{
    int res[maxn],cnt1,cnt2;
    pii p[maxn];
    queries q[maxn];
    void init(int n){
        for(int i=1;i<=cnt2;i++) res[i]=0;
        cnt1=cnt2=0,tr.init(n+1);
    }
    void add(int x,int y){
        x++,y++,p[++cnt1]={x,y};
    }
    void addq(int x,int y){
        x++,y++,q[++cnt2]={x,y,cnt2};
    }
    void work(){
        int z=1;
        sort(p+1,p+cnt1+1),sort(q+1,q+cnt2+1,[](queries x1,queries x2){return x1.x==x2.x?x1.y<x2.y:x1.x<x2.x;});
        for(int i=1;i<=cnt2;i++){
            while(z<=cnt1&&p[z].fi<=q[i].x) tr.upd(p[z].sc,1),z++;
            res[q[i].id]+=tr.query(q[i].y);
        }
    }
}genshin;
int n,D,dis[maxn],a[maxn],res[maxn];
vector<int> g[maxn];
struct Centroid{
    int sz[maxn],szmax[maxn],s,rt,dis[maxn],val[maxn],val_[maxn],res[maxn],t[maxn];
    bitset<maxn> vis;
    vector<node> d,vec[maxn];
    void getsz(int u,int fa){
        sz[u]=1,szmax[u]=0;
        for(int v:g[u]){
            if(v!=fa&&!vis[v]) getsz(v,u),sz[u]+=sz[v],szmax[u]=max(szmax[u],sz[v]);
        }
        szmax[u]=max(szmax[u],s-sz[u]);
        if(szmax[rt]>szmax[u]) rt=u;
    }
    void getdis(int u,int fa){
        d.pb({u,dis[u],val[u],val_[u]});
        for(int v:g[u]) if(v!=fa&&!vis[v]) dis[v]=dis[u]+1,val[v]=min(val[u],a[v]-dis[v]),val_[v]=min(val_[u]-1,a[v]),getdis(v,u);
    }
    void calc(int u){
        int veccnt=0;
        for(int v:g[u]) if(!vis[v]) d.clear(),val[v]=a[v]-1,val_[v]=min(a[v],a[u]-1),dis[v]=1,getdis(v,u),vec[++veccnt]=d;
        int maxd=0,qcnt=0;
        for(int i=1;i<=veccnt;i++) for(node x:vec[i]) maxd=max(maxd,x.dis),tr_.upd(x.dis+1,1);
        genshin.init(maxd),tr_.upd(1,1);
        for(int i=1;i<=veccnt;i++) for(node x:vec[i]) if(x.w<=maxd) genshin.add(x.dis,max(0,x.w));
        if(a[u]<=maxd) genshin.add(0,a[u]);
        if(a[u]>0) genshin.addq(D,0);
        else res[u]+=tr_.query(D+1);
        for(int i=1;i<=veccnt;i++) for(node x:vec[i]){
            if(x.dis>D) continue;
            if(x.w_>0) genshin.addq(D-x.dis,x.dis);
            else res[x.x]+=tr_.query(D-x.dis+1);
        }
        genshin.work(),qcnt=0,tr_.upd(1,-1);
        for(int i=1;i<=veccnt;i++) for(node x:vec[i]) maxd=max(maxd,x.dis),tr_.upd(x.dis+1,-1);
        if(a[u]>0) res[u]+=genshin.res[++qcnt];
        for(int i=1;i<=veccnt;i++) for(node x:vec[i]) if(x.dis<=D&&x.w_>0) res[x.x]+=genshin.res[++qcnt];
        for(int i=1;i<=veccnt;i++){
            maxd=qcnt=0;
            for(node x:vec[i]) maxd=max(maxd,x.dis),tr_.upd(x.dis+1,1);
            genshin.init(maxd);
            for(node x:vec[i]) if(x.w<=maxd) genshin.add(x.dis,max(0,x.w));
            for(node x:vec[i]){
                if(x.dis>D) continue;
                if(x.w_>0) genshin.addq(D-x.dis,x.dis);
                else res[x.x]-=tr_.query(D-x.dis+1);
            }
            for(node x:vec[i]) maxd=max(maxd,x.dis),tr_.upd(x.dis+1,-1);
            genshin.work();
            for(node x:vec[i]) if(x.dis<=D&&x.w_>0) res[x.x]-=genshin.res[++qcnt];
        }
    }
    void dfs(int u){
        vis[u]=1,calc(u);
        for(int v:g[u]) if(!vis[v]) s=sz[v],rt=0,getsz(v,v),getsz(rt,rt),dfs(rt);
    }
    void work(){
        for(int i=1;i<=n;i++) vis[i]=0,szmax[i]=0;
        szmax[0]=1e9,rt=0,s=n,getsz(1,1),getsz(rt,rt),dfs(rt);
    }
}ds;
void solve(){
    n=read<int>(),D=read<int>(),tr_.init(n+1);
    pq<pii,vector<pii>,greater<pii> > q;
    for(int i=1;i<=n;i++) a[i]=read<int>();
    for(int i=1,u,v;i<n;i++) u=read<int>(),v=read<int>(),g[u].pb(v),g[v].pb(u);
    ds.work();
    for(int i=1;i<=n;i++) print(ds.res[i],'\n');
}
```
