为什么我不知道平面图经典结论/ll。

假设我们知道每条边断掉的时间，那么我们可以建出 Kruskal 重构树。

先换个式子 $|z|\le \sqrt{l^2-d^2}$，$d$ 为初始距离，这个根号向下取整就好了。

B 性质还是有启发性，直接转化成树上邻域问题，拿棵线段树乱搞就做完了，但是我们一般图可能有多个父亲啊，这咋办。

> **没有两条线段相交**。

也就是说这是个平面图啊，我们知道（其实我做到这道题时才知道的啊）：

> 平面图最小度数 $\le 5$。

那么我们可以直接拓扑，让度数小的点成为儿子，那么一个点最多有 5 个父亲，那么可以做到 $O(n\log n)$。

::::success[code]
```cpp
#include<bits/stdc++.h>
#include<bits/extc++.h>
#define ll long long
#define ull unsigned long long
#define rep(i,l,r) for(int i=(l);i<=(r);i++)
#define dep(i,r,l) for(int i=(r);i>=(l);i--)
#define pii pair<int,int>
#define fi first
#define se second
namespace I_O {
#define IOSIZE 100000
    char ibuf[IOSIZE], obuf[IOSIZE], *p1 = ibuf, *p2 = ibuf, *p3 = obuf;
#define getchar() ((p1==p2)and(p2=(p1=ibuf)+fread(ibuf,1,IOSIZE,stdin),p1==p2)?(EOF):(*p1++))
#define putchar(x) ((p3==obuf+IOSIZE)&&(fwrite(obuf,p3-obuf,1,stdout),p3=obuf),*p3++=x)
#define isdigit(ch) (ch>47&&ch<58)
#define isspace(ch) (ch<33)
    template<typename T> inline T read() { T s = 0; int w = 1; char ch; while (ch = getchar(), !isdigit(ch) and (ch != EOF)) if (ch == '-') w = -1; if (ch == EOF) return false; while (isdigit(ch)) s = s * 10 + ch - 48, ch = getchar(); return s * w; }
    template<typename T> inline bool read(T &s) { s = 0; int w = 1; char ch; while (ch = getchar(), !isdigit(ch) and (ch != EOF)) if (ch == '-') w = -1; if (ch == EOF) return false; while (isdigit(ch)) s = s * 10 + ch - 48, ch = getchar(); return s *= w, true; }
    inline bool read(double &x){x=0.0;int w = 1;double y=0.1;char ch=getchar(); for(;!isdigit(ch) and (ch != EOF);ch=getchar()) if(ch=='-') w=-1;if (ch == EOF) return false; for(;isdigit(ch);ch=getchar()) x=x*10+(ch^48);if(ch!='.'){x*=w;return true;} for(ch=getchar();isdigit(ch);ch=getchar(),y/=10) x+=y*(ch-48);x*=w;return true;}
    template<typename T> inline void put(T x) { if (x < 0) putchar('-'), x = -x; if (x > 9) put(x / 10); putchar(x % 10 + 48); }
    inline bool read(char &s) { while (s = getchar(), isspace(s)); return true; }
    inline bool read(char *s) { char ch; while (ch = getchar(), isspace(ch)); if (ch == EOF) return false; while (!isspace(ch)) *s++ = ch, ch = getchar(); *s = '\000'; return true; }
    inline void put(char x) { putchar(x); }
    inline void put(char *x) { while (*x) putchar(*x++); }
    inline void put(const char *x) { for (int i = 0; x[i]; i++) putchar(x[i]); }
    inline bool read(std::string& s) { s = ""; char ch; while (ch = getchar(), isspace(ch)); if (ch == EOF) return false; while (!isspace(ch)) s += ch, ch = getchar(); return true; }
    inline void put(std::string x) { for (int i = 0, n = x.size(); i < n; i++) putchar(x[i]); }
    inline bool read(bool &b) { char ch; while(ch=getchar(), isspace(ch)); b=ch^48; return true; }
    inline void put(bool b) { putchar(b+48); }
    template<typename T, typename... T1> inline int read(T& a, T1&... other) { return read(a) + read(other...); }
    template<typename T, typename... T1> inline void put(T a, T1... other) { put(a), put(other...); }
#ifndef debug
    struct Fast_IO { ~Fast_IO() { fwrite(obuf, p3 - obuf, 1, stdout); } } io;
    template<typename T> Fast_IO& operator >> (Fast_IO &io, T &b) { return read(b), io; }
    template<typename T> Fast_IO& operator << (Fast_IO &io, T b) { return put(b), io; }
#define cout io
#define cin io
#endif
} using namespace I_O;
using namespace std;
const int N=2e6+15,mod=1e9+7,inf=1e9;const ll INF=1e15;

bool Mst;

int n,m,k,q,f[N],w[N];ll h[N];
pii a[N];
struct edge{
    int u,v,l,t;
}e[N];
int tot,idx,fa[N],sz[N],son[N],deep[N],top[N],d[N],p[N];
vector<int> tr[N];
vector<pii> fat[N];
int rt[N];
struct tree{
    int L,R,id1,id2;ll v1,v2,f;
}t[N*20];
vector<pii> g[N];
int du[N];bool vis[N];

inline void up(int u){
    t[u].v1=max(t[t[u].L].v1,t[t[u].R].v1);
    if(t[u].v1==t[t[u].L].v1) t[u].id1=t[t[u].L].id1;else t[u].id1=t[t[u].R].id1;
    t[u].v2=max(t[t[u].L].v2,t[t[u].R].v2);
    if(t[u].v2==t[t[u].L].v2) t[u].id2=t[t[u].L].id2;else t[u].id2=t[t[u].R].id2;
}

inline void down(int u){
    if(!t[u].f) return ;
    t[t[u].L].v1+=t[u].f,t[t[u].R].v1+=t[u].f;
    t[t[u].L].v2-=t[u].f,t[t[u].R].v2-=t[u].f;
    t[t[u].L].f+=t[u].f,t[t[u].R].f+=t[u].f;
    t[u].f=0;
}

int U;

void build(int&u,int l,int r){
    u=++tot;
    t[u].v1=t[u].v2=t[u].f=0;
    if(l>r) return ;
    if(l==r){t[u].v1=t[u].v2=-e[tr[U][l-1]].l,t[u].id1=t[u].id2=l;return ;}
    int mid=(l+r)>>1;
    build(t[u].L,l,mid),build(t[u].R,mid+1,r);
    up(u);
}

void update(int u,int l,int r,int ql,int qr,ll v){
    if(l>r) return ;
    if(ql<=l&&r<=qr){
        t[u].v1+=v,t[u].v2-=v,t[u].f+=v;
        return ;
    }
    down(u);
    int mid=(l+r)>>1;
    if(ql<=mid) update(t[u].L,l,mid,ql,qr,v);
    if(qr>mid) update(t[u].R,mid+1,r,ql,qr,v);
    up(u);
}

void update(int u,int l,int r,int x,ll v){
    if(l>r) return ;
    if(l==r){
        t[u].v1=t[u].v2=v;
        return ;
    }
    down(u);
    int mid=(l+r)>>1;
    if(x<=mid) update(t[u].L,l,mid,x,v);
    else update(t[u].R,mid+1,r,x,v);
    up(u);
}

inline ll ABS(ll x){return x<0?-x:x;}

int find(int x){return x==f[x]?x:f[x]=find(f[x]);}

void dfs_(int u,int tf){
    deep[u]=deep[fa[u]]+1,top[u]=tf;
    if(son[u]) dfs_(son[u],tf);
}

inline int LCA(int u,int v){
    while(top[u]!=top[v]){
        if(deep[top[u]]<deep[top[v]]) swap(u,v);
        u=fa[top[u]];
    }
    return deep[u]<deep[v]?u:v;
}


void solve(){
    cin>>n;tot=0;
    rep(i,1,n) g[i].clear(),tr[i].clear(),p[i]=0,vis[i]=0,h[i]=0,f[i]=i,rt[i]=0,d[i]=0,du[i]=0,fat[i].clear();
    rep(i,1,n) cin>>a[i].fi>>a[i].se;
    cin>>m;
    rep(i,1,m){
        cin>>e[i].u>>e[i].v>>e[i].l;e[i].t=inf;
        du[e[i].u]++,du[e[i].v]++;
        int x=a[e[i].u].fi-a[e[i].v].fi,y=a[e[i].u].se-a[e[i].v].se;
        e[i].l=sqrtl(1ll*e[i].l*e[i].l-1ll*x*x-1ll*y*y);
        g[e[i].u].push_back({e[i].v,i}),g[e[i].v].push_back({e[i].u,i});
    }
    set<pii> s;
    rep(i,1,n) s.insert({du[i],i});
    while(!s.empty()){
        int u=s.begin()->se;s.erase(s.begin());
        vis[u]=1;
        for(auto [v,w]:g[u]){
            if(!vis[v]){
                fat[u].push_back({v,++p[v]});
                tr[v].push_back(w);
                s.erase({du[v],v});
                s.insert({--du[v],v});
            }
        }
    }
    rep(i,1,n) U=i,build(rt[i],1,p[i]);
    cin>>k;
    rep(i,1,k){
        int x,d;cin>>x>>d;
        update(rt[x],1,p[x],1,p[x],d);
        while(max(t[rt[x]].v1,t[rt[x]].v2)>0){
            if(t[rt[x]].v1>0){
                e[tr[x][t[rt[x]].id1-1]].t=i;
                update(rt[x],1,p[x],t[rt[x]].id1,-INF);
            }
            if(t[rt[x]].v2>0){
                e[tr[x][t[rt[x]].id2-1]].t=i;
                update(rt[x],1,p[x],t[rt[x]].id2,-INF);
            }
        }
        for(auto [v,id]:fat[x]){
            update(rt[v],1,p[v],id,id,-d);
            while(max(t[rt[v]].v1,t[rt[v]].v2)>0){
                if(t[rt[v]].v1>0){
                    e[tr[v][t[rt[v]].id1-1]].t=i;
                    update(rt[v],1,p[v],t[rt[v]].id1,-INF);
                }
                if(t[rt[v]].v2>0){
                    e[tr[v][t[rt[v]].id2-1]].t=i;
                    update(rt[v],1,p[v],t[rt[v]].id2,-INF);
                }
            }
        }
    }
    sort(e+1,e+1+m,[](edge x,edge y){return x.t>y.t;});
    rep(i,1,n) f[i]=i,w[i]=0,fa[i]=0,sz[i]=1,son[i]=sz[i]=top[i]=0;
    idx=n;
    rep(i,1,m){
        int u=e[i].u,v=e[i].v;
        u=find(u),v=find(v);
        if(u==v) continue;
        idx++;top[idx]=0;
        f[u]=f[v]=f[idx]=idx;
        fa[u]=fa[v]=fa[idx]=idx;
        sz[idx]=sz[u]+sz[v]+1;
        son[idx]=sz[u]>sz[v]?u:v;
        w[idx]=e[i].t==inf?-1:e[i].t;
    }
    dep(i,idx,1) if(!top[i]) dfs_(i,i);
    cin>>q;
    rep(i,1,q){
        int u,v;cin>>u>>v;
        cout<<w[LCA(u,v)]<<'\n';
    }
}

// #define NAME "drone"

bool Med;

signed main(){
    // cerr<<(&Mst-&Med)/1024.0/1024.0<<'\n';
#ifdef NAME
    freopen(NAME".in","r",stdin);
    freopen(NAME".out","w",stdout);
#endif
    // std::ios::sync_with_stdio(false),cin.tie(0),cout.tie(0);
    int T;cin>>T;
    while(T--) solve();
    return 0;
}
/*
现在问题是我无法快速判断一个电缆何时断裂
换个式子 $|z|\le \sqrt{l^2-d^2}$，$d$ 为初始距离，这个根号向下取整就好了
这个感觉好维护很多了啊
不对，B 性质还是有用，可以改成树上邻域问题
woc，做完了吧，就是你树是树上邻域问题，我们考虑如何将这个图转化成树。
不对不对
是不是可以丢到最大生成树上来着（这个是错的，原因是我不知道其会另外断哪个）
树上邻域问题，这个好像并不简单吧（
不对，就只有区间修，全局最大值（
不对啊，我转化不成树上邻域问题
> 且其线段嵌入除公共端点外没有交点
这个这不是我随一个根，它 dfs 树的期望返祖边是对的，因为它好像只有两个点可以连满来着
或者我可以按度数排一下？
等下，换成 bfs 树它横插边数量是否是对的，不对啊，我还是和卡返祖边数量的方法卡这个不就好了
*/
```
::::
