对于每条路，它的代价可以按速度分成 $3$ 段：速度在 $[0,v_i]$ 的花费为 $0$，速度在 $(v_i,s_i]$ 的花费为 $c_i$，速度在 $(s_i,+ \infty)$ 的花费为 $+\infty$。

于是对每个询问，在二分出一个 $ans$ 后，只需要求出 $x \rightarrow y$ 的路径上的边在速度为 $ans$ 时的权值和即可判断。路径可以考虑差分，转化成求 $x$ 到根、$y$ 到根经过的边权和减去 $2$ 倍的 $lca(x,y)$ 到根经过的边权和。

现在只要能快速查询某一速度下某个点到根的路径上的边权和即可，容易用可持久化线段树维护。在外面二分每次询问是 $O(\log^2 n)$ 的，对点这一维可持久化，线段树的下标表示速度，利用权值和可减，即可在线段树上二分。~~虽然这题 log^3 也能过~~

时间复杂度 $O((n + q) \log n)$，多维护一点信息也可以不开 `__int128`，（甚至空间还更小）。

```cpp
#include <bits/stdc++.h>

using namespace std;
using ll=long long;
using LL=__int128_t;

constexpr int MAXN=1e5+10;
constexpr ll inf=0x3f3f3f3f3f3f3f3f;

struct Node {
    Node() {l=r=sum=0;}
    int l,r; LL sum;
};

struct SegTree {
    SegTree() {t.emplace_back(); tot=0;}
    vector<Node> t;
    int tot,rt[MAXN];
    int clone(int k) {return t.emplace_back(t[k]),t.size()-1;}
    void pushup(int k) {t[k].sum=t[t[k].l].sum+t[t[k].r].sum;}
    void modify(int k,int l,int r,int x,LL v) {
        if(l==r) {t[k].sum+=v; return;}
        int mid=(l+r)>>1;
        if(x<=mid) modify(t[k].l=clone(t[k].l),l,mid,x,v);
        else modify(t[k].r=clone(t[k].r),mid+1,r,x,v);
        pushup(k);
    }
    int query(int kx,int ky,int kl,int l,int r,LL lim) {
        if(l==r) return lim>=t[kx].sum+t[ky].sum-t[kl].sum*2?l:l-1;
        LL suml=t[t[kx].l].sum+t[t[ky].l].sum-t[t[kl].l].sum*2; int mid=(l+r)>>1;
        if(suml<=lim) return query(t[kx].r,t[ky].r,t[kl].r,mid+1,r,lim-suml);
        return query(t[kx].l,t[ky].l,t[kl].l,l,mid,lim);
    }
}t;

template<typename T,size_t size> struct STb {
    T v[__lg(size)+1][size+1];
    int lim;
    STb() {lim=0;}
    virtual bool cmp(const T &a,const T &b) const=0;
    T choose(const T &a,const T &b) const {return cmp(a,b)?a:b;}
    void init(const int n,const T *val) {
        lim=__lg(n); memcpy(v[0],val,sizeof(T)*(n+1));
        for(int i=1;i<=lim;++i) {
            for(int j=1;j+(1<<(i-1))<=n;++j) v[i][j]=choose(v[i-1][j],v[i-1][j+(1<<(i-1))]);
        }
    }
    T query(const int l,const int r) const {
        int layer=__lg(r-l+1); return choose(v[layer][l],v[layer][r-(1<<layer)+1]);
    }
};

int dcnt,dfn[MAXN],rev[MAXN],val[MAXN*2],cnt;

struct RMQ:public STb<int,MAXN> {
    bool cmp(const int &a,const int &b) const override {return dfn[a]<dfn[b];}
}rmq;

int lca(int x,int y) {
    if(x==y) return x;
    if(dfn[x]>dfn[y]) swap(x,y);
    return rmq.query(dfn[x]+1,dfn[y]);
}

vector<tuple<int,int,int,int,int>> e;
vector<tuple<int,int,int,int>> g[MAXN];
int n,q;

void dfs(int u,int fa) {
    dfn[u]=++dcnt; rev[dcnt]=fa;
    for(auto [v,vv,c,s]:g[u]) {
        if(v==fa) continue;
        t.rt[v]=t.clone(t.rt[u]);
        t.modify(t.rt[v],1,cnt,vv+1,c); t.modify(t.rt[v],1,cnt,s+1,inf);
        dfs(v,u);
    }
}

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr); cout.tie(nullptr);

    cin>>n; e.resize(n-1);
    for(auto &[x,y,v,c,s]:e) cin>>x>>y>>v>>c>>s,val[++cnt]=v,val[++cnt]=s;
    sort(val+1,val+cnt+1); cnt=unique(val+1,val+cnt+1)-val-1;
    for(auto &[x,y,v,c,s]:e) {
        v=lower_bound(val+1,val+cnt+1,v)-val;
        s=lower_bound(val+1,val+cnt+1,s)-val;
        g[x].emplace_back(y,v,c,s); g[y].emplace_back(x,v,c,s);
    }

    t.rt[1]=t.clone(0); dfs(1,0); rmq.init(n,rev);

    cin>>q;
    while(q--) {
        int x,y,l; ll lim; cin>>x>>y>>lim; l=lca(x,y);
        cout<<val[t.query(t.rt[x],t.rt[y],t.rt[l],1,cnt,lim)]<<"\n";
    }

    return 0;
}
```
