看到问题形式容易想到二分，考虑怎么检验答案。我们二分速度 $x$，首先要将原本速度 $< x$ 的边全部升级，然后需要判断升级后最小值是否达到 $x$。

我们现在需要维护的有：树链上 $s_i$ 最小值、树链上原始速度 $v_i < x$ 的所有 $c_i$ 的和。第一个可以树上倍增，第二个可以主席树。时间复杂度 $\mathcal O(n \log n \log V)$。

注意 $v_i$ 需要离散化。

```cpp
/**
 *    author: sunkuangzheng
 *    created: 07.11.2023 07:16:05
**/
#ifdef DEBUG_LOCAL
#include <mydebug/debug.h>
#endif
#include<bits/stdc++.h>
using namespace std;
const int N = 1e5+5;
struct tree{int l,r,w;long long s;}t[N*50];vector<tuple<int,int,int,int>> g[N];
int tot,fa[N][24],n,mn[N][24],dep[N],a[N],b[N],rt[N],c[N],d[N],ta,tb,tc,le,q,u,v,lc;long long w;
inline int upd(int s,int l,int r,int x,int y){
    int p = ++tot,mid = (l + r) / 2;t[p] = t[s],t[p].w ++,t[p].s += y;
    if(l == r) return p;
    if(x <= mid) t[p].l = upd(t[s].l,l,mid,x,y); else t[p].r = upd(t[s].r,mid+1,r,x,y);
    return p;
}inline long long qry(int u,int v,int x,int y,int l,int r,int k){
    if(l == r) return t[u].s + t[v].s - t[x].s - t[y].s;int mid = (l + r) / 2;
    if(k <= mid) return qry(t[u].l,t[v].l,t[x].l,t[y].l,l,mid,k);
    else return t[t[u].l].s + t[t[v].l].s - t[t[x].l].s - t[t[y].l].s + qry(t[u].r,t[v].r,t[x].r,t[y].r,mid+1,r,k);
}inline void dfs(int u,int f){
    fa[u][0] = f,dep[u] = dep[f] + 1,a[u] = lower_bound(d+1,d+le+1,a[u]) - d,
    rt[u] = upd(rt[f],1,n,a[u],b[u]),mn[u][0] = c[u];
    for(int i = 1;i <= 22;i ++) fa[u][i] = fa[fa[u][i-1]][i-1],mn[u][i] = min(mn[u][i-1],mn[fa[u][i-1]][i-1]);
    for(auto [v,ta,tb,tc] : g[u]) if(v != f) a[v] = ta,b[v] = tb,c[v] = tc,dfs(v,u);
}inline pair<int,int> lca(int u,int v){
    int mnn = 1e9;
    if(dep[u] < dep[v]) swap(u,v);
    while(dep[u] > dep[v]) mnn = min(mnn,mn[u][__lg(dep[u] - dep[v])]),u = fa[u][__lg(dep[u] - dep[v])];
    for(int i = 22;i >= 0;i --) if(fa[u][i] != fa[v][i]) mnn = min(mnn,min(mn[u][i],mn[v][i])),u = fa[u][i],v = fa[v][i];
    if(u == v) return {u,mnn};
    return {fa[u][0],min(mnn,min(mn[u][0],mn[v][0]))};
}inline bool ck(int x){
    int tp = lower_bound(d+1,d+le+1,x)-d;
    if(tp == 1) return 1; tp --;
    return (qry(rt[u],rt[v],rt[lc],rt[lc],1,n,tp) <= w);
}signed main(){
    ios::sync_with_stdio(0),cin.tie(0);
    cin >> n;
    for(int i = 1;i < n;i ++) cin >> u >> v >> ta >> tb >> tc,d[i] = ta,g[u].emplace_back(v,ta,tb,tc),g[v].emplace_back(u,ta,tb,tc);
    sort(d+1,d+n),le = unique(d+1,d+n)-d-1;
    for(dfs(1,0),cin >> q;q --;){
        cin >> u >> v >> w;auto [le,we] = lca(u,v);lc = le;
        int l = 0,r = we;
        while(l <= r){
            int mid = (l + r) / 2;
            if(ck(mid)) l = mid + 1; else r = mid - 1;
        }cout << l - 1 << "\n";
    }
}
```
