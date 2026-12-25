精简了下 dp 做法，大多是感性理解。

首先，有一个简单的观察，对于 $u$ 或者 $v$ 的父亲如果是 $\text{LCA}$ 的话，这条边是没有优化空间的，而且，如果将这个询问加入我们的决策的话，反而可能会导致我们拿不到原来可以优化掉的边，于是，这样的询问我们特判掉。

此时如果使用贪心做法，将每个点的 $\text{siz}$ 视作其子树内可优化的边数的话，只需要路径加法，然后再跑一遍选择重儿子，就可以获得 100 分，但是在 hack 数据挂掉了。

说明贪心的做法是错的，虽然 std 应该也是写的贪心。我们进一步地考虑 dp，不妨设 $f_{u,0/1}$ 表示以 $u$ 为根的子树内，$u$ 是否是重儿子，最多可优化的边数，转移枚举重儿子，加上其可优化的边数，取 $\max$ 记下来决策点即可，设 $h_{u,0/1}$ 表示当前点是不是重儿子，其重儿子的最优选择是什么，因为 $1$ 一定不是重儿子，所以我们可以反推出所有点的重儿子是谁。

但这样依旧是错的，继续扩展上面那个观察，在重剖跳链的过程中，最后一步会跳到同一个链，也就是说 $u$ 或者 $v$ 到 $\text{LCA}$ 路径上最后一条边是必选的，而且，跳最后一条链的时候，最后一条边的贡献也是无法优化掉的，所以说，$u$ 和 $v$ 到 $\text{LCA}$ 路径上最后一条边是无法优化的，也满足我们上面的那个观察，于是，我们路径加法的时候也应该排除掉 $\text{LCA}$ 的两个儿子，这样就只剩下我们一定可以优化掉的边了，可以通过 hack 数据，复杂度 $O(n\log n)$。

```cpp
const ll N=1e5+5,M=1e5+5;
ll n,q,u,v,lca,siz[N],dep[N],top[N],id[N],fa[N],son[N],w[N],cnt,a[N],f[N][2],h[N][2];vector<ll> g[N];
inline void dfs1(ll x,ll f,ll d){dep[x]=d,fa[x]=f,siz[x]=1;for(ll y:g[x]){if(y==f)continue;dfs1(y,x,d+1);siz[x]+=siz[y];if(siz[y]>siz[son[x]]) son[x]=y;}}
inline void dfs2(ll x,ll nt){top[x]=nt,id[x]=++cnt,w[cnt]=x;if(!son[x])return;dfs2(son[x],nt);for(ll y:g[x]) if(y!=fa[x]&&y!=son[x]) dfs2(y,y);}
inline ll LCA(ll x,ll y){while(top[x]^top[y]) dep[top[x]]<dep[top[y]]?y=fa[top[y]]:x=fa[top[x]];return dep[x]<dep[y]?x:y;}
inline ll LCA_pre(ll x,ll y){ll lst=x;while(top[x]^top[y]) lst=top[x],x=fa[top[x]];return x==y?lst:(dep[x]<dep[y]?w[id[x]+1]:w[id[y]+1]);}
inline void dfs3(ll x,ll f){for(ll y:g[x]) if(y!=f) dfs3(y,x),a[x]+=a[y];}
inline void dfs4(ll x,ll fa)
{
    ll sum=0;for(ll y:g[x]) if(y!=fa) dfs4(y,x),sum+=f[y][0];if(g[x].size()==1&&x!=1) return;
    f[x][0]=f[x][1]=-1;for(ll y:g[x]) if(y!=fa)
    {
        if(sum-f[y][0]+f[y][1]>f[x][0])      f[x][0]=sum-f[y][0]+f[y][1],h[x][0]=y;
        if(sum-f[y][0]+f[y][1]+a[y]>f[x][1]) f[x][1]=sum-f[y][0]+f[y][1]+a[y],h[x][1]=y;
    }
}
inline void dfs5(ll x,ll f,ll op)
{
    son[x]=h[x][op];if(son[x]) dfs5(son[x],x,1);
    for(ll y:g[x]) if(y!=f&&y!=son[x]) dfs5(y,x,0);
}
signed main(){
    read(n,q);fo(1,i,n-1) read(u,v),g[u].pb(v),g[v].pb(u);a[0]=-1;
    dfs1(1,0,1),dfs2(1,1);fo(1,i,q) read(u,v),lca=LCA(u,v),a[u]++,a[LCA_pre(u,lca)]--,a[v]++,a[LCA_pre(v,lca)]--;
    dfs3(1,0),dfs4(1,0),dfs5(1,0,0);fo(1,i,n) wr(son[i]),pr;
    return 0;
}
``````
