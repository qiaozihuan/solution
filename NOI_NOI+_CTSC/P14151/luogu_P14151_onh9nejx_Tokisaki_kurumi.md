# [P14151](https://www.luogu.com.cn/problem/P14151)

题意：求删掉每条边后的最短路。

思路：这种题都有 inf 倍经验了。来一篇 $O(n\log n)$ 的题解。首先依据典题经验建出最短路树，然后考虑每条不在最短路上的边对哪些在最短路上的边有影响，使得删掉那些边后的最短路可能会是那条路径。
![](https://cdn.luogu.com.cn/upload/image_hosting/d7tyc3ws.png)

类似于上图，我们会对两个有叉的边有贡献，于是我们开一颗线段树，对最短路树 $x,y$ 的 $lca$ 处产生影响，然后用并查集维护就做完了。

#### code
```cpp
int n,m;
int fa[N];
int find(int x){
    if(x==fa[x]) return x;
    return fa[x]=find(fa[x]);
}
ll dis[2][N];
int pre[N];
bool vis[N];
ll ans[N];
int pos[N];
int t[N];
struct node{
    ll dis;
    int pos;
    bool operator <(const node& b)const{
        return dis>b.dis;
    }
}; 
vector<tuple<int,int,int>> e[N];
inline void add(int u,int v,int w,int id){
    e[u].pb(v,w,id);
    e[v].pb(u,w,id);
}
inline void dij(int s,int opt){
    fillbig(dis[opt]);
    dis[opt][s]=0;
    fill0(vis);
    fill0(pre);
    fill0(t);
    priority_queue<node> q;
    q.push({0,s});
    while(!q.empty()){
        int u=q.top().pos;
        q.pop();
        if(vis[u]) continue;
        vis[u]=1;
        for(auto [v,w,id]:e[u]){
            if(dis[opt][v]>dis[opt][u]+w){
                dis[opt][v]=dis[opt][u]+w;
                pre[v]=u;
                t[v]=id;
                q.push({dis[opt][v],v});
            }
        }
    }
}
int num[N],tot;
struct segtree{
    struct tree{
        int l,r;
        ll tag;
    }t[N<<2];
    #define ls(p) (p<<1)
    #define rs(p) (p<<1|1)
    void build(int p,int l,int r){
        t[p].tag=inf,t[p].l=l,t[p].r=r;
        if(l==r) return;
        int mid=l+r>>1;
        build(ls(p),l,mid);
        build(rs(p),mid+1,r);
    }
    void change(int p,int l,int r,ll v){
        if(l<=t[p].l&&r>=t[p].r){
            t[p].tag=min(t[p].tag,v);
            return;
        }
        int mid=t[p].l+t[p].r>>1;
        if(l<=mid) change(ls(p),l,r,v);
        if(r>mid) change(rs(p),l,r,v);
    }
    ll query(int p,int pos){
        if(t[p].l==t[p].r) return t[p].tag;
        int mid=t[p].l+t[p].r>>1;
        if(pos<=mid) return min(t[p].tag,query(ls(p),pos));
        return min(t[p].tag,query(rs(p),pos));
    }
}BIT;
inline void solve(){
    read(n,m);
    for(int i=1;i<=m;++i){
        int u,v,w;
        read(u,v,w);
        add(u,v,w,i);
    }
    dij(n,0);
    dij(1,1);
    for(int i=1;i<=n;++i) fa[i]=pre[i];
    fill0(vis);
    for(int i=n;i;i=pre[i]){
        num[i]=++tot;
        fa[i]=i;
        vis[t[i]]=1;
        pos[tot]=t[i];
    }
    
    BIT.build(1,1,tot);
    for(int i=1;i<=n;++i){
        for(auto [to,w,id]:e[i]){
            if(!vis[id]){
                int x=num[find(i)],y=num[find(to)];
                if(x==y) continue;
                if(x>y) swap(x,y);
                BIT.change(1,x+1,y,w+dis[0][i]+dis[1][to]);
            }
        }
    }
    for(int i=1;i<tot;++i){
        ans[pos[i]]=BIT.query(1,i+1);
    }
    for(int i=1;i<=m;++i){
        if(ans[i]==0) ans[i]=dis[1][n];
        if(ans[i]>=inf) ans[i]=-1;
        if(ans[i]==-1){
            cout<<"T_T";
        }else write(ans[i]);
        putchar('\n');
    }
}
```
