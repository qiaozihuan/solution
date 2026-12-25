# Sol
本题的关键性质在于边权足够小，提醒我们枚举答案。

枚举答案之后，一个显然的想法是加入所有边权不超过答案的边并判定连通性。那么并查集就可以解决这个问题。

考虑题目中的动态建边删边和上面分析的连通性问题，那么就是一个很典的东西，线段树分治即可，把每条边挂在相应存在时间上，如果边权不超过当前枚举的答案就并查集上连边。回溯前撤销连边，可撤销并查集，做完了。

# Code
```cpp
int n,q,m,c;

struct node{
    int x,y,v;
}ns[N];
int be[N];
map<pii,int> mp;
int id[N];
pii qs[N];
int ans[N];

stack<pii> stk;
struct DSU{
    int fa[N],rk[N];
    inline void init(){rep(i,1,n)fa[i]=i,rk[i]=1;}
    inline int find(int x){if(fa[x]!=x)return find(fa[x]);return x;}
    inline void merge(int a,int b){
        a=find(a),b=find(b);
        if(rk[a]>rk[b])swap(a,b);
        fa[a]=b;stk.push({a,rk[b]});
        if(rk[a]==rk[b])++rk[b];
    }
    inline bool same(int a,int b){return find(a)==find(b);}
}dsu;

struct segment{
    vec<node> dat[N<<2];
    void insert(int lq,int rq,node v,int x=1,int l=1,int r=q){
        if(lq<=l&&r<=rq)return dat[x].pub(v);
        int m=l+r>>1;
        if(lq<=m)insert(lq,rq,v,x<<1,l,m);
        if(m<rq)insert(lq,rq,v,x<<1|1,m+1,r);
    }
    void query(int V,int x=1,int l=1,int r=q){
        int cnt=0;
        for(auto i:dat[x])if(i.v<=V)dsu.merge(i.x,i.y),++cnt;
        if(l!=r){
            int m=l+r>>1;
            query(V,x<<1,l,m);
            query(V,x<<1|1,m+1,r);
        }else if(id[l]&&dsu.same(qs[id[l]].fir,qs[id[l]].sec))chmin(ans[id[l]],V);
        while(cnt--){
            auto tp=stk.top();stk.pop();
            dsu.rk[dsu.fa[tp.fir]]=tp.sec;
            dsu.fa[tp.fir]=tp.fir;
        }
    }
}seg;

inline void Main(){
    read(n,q);
    rep(i,1,q){
        int op;read(op);
        if(op==0){
            ++m;
            read(ns[m].x,ns[m].y,ns[m].v);
            if(ns[m].x>ns[m].y)swap(ns[m].x,ns[m].y);
            mp[{ns[m].x,ns[m].y}]=m;
            be[m]=i;
        }
        if(op==1){
            int x,y;read(x,y);
            if(x>y)swap(x,y);
            int e=mp[{x,y}];
            seg.insert(be[e],i-1,ns[e]);
            be[e]=0;
        }
        if(op==2){
            ++c;
            read(qs[c].fir,qs[c].sec);
            id[i]=c;
        }
    }
    rep(i,1,m)if(be[i])seg.insert(be[i],q,ns[i]);
    rep(i,1,c)ans[i]=inf;
    dsu.init();
    rep(i,0,10)seg.query(i);
    rep(i,1,c)put(ans[i]<inf?ans[i]:-1);
}
```
