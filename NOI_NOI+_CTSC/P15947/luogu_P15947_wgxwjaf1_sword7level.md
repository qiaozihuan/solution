### 题意：
给定一棵 $n$ 个节点树，每个节点有一个时间 $t_i$，表示 $t_i$ 及以后在该节点上可获得奖励，你从 $0$ 秒出发，你每秒必须走到相邻的节点上，不能走重复节点。你需要对于起点为 $i\in[1,n]$，求出从 $i$ 出发经过小于等于 $d$ 秒后走到的点有多少个能在途中拿到奖励。

### 题目分析：
我们考虑从 $x$ 出发，能在 $y$ 处能拿到奖励的充要条件是什么。我们令 $x$ 为根，那么第一个条件是 $dep_y\le d$，因为他一定要走的到才行。第二个条件是 $dep_y\ge t_y$，因为它一定要开放后才能获得奖励。设 $S$ 为路径上的点集，那么从 $x$ 出发能在 $x$ 到 $y$ 的路径上拿到奖励的充要条件，即为：
$$
\begin{cases}
dep_y\le d\\
\min_{i\in S}{(t_i-dep_i)}\le 0
\end{cases}
$$
但我们对于每个点这么求显然是不优的，我们对于这种要求每个点答案的考虑换根或点分治，由于本题维护的值不能只从相邻两节点转移得到，所以不能使用换根，我们考虑点分治。每次分治考虑求当前重心子树内的点经过重心到达另一个子树内的点的答案，这样一定是不会算重算少的。

我们考虑子树内每个点 $x$ 经过重心到达另一个点 $y$ 能获得奖励的条件是什么。将重心视作根，设重心到 $x$ 的路径点集为 $S_x$，重心到 $y$ 的点集为 $S_y$，在同一侧能盖章的条件为存在一个 $z\in S_x$ 使得 $dep_x-dep_z\ge t_z$，在另一侧能盖到章的条件为存在一个 $z\in S_y$ 使得 $dep_x+dep_z\ge t_z$，那么整体条件当且仅当：
$$
\begin{cases}
dep_y\le d-dep_x\\
\displaystyle\min_{z\in S_x}\big(dep_z+t_z\big)\le dep_x \;\lor\; \displaystyle\min_{z\in S_y}\big(t_z-dep_z\big)\le dep_x
\end{cases}
$$
我们会发现这样直接离线二维数点可能会把不经过重心在自己子树内走的点算进去，我们可以容斥将以重心子节点为根的答案减去即可。
### 代码：
```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=4e5+10,INF=1e9;
#define ll long long
inline ll read(){
    ll w=0,f=1;
    char ch=getchar();
    while(ch<'0' || '9'<ch){
        if(ch=='-') f=-1;
        ch=getchar();
    }
    while('0'<=ch && ch<='9'){
        w=(w<<3)+(w<<1)+(ch^48);
        ch=getchar();
    }
    return w*f;
}
inline void write(ll x){
    if(x<0){
        putchar('-');
        x=-x;
    }
    if(x>=10) write(x/10);
    putchar(x%10+'0');
}
int n,d,t[N],u,v;
vector<int> g[N];
int dep[N],siz[N],rt=0;
bool vis[N];
inline void getrt(int now,int fa,int sizall){
    siz[now]=1;
    bool f=1;
    for(auto to:g[now]){
        if(to==fa || vis[to]) continue;
        getrt(to,now,sizall);
        siz[now]+=siz[to];
        if(siz[to]>sizall/2) f=0;
    }
    if(f && sizall-siz[now]<=sizall/2) rt=now;
}
int w[N];
inline void getval(int now,int fa){
    dep[now]=dep[fa]+1;
    siz[now]=1;
    w[now]=min(w[fa],t[now]-dep[now]);
    for(auto to:g[now]){
        if(to==fa || vis[to]) continue;
        getval(to,now);
        siz[now]+=siz[to];
    }
}
int ans[N];
struct node{
    int x,y,id;
};
vector<node> queries[N];
inline void calc(int now,int fa,int minn,int rt,int sert){
    minn=min(minn,dep[now]+t[now]);
    if(minn>dep[now]){
        queries[rt].push_back({dep[now],d-dep[now],now});
        queries[sert].push_back({dep[now],d-dep[now],now});
    }else{
        queries[rt].push_back({INF,d-dep[now],now});
        queries[sert].push_back({INF,d-dep[now],now});
    }
    for(auto to:g[now]){
        if(to==fa || vis[to]) continue;
        calc(to,now,minn,rt,sert);
    }
}
struct node1{
    int x,y,id;
    bool type;
    bool operator <(const node1 &a)const{
        if(x!=a.x) return x<a.x;
        return type<a.type;
    }
};
vector<node1> dot;
inline void collectdot(int now,int fa){
    dot.push_back({dep[now],w[now],0,0});
    for(auto to:g[now]){
        if(to==fa || vis[to]) continue;
        collectdot(to,now);
    }
}
struct BIT{
    int tree[N*2];
    inline int lowbit(int x){
        return x&(-x);
    }
    inline void add(int x,int k){
        while(x<=2*n){
            tree[x]+=k;
            x+=lowbit(x);
        }
    }
    inline int query(int x){
        int res=0;
        while(x){
            res+=tree[x];
            x-=lowbit(x);
        }
        return res;
    }
}tree;
inline void getans(int now,int tmp,int mul){
    dot.clear();
    collectdot(now,tmp);
    for(auto x:queries[now]) dot.push_back({x.y,x.x,x.id,1});
    queries[now].clear();
    sort(dot.begin(),dot.end());
    for(auto x:dot){
        // cerr<<x.y<<'\n';
        if(x.type) ans[x.id]+=tree.query(min(x.y+n,2*n))*mul;
        else tree.add(x.y+n,1);
    }
    for(auto x:dot) if(!x.type) tree.add(x.y+n,-1);
    return;
}
inline void solve(int now,int lrt,int nowsiz){
    getrt(now,0,nowsiz);
    w[0]=INF;
    dep[0]=-1;
    getval(rt,0);
    queries[rt].clear();
    // cerr<<lrt<<"->"<<rt<<'\n';
    int tmp=rt;
    for(auto to:g[tmp]) if(vis[to]) queries[to].clear();
    for(auto to:g[tmp]) if(!vis[to]) calc(to,tmp,INF,tmp,to);
    if(t[tmp]>0) queries[tmp].push_back({0,d,tmp});
    else queries[tmp].push_back({INF,d,tmp}); 
    getans(tmp,0,1);
    for(auto to:g[tmp]) if(!vis[to]) getans(to,tmp,-1);
    vis[rt]=1;
    for(auto to:g[tmp]){
        if(vis[to]) continue;
        solve(to,rt,siz[to]);
    }
}
signed main(){
    cin.tie(0);cout.tie(0);
    // freopen("distort.in","r",stdin);
    // freopen("distort.out","w",stdout);
    n=read();d=read();
    for(int i=1;i<=n;i++) t[i]=read();
    for(int i=1;i<=n-1;i++){
        u=read();v=read();
        g[u].push_back(v);
        g[v].push_back(u);
    }
    solve(1,0,n);
    for(int i=1;i<=n;i++) write(ans[i]),putchar('\n');
    return 0;
}
```
