## 思路

可以考虑将决策拆为两个部分：先从起点爬到某一个点，然后再走均比这个点高度小的点到达终点。

不难发现，如果操作次数固定，我们从起点爬到的某一个点的高度一定是越高越好。

那么考虑双指针+并查集维护每一个点操作一次所能到达的最高的点，再进行倍增预处理出每个点操作 $2^i$ 次能到达的最高点。

对于询问我们也进行倍增，考虑判断一个 $2^i$ 是否合法等价于当前所在点跳 $2^i$ 次到达的最高点能否到达终点，直接通过最小生成树上两点之间路径 $\max$ 即可维护。

## code

```
int n,m,q,l,res[maxn],f[maxn][20],dep[maxn],t[maxn];
vector<int> a[maxn],vis[maxn];
pii p[maxn];
vector<int> g[maxn];
int idx(int x,int y){
    return (x-1)*m+y;
}
struct Dsu{
    int f[maxn];
    pii id[maxn];
    void init(int n){
        for(int i=1;i<=n;i++) f[i]=i;
    }
    int find(int x){
        if(f[x]!=x) f[x]=find(f[x]);
        return f[x];
    }
    void merge(int u,int v){
        int fu=find(u),fv=find(v);
        if(fu!=fv){
            if(a[id[fu].fi][id[fu].sc]>a[id[fv].fi][id[fv].sc]) id[fv]=id[fu];
            f[fu]=fv;
        }
    }
    bool chk(int u,int v){
        return find(u)==find(v);
    }
    int gt(int x,int y){
        int fx=find(idx(x,y));
        return idx(id[fx].fi,id[fx].sc);
    }
}d;
struct edge{
    int u,v,w;
};
struct Kruskal{
    vector<pii> g[maxn];
    vector<edge> vec;
    Dsu d;
    int dep[maxn],f[maxn][20],maxx[maxn][20];
    void adde(int u,int v,int w){
        vec.pb({u,v,w});
    }
    void dfs(int u,int fa){
        f[u][0]=fa,dep[u]=dep[fa]+1;
        for(int i=1;i<=19;i++) maxx[u][i]=max(maxx[u][i-1],maxx[f[u][i-1]][i-1]),f[u][i]=f[f[u][i-1]][i-1];
        for(pii p:g[u]) if(p.fi!=fa) maxx[p.fi][0]=p.sc,dfs(p.fi,u);
    }
    int query(int u,int v){
        if(dep[u]<dep[v]) swap(u,v);
        int d=dep[u]-dep[v],res=0;
        for(int i=19;~i;i--) if(d&(1<<i)) res=max(res,maxx[u][i]),u=f[u][i];
        if(u==v) return res;
        for(int i=19;~i;i--) if(f[u][i]!=f[v][i]){
            // output(u),cout<<"->",output(f[u][i]),cout<<endl;
            // output(v),cout<<"->",output(f[v][i]),cout<<endl;
            res=max({res,maxx[u][i],maxx[v][i]}),u=f[u][i],v=f[v][i];
        }
        res=max({res,maxx[u][0],maxx[v][0]});
        return res;
    }
    void work(){
        sort(vec.begin(),vec.end(),[](edge x1,edge x2){return x1.w<x2.w;});
        d.init(n*m);
        for(int i=1;i<=n;i++){
            for(int j=1;j<=m;j++) d.id[idx(i,j)]={i,j};
        }
        for(edge e:vec){
            if(!d.chk(e.u,e.v)){
                g[e.u].pb({e.v,e.w}),g[e.v].pb({e.u,e.w});
                d.merge(e.u,e.v);
            }
        }
        dfs(1,1);
        // for(int i=1;i<=n*m;i++){
        //     for(int j=1;j<=19;j++) cout<<f[i][j]<<" ";
        //     cout<<endl;
        // }
    }
}kruskal;
int dx[]={0,1,0,-1,0};
int dy[]={0,0,1,0,-1};
void add(int x,int y){
    vis[x][y]=1;
    for(int i=1;i<=4;i++){
        int nx=x+dx[i],ny=y+dy[i];
        if(nx>0&&ny>0&&nx<=n&&ny<=m&&vis[nx][ny]) d.merge(idx(x,y),idx(nx,ny));
    }
}
void dfs(int u,int fa){
    f[u][0]=fa,dep[u]=dep[fa]+1;
    for(int i=1;i<=19;i++) f[u][i]=f[f[u][i-1]][i-1];
    for(int v:g[u]) dfs(v,u),d.merge(u,v);
}
int lca(int u,int v){
    if(dep[u]<dep[v]) swap(u,v);
    int d=dep[u]-dep[v];
    for(int i=19;~i;i--) if(d&(1<<i)) u=f[u][i];
    if(u==v) return u;
    for(int i=19;~i;i--) if(f[u][i]!=f[v][i]) u=f[u][i],v=f[v][i];
    return f[u][0];
}
void solve(){
    cin>>n>>m>>l,d.init(n*m);
    for(int i=1;i<=n;i++){
        a[i].resize(m+1),vis[i].resize(m+1);
        for(int j=1;j<=m;j++) cin>>a[i][j];
    }
    for(int i=1;i<=n;i++){
        for(int j=1;j<=m;j++) p[idx(i,j)]={i,j},d.id[idx(i,j)]={i,j};
    }
    sort(p+1,p+n*m+1,[](pii x1,pii x2){return a[x1.fi][x1.sc]<a[x2.fi][x2.sc];});
    int z=1;
    for(int i=1;i<=n*m;i++){
        while(z<=n*m&&a[p[z].fi][p[z].sc]<=a[p[i].fi][p[i].sc]+l){
            add(p[z].fi,p[z].sc),z++;
        }
        int k=d.gt(p[i].fi,p[i].sc),kx=idx(p[i].fi,p[i].sc);
        if(k!=kx) g[k].pb(kx),f[kx][0]=k;
    }
    d.init(n*m);
    for(int i=1;i<=n*m;i++) if(!f[i][0]) dfs(i,i);
    for(int i=1;i<=n;i++){
        for(int j=1;j<=m;j++){
            if(i<n) kruskal.adde(idx(i,j),idx(i+1,j),max(a[i][j],a[i+1][j]));
            if(j<m) kruskal.adde(idx(i,j),idx(i,j+1),max(a[i][j],a[i][j+1]));
        }
    }
    kruskal.work();
    cin>>q;
    while(q--){
        int x,y,x_,y_,u,v,val;
        cin>>x>>y>>x_>>y_,u=idx(x,y),v=idx(x_,y_);
        int res=1,flg=0;
        for(int i=19;~i;i--){
            if(!f[u][i]) continue;
            int val=a[(f[u][i]-1)/m+1][(f[u][i]-1)%m+1];
            if(kruskal.query(f[u][i],v)>val) u=f[u][i],res+=(1<<i);
        }
        cout<<(res>n*m?-1:res)<<endl;
    }
}
```
