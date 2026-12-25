首先考虑被激活的点集 $S$。

则：
$$
\text{ans} = \min_{x \in S} \bigl( \operatorname{dist}(u,x) + \operatorname{dist}(x,v) \bigr).
$$

利用树上距离的性质，等价转化为：

$$
\operatorname{dist}(u,v) + 2 \min_{p \in \text{path}(u,v)} \text{near}_p.
$$

其中 $\text{near}_u$ 表示距离 $u$ 最近的被激活的叶子结点的距离。

后一项可以使用树剖快速维护。

注意到之前被激活且本轮没被操作的点的贡献是一定的。

故考虑对操作序列分块。

查询算法大体流程：

1. 先将本块中涉及到的点全部删掉，防止块内改变状态对答案造成影响。
2. 重新计算 $\text{near}_u$。
3. 更新树剖。
4. 若为 1 操作，则直接改变其状态；若为 2 操作，则对之前及本轮涉及的点取 $\min$。

时间复杂度为：

$$
O\left( \frac{q}{B} \cdot n + qB + q \log^2 n \right).
$$

平衡前两项得 $B = \sqrt{n}$。

实现时建议取 $B = 930$。

卡常技巧：`rebuild()` 使用树形 dp 实现。

代码：

```cpp
#include<bits/stdc++.h>
#define ll long long
#define endl '\n'
#define pr(x) pair<x,x>
#define up(i,j,k,l) for(int i=j;i<=k;i+=l)
#define down(i,j,k,l) for(int i=j;i>=k;i-=l)
using namespace std;
const int CNZZC=0;
const int N=2e5+10,GN=500,INF=1e8;
int n,xw;
vector<int> g[N];
int deg[N];
void addg_edge(int u,int v)
{
    g[u].push_back(v);
    deg[v]++;
    g[v].push_back(u);
    deg[u]++;
    return;
}
int rdfn[N],dis[N];
struct HLD{
    int dfn[N],idx,fa[N],dep[N],sz[N],son[N],top[N];
    void dfs1(int u,int fq)
    {
        fa[u]=fq;
        dep[u]=dep[fq]+1;
        sz[u]=1;
        for(auto v:g[u]){
            if(v!=fq){
                dfs1(v,u);
                sz[u]+=sz[v];
                if(sz[v]>sz[son[u]]){
                    son[u]=v;
                }
            }
        }
        return;
    }
    void dfs2(int u,int fq,int tp)
    {
        dfn[u]=++idx;
        rdfn[idx]=u;
        top[u]=tp;
        if(son[u]){
            dfs2(son[u],u,tp);
        }
        for(auto v:g[u]){
            if(v!=fq && v!=son[u]){
                dfs2(v,u,v);
            }
        }
        return;
    }
    struct segt{
        struct tree{
            int l,r;
            int mn;
        };
        tree tr[N<<2];
        #define uls (u*2)
        #define urs (u*2+1)
        void pushup(int u)
        {
            tr[u].mn=min(tr[uls].mn,tr[urs].mn);
            return;
        }
        void build(int u,int l,int r)
        {
            tr[u].l=l;
            tr[u].r=r;
            if(l==r){
                tr[u].mn=INF;
                return;
            }
            int mid=(l+r)>>1;
            build(uls,l,mid);
            build(urs,mid+1,r);
            pushup(u);
            return;
        }
        void rebuild(int u,int l,int r)
        {
            if(l==r){
                tr[u].mn=dis[rdfn[tr[u].l]];
                return;
            }
            int mid=(l+r)>>1;
            rebuild(uls,l,mid);
            rebuild(urs,mid+1,r);
            pushup(u);
            return;
        }
        int query(int u,int l,int r)
        {
            if(l<=tr[u].l && tr[u].r<=r){
                return tr[u].mn;
            }
            int mid=(tr[u].l+tr[u].r)>>1;
            int res=INF;
            if(l<=mid){
                res=min(res,query(uls,l,r));
            }
            if(r>mid){
                res=min(res,query(urs,l,r));
            }
            return res;
        }
    };
    segt seg;
    void init()
    {
        dfs1(1,0);
        dfs2(1,0,1);
        seg.build(1,1,n);
        return;
    }
    int query(int u,int v)
    {
        int res=INF;
        while(top[u]!=top[v]){
            if(dep[top[u]]<dep[top[v]]){
                swap(u,v);
            }
            res=min(res,seg.query(1,dfn[top[u]],dfn[u]));
            u=fa[top[u]];
        }
        if(dfn[u]>dfn[v]){
            swap(u,v);
        }
        res=min(res,seg.query(1,dfn[u],dfn[v]));
        return res;
    }
};
HLD hld;
vector<int> bjqr[GN];
struct Qr{
    int opt,u,v;
};
Qr qr[N];
int dp[N];
int on[N],cnt[N],del[N];
void rebuild()
{
    int u;
    up(i,1,n,1){
        u=rdfn[i];
        if(deg[u]==1 && on[u] && del[u]==0){
            dp[u]=0;
        }
        else{
            dp[u]=INF;
        }
    }
    down(i,n,2,1){
        u=rdfn[i];
        dp[hld.fa[u]]=min(dp[hld.fa[u]],dp[u]+1);
    }
    up(i,1,n,1){
        u=rdfn[i];
        if(hld.fa[u]==0){
            dis[u]=dp[u];
        }
        else{
            dis[u]=min(dp[u],dis[hld.fa[u]]+1);
        }
    }
    return;
}
int dfn[N],idx,st[25][N],ds[N];
int gt(int x,int y)
{
    return (dfn[x]<dfn[y]?x:y);
}
void dfs(int u,int fq)
{
    dfn[u]=++idx;
    st[0][idx]=fq;
    ds[u]=ds[fq]+1;
    for(auto v:g[u]){
        if(v!=fq){
            dfs(v,u);
        }
    }
    return;
}
int lca(int u,int v)
{
    if(u==v){
        return u;
    }
    if(dfn[u]>dfn[v]){
        swap(u,v);
    }
    u=dfn[u];
    v=dfn[v];
    int d=__lg(v-u);
    u++;
    return gt(st[d][u],st[d][v-(1<<d)+1]);
}
int qrdis(int u,int v)
{
    return ds[u]+ds[v]-2*ds[lca(u,v)];
}
int ans;
void solve()
{
    cin>>n>>xw;
    int gq=930;
    int u,v;
    up(i,1,n-1,1){
        cin>>u>>v;
        addg_edge(u,v);
    }
    dfs(1,0);
    up(i,1,__lg(n),1){
        for(int j=1;j+(1<<i)-1<=n;j++){
            st[i][j]=gt(st[i-1][j],st[i-1][j+(1<<(i-1))]);
        }
    }
    hld.init();
    up(i,1,xw,1){
        cin>>qr[i].opt>>qr[i].u;
        if(qr[i].opt==1){
            bjqr[i/gq].push_back(qr[i].u);
        }
        if(qr[i].opt==2){
            cin>>qr[i].v;
        }
    }
    int r;
    up(l,1,xw,gq){
        r=min(xw,l+gq-1);
        vector<int> tmp;
        up(i,l,r,1){
            if(qr[i].opt==1 && del[qr[i].u]==0){
                del[qr[i].u]=1;
                tmp.push_back(qr[i].u);
            }
        }
        rebuild();
        hld.seg.rebuild(1,1,n);
        up(i,l,r,1){
            if(qr[i].opt==1){
                on[qr[i].u]^=1;
            }
            else{
                u=qr[i].u;
                v=qr[i].v;
                ans=qrdis(u,v)+2*hld.query(u,v);
                for(auto bl:tmp){
                    if(on[bl]){
                        ans=min(ans,qrdis(u,bl)+qrdis(v,bl));
                    }
                }
                if(ans>INF){
                    ans=-1;
                }
                cout<<ans<<endl;
            }
        }
        for(auto bl:tmp){
            del[bl]=0;
        }
    }
    return;
}
int main()
{
    ios::sync_with_stdio(false);
    cin.tie(0);
    //freopen(".in","r",stdin);
    //freopen(".out","w",stdout);
    int _=1;
    //cin>>_;
    up(i,1,_,1){
        solve();
    }
    return CNZZC;
}
```

各数组作用：

$\text{on}_u$：顶点 $u$ 当前是否启用。

$\text{del}_u$：当前块内是否发生过对 $u$ 的切换。

当 $\text{del}_u = 1$ 时，$u$ 不放进本块的静态启用集合。

$\text{tmp}$：当前块中发生过切换的顶点去重列表。查询时遍历它们，并根据当前 $\text{on}_u$ 决定是否作为候选点。

$\text{dis}_u$：最终的静态距离。

LCA 使用 dfs 序实现。
