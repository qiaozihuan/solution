图上连通性，删点，考虑缩点双。缩点双得到一颗圆方树。由于树上每个点都是割点，于是问题变成 $q$ 个点的虚树的点权和，点权 $\min$。

由 [异象石](https://www.luogu.com.cn/problem/P10930)，从一个点出发，dfs 式地走完其它点再回到这个点的过程是最短的，将点按 dfs 序排成序列 $a_1,a_2,\ldots,a_k$，那么走的过程形如 $a_i\to a_{i\bmod k+1}$，每条边一进一出统计两次，求出这些路径的权值和再加起来除以 $2$ 即可。

需要注意的是点权和边权不同，如果直接加会有一些 LCA 被加超过两次，一个解决方法是先不加 LCA 的点权，最后只会缺深度最小的 LCA，手动加上即可。

点权 $\min$ 同理，不过没有重复统计的问题，直接树剖暴力求即可。

总复杂度 $\mathcal{O}(n\log^2 n)$，瓶颈在树剖。

:::info[code]
```cpp
#include<bits/stdc++.h>
#define pb emplace_back
#define mkt make_tuple
#define pob pop_back
using namespace std;
typedef long long ll;
typedef double db;
const ll maxn=200007,ee=1e18;
ll n,m,Q,scc,a[maxn],low[maxn],td[maxn],cnt;
ll dfn[maxn],son[maxn],siz[maxn],fs[maxn],dep[maxn],dnt,top[maxn],buc[maxn];
vector<ll> G[maxn],edge[maxn],st;
struct BIT{
    ll val[maxn];
    void add(ll x,ll k){for(;x<=n;x+=x&(-x)) val[x]+=k;}
    void upd(ll l,ll r,ll k){
    	if(l>r) return;
    	add(l,k),add(r+1,-k);
    }
    ll ask(ll x){ll E=0; for(;x;x-=x&(-x)) E+=val[x]; return E;}
}tr2;
struct Tree{
    ll val[maxn<<2];
    Tree(void){memset(val,0x3f,sizeof(val));}
    void pushup(ll rt){val[rt]=min(val[rt<<1],val[rt<<1|1]);}
    void modify(ll l,ll r,ll x,ll z,ll rt){
        if(l==r) return val[rt]=z,void();
        ll mid=(l+r)>>1;
        if(x<=mid) modify(l,mid,x,z,rt<<1);
        else modify(mid+1,r,x,z,rt<<1|1);
        pushup(rt);
    }
    ll qry(ll l,ll r,ll x,ll y,ll rt){
        if(x>y||y<l||x>r) return ee;
        if(x<=l&&r<=y) return val[rt];
        ll mid=(l+r)>>1;
        return min(qry(l,mid,x,y,rt<<1),qry(mid+1,r,x,y,rt<<1|1));
    }
}tr1;
void tarjan(ll u){
    low[u]=td[u]=++cnt,st.pb(u);
    for(auto v:G[u]){
        if(!td[v]){
            tarjan(v),low[u]=min(low[u],low[v]);
            if(low[v]==td[u]){
                scc++;
                for(ll x;!st.empty();){
                    x=st.back(),st.pob();
                    edge[x].pb(scc+n),edge[scc+n].pb(x);
                    if(x==v) break;
                }
                edge[u].pb(scc+n),edge[scc+n].pb(u);
            }
        }else low[u]=min(low[u],td[v]);
    }
}
void pre1(ll u,ll fa){
    siz[u]=1,fs[u]=fa,dep[u]=dep[fa]+1;
    for(auto v:edge[u]){
        if(v==fa) continue;
        pre1(v,u),siz[u]+=siz[v];
        if(siz[son[u]]<siz[v]) son[u]=v;
    }
}
void pre2(ll u,ll tp){
    top[u]=tp,dfn[u]=++dnt;
    if(son[u]) pre2(son[u],tp);
    for(auto v:edge[u]){
        if(v==fs[u]||v==son[u]) continue;
        pre2(v,v);
    }
}
ll RMQ(ll x,ll y){
    ll res=ee;
    for(;top[x]!=top[y];){
        if(dep[top[x]]<dep[top[y]]) swap(x,y);
        res=min(res,tr1.qry(1,n,dfn[top[x]],dfn[x],1));
        x=fs[top[x]];
    }
    if(dfn[x]>dfn[y]) swap(x,y);
    return min(res,tr1.qry(1,n,dfn[x],dfn[y],1));
}
ll LCA(ll x,ll y){
    for(;top[x]!=top[y];){
        if(dep[top[x]]<dep[top[y]]) swap(x,y);
        x=fs[top[x]];
    }
    if(dfn[x]>dfn[y]) swap(x,y);
    return x;
}
ll query1(ll q,vector<ll> &d){
    ll res=ee;
    for(auto x:d) tr1.modify(1,n,dfn[x],ee,1);
    for(ll i=0;i<q;i++){
        res=min(res,RMQ(d[i],d[(i+1)%q]));
    }
    for(auto x:d) tr1.modify(1,n,dfn[x],a[x],1);
    return res>=ee?-1:res;
}
ll query2(ll q,vector<ll> &d){
    ll res=0,L=d[0];
    for(auto x:d) tr2.upd(dfn[x],dfn[x]+siz[x]-1,-a[x]),buc[x]=1;
    vector<ll> lcs;
    for(ll i=0,lc;i<q;i++){
    	lc=LCA(d[i],d[(i+1)%q]);
    	if(dfn[L]>dfn[lc]) L=lc;
    	res+=tr2.ask(dfn[d[i]])-tr2.ask(dfn[lc]);
    }
    if(!buc[L]&&dfn[L]<=dfn[d[0]]&&dfn[d[q-1]]<dfn[L]+siz[L]) res+=a[L];
    for(auto x:d) tr2.upd(dfn[x],dfn[x]+siz[x]-1,a[x]),buc[x]=0;
    return res==0?-1:res;
}
int main(void){
    //freopen("data.in","r",stdin);
    //freopen("data.out","w",stdout);
    ios::sync_with_stdio(0);
    cin>>n>>m;
    for(ll i=1;i<=n;i++) cin>>a[i];
    for(ll i=1,u,v;i<=m;i++){
        cin>>u>>v;
        G[u].pb(v),G[v].pb(u);
    }
    tarjan(1),n+=scc;
    pre1(1,0),pre2(1,1);
    for(ll i=1;i<=n;i++){
        if(i<=n-scc) tr1.modify(1,n,dfn[i],a[i],1);
        else tr1.modify(1,n,dfn[i],ee,1);
        tr2.upd(dfn[i],dfn[i]+siz[i]-1,a[i]);
    }
    cin>>Q;
    vector<ll> d;
    for(ll op,x,y,q;Q--;){
        cin>>op;
        if(op==3){
            cin>>x>>y;
            tr1.modify(1,n,dfn[x],y,1);
            tr2.upd(dfn[x],dfn[x]+siz[x]-1,y-a[x]);
            a[x]=y;
        }else{
            cin>>q,d.clear();
            for(ll i=1;i<=q;i++) cin>>x,d.pb(x);
            sort(d.begin(),d.end(),[&](ll a1,ll a2){return dfn[a1]<dfn[a2];});
            d.erase(unique(d.begin(),d.end()),d.end()),q=d.size();
            if(op==1) cout<<query1(q,d)<<"\n";
            else cout<<query2(q,d)<<"\n";
        }
    }
    return 0;
}
```
:::
