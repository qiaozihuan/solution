### Question

维护一棵树，支持链加，链反转，查询链最大值、链最小值、链和。

### Solution

我们发现除了链反转都可以直接用树剖维护。序列反转操作我们常见的操作是文艺平衡树，那么这个题是一样的，对于链反转操作，我们和维护普通树剖信息一样，先把对应的重链的子链找到并拆出来合到一棵新树里面，然后给新树打上反转的 tag，最后在对应的放回去即可。

代码可以这样写，先把所有的区间 $[l,r]$ 存起来，再排序之后分裂即可：
```cpp
void rev(ll u,ll v){ll x,y,z,w,t = 0,sm = 0;vector<pll> ve;
    while(tp[u] ^ tp[v]){if(dp[fa[tp[u]]] < dp[fa[tp[v]]]) swap(u,v);ve.eb(dn[tp[u]],dn[u]),u = fa[tp[u]];}
    if(dp[u] > dp[v]) swap(u,v);ve.eb(dn[u],dn[v]);sort(ve.rbegin(),ve.rend());
    for(auto [l,r] : ve) tr.sptr(tr.rt,r,y,z),tr.sptr(y,l - 1,x,y),t = tr.mrg(y,t),tr.rt = tr.mrg(x,z),sm += r - l + 1;
    tr.rv(t);for(auto [l,r] : ve) tr.sptr(t,sm - r + l - 1,z,w),
        tr.sptr(tr.rt,r - sm,x,y),tr.rt = tr.mrg(tr.mrg(x,w),y),t = z,sm -= r - l + 1;
}
```

### Code

这道题代码挺长的，但是都是一些一样的操作复制。

```cpp
/**
 *    author: luuia
 *    created: 2025.09.04 01:11:42
**/
#include<bits/stdc++.h>
using ll = long long;
#define For(i,j,k) for(int i = j;i <= k;i++)
#define Rep(i,j,k) for(int i = j;i >= k;i--)
#define eb emplace_back
using namespace std;
template<typename T> bool _max(T &a,T b){return a < b ? a = b,1 : 0;}
template<typename T> bool _min(T &a,T b){return a > b ? a = b,1 : 0;}
const int N = 5e4 + 10,p = 998244353;mt19937 rnd(20100113);
ll n,m,r,u,v,x,y,k,to,dn[N],fa[N],dp[N],sz[N],so[N],tp[N],id[N];vector<ll> g[N];string op;
struct FHQ{struct P{ll s[2],sz,dt,v,sm,mx,mn,tg1,tg2;}t[N];ll to,rt,x,y,z;
    #define ls t[p].s[0]
    #define rs t[p].s[1]
    void psu(ll p){t[p].sz = t[ls].sz + t[rs].sz + 1,t[p].sm = t[ls].sm + t[rs].sm + t[p].v;
        t[p].mx = max({t[ls].mx,t[rs].mx,t[p].v}),t[p].mn = min({t[ls].mn,t[rs].mn,t[p].v});
    }void ad(ll p,ll k){t[p].tg1 += k,t[p].sm += k * t[p].sz,t[p].mx += k,t[p].mn += k,t[p].v += k;}
    void rv(ll p){t[p].tg2 ^= 1,swap(ls,rs);}void psd(ll p){if(t[p].tg2) rv(ls),rv(rs),t[p].tg2 = 0;
        if(t[p].tg1) ad(ls,t[p].tg1),ad(rs,t[p].tg1),t[p].tg1 = 0;
    }void sptr(ll p,ll k,ll &x,ll &y){if(!p){x = y = 0;return;}psd(p);
        t[ls].sz < k ? (x = p,sptr(rs,k - 1 - t[ls].sz,rs,y)) : (y = p,sptr(ls,k,x,ls)),psu(p);
    }ll mrg(ll u,ll v){if(!u || !v) return u | v;
        if(t[u].dt < t[v].dt) return psd(u),t[u].s[1] = mrg(t[u].s[1],v),psu(u),u;
        else return psd(v),t[v].s[0] = mrg(u,t[v].s[0]),psu(v),v;
    }ll nw(ll v){t[++to] = {{0,0},1,rnd(),v,v,v,v,0,0};return to;}
    void add(ll l,ll r,ll k){sptr(rt,r,y,z),sptr(y,l - 1,x,y),ad(y,k),rt = mrg(mrg(x,y),z);}
    ll qry1(ll l,ll r){sptr(rt,r,y,z),sptr(y,l - 1,x,y);ll tp = t[y].sm;rt = mrg(mrg(x,y),z);return tp;}
    ll qry2(ll l,ll r){sptr(rt,r,y,z),sptr(y,l - 1,x,y);ll tp = t[y].mx;rt = mrg(mrg(x,y),z);return tp;}
    ll qry3(ll l,ll r){sptr(rt,r,y,z),sptr(y,l - 1,x,y);ll tp = t[y].mn;rt = mrg(mrg(x,y),z);return tp;}
}tr;void dfs1(ll u,ll f){fa[u] = f,dp[u] = dp[f] + 1,sz[u] = 1;
    for(auto v : g[u]) if(v ^ f){dfs1(v,u),sz[u] += sz[v];if(sz[so[u]] < sz[v]) so[u] = v;}
}void dfs2(ll u,ll t){dn[u] = ++to,tp[u] = t,id[to] = u;if(so[u]) dfs2(so[u],t);
    for(auto v : g[u]) if(v ^ fa[u] && v ^ so[u]) dfs2(v,v);
}void upd(ll u,ll v,ll w){while(tp[u] ^ tp[v]){if(dp[fa[tp[u]]] < dp[fa[tp[v]]]) swap(u,v);
        tr.add(dn[tp[u]],dn[u],w),u = fa[tp[u]];
    }if(dp[u] > dp[v]) swap(u,v);tr.add(dn[u],dn[v],w);
}ll qry1(ll u,ll v){ll o = 0;while(tp[u] ^ tp[v]){if(dp[fa[tp[u]]] < dp[fa[tp[v]]]) swap(u,v);
        o += tr.qry1(dn[tp[u]],dn[u]),u = fa[tp[u]];
    }if(dp[u] > dp[v]) swap(u,v);o += tr.qry1(dn[u],dn[v]);return o;
}ll qry2(ll u,ll v){ll o = 0;while(tp[u] ^ tp[v]){if(dp[fa[tp[u]]] < dp[fa[tp[v]]]) swap(u,v);
        _max(o,tr.qry2(dn[tp[u]],dn[u])),u = fa[tp[u]];
    }if(dp[u] > dp[v]) swap(u,v);_max(o,tr.qry2(dn[u],dn[v]));return o;
}ll qry3(ll u,ll v){ll o = 1e18;while(tp[u] ^ tp[v]){if(dp[fa[tp[u]]] < dp[fa[tp[v]]]) swap(u,v);
        _min(o,tr.qry3(dn[tp[u]],dn[u])),u = fa[tp[u]];
    }if(dp[u] > dp[v]) swap(u,v);_min(o,tr.qry3(dn[u],dn[v]));return o;
}void rev(ll u,ll v){ll x,y,z,w,t = 0,sm = 0;vector<pll> ve;
    while(tp[u] ^ tp[v]){if(dp[fa[tp[u]]] < dp[fa[tp[v]]]) swap(u,v);ve.eb(dn[tp[u]],dn[u]),u = fa[tp[u]];}
    if(dp[u] > dp[v]) swap(u,v);ve.eb(dn[u],dn[v]);sort(ve.rbegin(),ve.rend());
    for(auto [l,r] : ve) tr.sptr(tr.rt,r,y,z),tr.sptr(y,l - 1,x,y),t = tr.mrg(y,t),tr.rt = tr.mrg(x,z),sm += r - l + 1;
    tr.rv(t);for(auto [l,r] : ve) tr.sptr(t,sm - r + l - 1,z,w),
        tr.sptr(tr.rt,r - sm,x,y),tr.rt = tr.mrg(tr.mrg(x,w),y),t = z,sm -= r - l + 1;
}void sol(){cin >> n >> m >> r;For(i,2,n) cin >> u >> v,g[u].pb(v),g[v].pb(u);
    dfs1(r,0),dfs2(r,r);For(i,1,n) tr.rt = tr.mrg(tr.rt,tr.nw(0));tr.t[0].mn = 1e18,tr.t[0].mx = -1e18;
    while(m--){if(cin >> op >> x >> y,op == "Increase") cin >> k,upd(x,y,k);
        if(op == "Sum") cout << qry1(x,y) << '\n';if(op == "Major") cout << qry2(x,y) << '\n';
        if(op == "Minor") cout << qry3(x,y) << '\n';if(op == "Invert") rev(x,y);
    }
}int main(){
    // freopen("input.in","r",stdin);
    ios::sync_with_stdio(false),cin.tie(0),cout.tie(0);
    ll T = 1;while(T--) sol();return 0;
}
```
