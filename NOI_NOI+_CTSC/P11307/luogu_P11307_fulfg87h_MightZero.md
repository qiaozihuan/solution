本篇题解~~又~~参考了官方题解的解法。

### Solution

首先，根据最小生成树 `Prim` 算法的思想，假设当前已经被加入树中的点的集合为 $P$，其余点的集合为 $Q$，那么构建最小生成树的过程等价于先任选一点放入 $P$，其余点放入 $Q$，再进行 $n-1$ 次操作：每次选择两端点 $u,v$ 满足 $u\in P,v\in Q$ 的所有边中权值最小的一条加入树中，并将 $v$ 从 $Q$ 移至 $P$。

本题的难点是如何找出当前权值最小的边。由于是点与区间连边，可以使用线段树维护。区间向点连边不好直接处理，可以只考虑 $x_k\to [l_k,r_k]$ 中的 $x_k$，建两棵线段树 $T_1,T_2$，分别维护 $x_k\in P$ 和 $x_k\in Q$ 的边。

对于一棵维护 $x_k\in M$（$M$ 为 $P,Q$ 之一）的线段树，由于边的权值可以被拆分为两个端点的权值，首先需要维护区间最小权值来快速得到 $[l_k,r_k]$ 中权值的最小值。具体地，对于点 $x$，若 $x\notin M$，则位置 $x$ 的权值为 $p_x$，否则权值为 $+\infin$；

接下来利用一下线段树优化建图的思想，对线段树上每个节点开一个 `set` ，假设这一节点表示的区间是 $[L,R]$，则将所有满足 $x_k\in M$ 且 $[l_k,r_k]\supseteq [L,R]$ 的 $x_k$ 放入 `set`，按照 $p_x$ 从小到大排列。由于线段树的结构特点，一个 $x_k$ 至多在 $\log n$ 个线段树节点的 `set` 中出现。对于每个线段树节点，区间内权值最小边即为 `set` 中权值最小的点与区间内权值最小的点的连边，`pushup` 时与儿子节点的权值最小边取权值较小者即可。

方便起见，我们称把 $x_k$ 插入所有满足 $[l_k,r_k]\supseteq [L,R]$ 的线段树节点的 `set` 的操作为将 $x_k$ 插入线段树；同样地，称把 $x_k$ 从所有满足 $[l_k,r_k]\supseteq [L,R]$ 的线段树节点的 `set` 中擦除的操作为将 $x_k$ 移出线段树。

初始时所有点都在 $Q$ 中；$T_1$ 中位置 $i$ 的值设为 $p_i$，$T_2$ 所有位置的值全部设为 $+\infin$，将所有 $x_k$ 全部插入 $T_2$。

将一个点 $x$ 从 $Q$ 移动到 $P$ 需要以下两步操作：

- 将 $T_1$ 中位置 $x$ 的值设为 $+\infin$，同时将 $T_2$ 中位置 $x$ 的值设为 $p_i$

- 将 $x$ 插入 $T_1$，同时将 $x$ 移出 $T_2$。

所以只需要先任选一点从 $Q$ 移动到 $P$，再进行 $n-1$ 轮操作，每次操作查询 $T_1,T_2$ 两者的全局权值最小边，取较小者，设为 $u\to v$（$u\in P,v\in Q$），将 $v$ 从 $Q$ 移动到 $P$ ，并将 $p_u+p_v$ 累加到答案即可。

设 $n,m$ 同阶，总体时间复杂度为 $O(n\log^2n)$。

### Code

```cpp
#include<bits/stdc++.h>
#define loop(x,l,r) for(ll (x) = (l);(x)<=(r);++(x))
#define rloop(x,l,r) for(ll (x) = (r);(x)>=(l);--(x))
#define elif else if
using namespace std;
using ll = long long;
using pll = pair<ll,ll>;
inline ll read()
{
    ll x=0,f=1;char ch=getchar();
    while(ch<'0'||ch>'9'){if(ch=='-')f=-1;ch=getchar();}
    while(ch>='0'&&ch<='9'){x*=10;x+=ch-'0';ch=getchar();}
    return x*f;
}
inline void write(ll x)
{
    if(x<0){putchar('-');x=-x;}
    if(x%10==x){putchar(x+'0');return;}
    write(x/10);putchar(x%10+'0');
}
const ll N=1e5+5,INF=1e18;
vector<pll> rgs[N];
ll n,m,a[N],b[N],ans,ecnt;
bool vis[N];
set<ll> pts;
struct sgt
{
    #define L tr[rt].l
    #define R tr[rt].r
    #define ls (rt<<1)
    #define rs (rt<<1|1)
    struct node{ll l,r;set<pll> st;pll mx;tuple<ll,ll,ll> me;}tr[N<<2];
    void pushup(ll rt)
    {
        if(L!=R)tr[rt].mx=min(tr[ls].mx,tr[rs].mx);
        tr[rt].me={INF,0,0};
        if(tr[rt].st.size())
        {
            auto [mw,mp]=(*tr[rt].st.begin());
            tr[rt].me=min(tr[rt].me,{mw+tr[rt].mx.first,mp,tr[rt].mx.second});
        }
        if(L!=R)tr[rt].me=min({tr[rt].me,tr[ls].me,tr[rs].me});
    }
    void build(ll l,ll r,ll rt,ll* arr)
    {
        L=l,R=r;
        if(L==R)
        {
            tr[rt].mx={arr[l],l};
            pushup(rt);
            return;
        }
        ll mid=L+R>>1;
        build(L,mid,ls,arr);
        build(mid+1,R,rs,arr);
        pushup(rt);
    }
    void insert(ll p,ll l,ll r,ll rt)
    {
        if(l>R||L>r)return;
        if(l<=L&&R<=r)
        {
            tr[rt].st.insert({a[p],p});
            pushup(rt);
            return;
        }
        insert(p,l,r,ls);
        insert(p,l,r,rs);
        pushup(rt);
    }
    void remove(ll p,ll l,ll r,ll rt)
    {
        if(l>R||L>r)return;
        if(l<=L&&R<=r)
        {
            tr[rt].st.erase({a[p],p});
            pushup(rt);
            return;
        }
        remove(p,l,r,ls);
        remove(p,l,r,rs);
        pushup(rt);
    }
    void modify(ll p,ll x,ll rt)
    {
        if(p<L||p>R)return;
        if(L==R)
        {
            tr[rt].mx.first=x;
            pushup(rt);
            return ;
        }
        modify(p,x,ls);
        modify(p,x,rs);
        pushup(rt);
    }
    #undef L
    #undef R
    #undef ls
    #undef rs
}tra,trb;
signed main()
{
    n=read(),m=read();
    loop(i,1,n)a[i]=read(),b[i]=INF;
    tra.build(1,n,1,a);
    trb.build(1,n,1,b);
    loop(i,1,m)
    {
        ll x=read(),l=read(),r=read();
        rgs[x].push_back({l,r});
        pts.insert(x);
    }
    {
        auto x=*pts.begin();
        vis[x]=1;
        pts.erase(x);
        tra.modify(x,INF,1);
        for(auto [l,r]:rgs[x])tra.insert(x,l,r,1);
        trb.modify(x,a[x],1);
        for(auto y:pts)for(auto [l,r]:rgs[y])trb.insert(y,l,r,1);
    }
    while(ecnt<n-1)
    {
        auto ea=tra.tr[1].me;
        auto eb=trb.tr[1].me;
        auto [w,u,v]=min(ea,eb);
        if(vis[v])swap(u,v);
        ans+=w,vis[v]=1;
        tra.modify(v,INF,1);
        for(auto [l,r]:rgs[v])tra.insert(v,l,r,1);
        trb.modify(v,a[v],1);
        for(auto [l,r]:rgs[v])trb.remove(v,l,r,1);
        ecnt++;
    }
    write(ans);
    return 0;
}
```
