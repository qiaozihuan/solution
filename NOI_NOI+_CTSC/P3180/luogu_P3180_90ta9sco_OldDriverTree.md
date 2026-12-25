# Solution

事实上，本题如果不限制图是一棵仙人掌，做法也是一样的。

我们先对图建出广义圆方树，并令根节点为 $1$。对于一次查询，限制 $1\to x$ 所有简单路上的边都不能走，就相当于圆方树上 $1\to x$ 的路径上所有方点连接的边都不能走（因为对于一个点双有一个性质，在一个点双中任意两点 $a,b$ 和一边 $e$，都存在一条 $a\to b$ 且经过 $e$ 的简单路径），那么此时与 $x$ 连通的就只有圆方树中 $x$ 子树里的点。

对于子树查询，我们可以用线段树合并求出每个点子树内的信息，对于线段树上每个节点分别维护这个区间出现次数为奇数 / 偶数的个数，询问就在 $x$ 子树对应的线段树上进行区间查询。

然后实现时我们其实可以发现，我们并不需要实际建出广义圆方树，可以在 $\text{Tarjan}$ 的过程中直接进行线段树合并。

时间复杂度 $O(m+(n+q)\log V)$。

# Code
```c++
//when you use vector or deque,pay attention to the size of it.
//by OldDirverTree
#include<bits/stdc++.h>
//#include<atcoder/all>
#define P pair<int,int>
#define mid (l+r>>1)
using namespace std;
//using namespace atcoder;
//using mint=modint998244353;
const int N=1e5+1,M=1e6;
int tot,dfn[N],low[N];
vector<int> g[N];
int n,m,root[N];
stack<int> s;

struct custom_hash
{
    static uint64_t splitmix64(uint64_t x) {
        x+=0x9e3779b97f4a7c15;
        x=(x^(x>>30) )*0xbf58476d1ce4e5b9;
        x=(x^(x>>27) )*0x94d049bb133111eb;
        return x^(x>>31);
    }
    size_t operator() (uint64_t x) const {
        static const uint64_t FIXED_RANDOM=chrono::steady_clock::now().time_since_epoch().count();
        return splitmix64(x+FIXED_RANDOM);
    }
};
int read() {
    int x=0; bool _=true; char c=0;
    while (!isdigit(c) ) _&=(c!='-'),c=getchar();
    while (isdigit(c) ) x=x*10+(c&15),c=getchar();
    return _?x:-x;
}
namespace SGT
{
    int tot,ls[N<<6],rs[N<<6],a[N<<6],b[N<<6];
    void update(int &rt,int l,int r,int x) {
        a[rt=++tot]=1; if (l==r) return;
        if (x<=mid) update(ls[rt],l,mid,x);
        else update(rs[rt],mid+1,r,x);
    }
    int merge(int x,int y,int l,int r) {
        if (!x||!y) return x|y; int z=++tot;
        if (l==r) return a[x]^a[y]?a[z]=1:b[z]=1,z;
        ls[z]=merge(ls[x],ls[y],l,mid),rs[z]=merge(rs[x],rs[y],mid+1,r);
        return a[z]=a[ls[z] ]+a[rs[z] ],b[z]=b[ls[z] ]+b[rs[z] ],z;
    }
    int query(int rt,int l,int r,int s,int t,bool x) {
        if (!rt) return 0; if (s<=l&&r<=t) return x?a[rt]:b[rt];
        if (t<=mid) return query(ls[rt],l,mid,s,t,x);
        if (mid<s) return query(rs[rt],mid+1,r,s,t,x);
        return query(ls[rt],l,mid,s,t,x)+query(rs[rt],mid+1,r,s,t,x);
    }
}
void tarjan(int u)
{
    dfn[u]=low[u]=++tot,s.push(u);
    for (int v:g[u]) if (!dfn[v]) {
        tarjan(v),low[u]=min(low[u],low[v]); if (dfn[u]==low[v])
        for (int o=0;o^v;o=s.top(),s.pop(),root[u]=SGT::merge(root[u],root[o],1,M) );
    }
    else low[u]=min(low[u],dfn[v]);
}
main()
{
    n=read(),m=read();
    for (int i=1;i<=n;i++)
    SGT::update(root[i],1,M,read() );
    while (m--) {
        int x=read(),y=read();
        g[x].push_back(y),g[y].push_back(x);
    }
    tarjan(1),m=read();
    while (m--) {
        int o=read(),x=read(),y=read();
        printf("%d\n",SGT::query(root[x],1,M,1,y,o) );
    }
    return 0;
}
```
