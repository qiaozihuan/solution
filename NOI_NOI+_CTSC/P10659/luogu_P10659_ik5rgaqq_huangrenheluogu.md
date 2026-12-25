前四个操作可以简单使用线段树加重链剖分简单维护。第五个操作可以用平衡树维护。于是就是树剖 + 平衡树即可。

对于序列反转，可以把 $x\to y$ 的路径在 dfn 序上找出来，然后拼接起来，翻转之后再插回去。这些操作是平衡树的简单操作，我用 fhq-Treap 维护。

由于题目中保证了 $x\to y$ 是祖先到孩子的路径，所以顺序是一样的。如果不是这样的路径，感觉需要把两边路径取出来把一边翻转，会让代码更加复杂一些。

```cpp
#include<bits/stdc++.h>
#define pii pair<int, int>
#define fi first
#define se second
#define ll long long
using namespace std;
const int N = 5e4 + 5, inf = 0x3f3f3f3f;
int n, m, Rt, rt, u, v, x, y, z, fa[N];
int dfn[N], hs[N], sz[N], idx, rdfn[N], top[N];
char opt[15];
int dep[N], rt1, rt2, rt3, lst, nrt, lca;
ll ans;
vector<int> G[N], rts;
vector<pii> vc;
inline void dfs(int x, int ff = 0){
    fa[x] = ff, sz[x] = 1;
    dep[x] = dep[ff] + 1;
    for(int y : G[x]){
        if(y == ff) continue ;
        dfs(y, x);
        sz[x] += sz[y];
        if(sz[hs[x]] < sz[y]) hs[x] = y;
    }
}
inline void dfs2(int x, int tp = -1){
    if(!(~tp)) tp = x;
    top[x] = tp;
    rdfn[dfn[x] = ++idx] = x;
    if(!hs[x]) return ;
    dfs2(hs[x], tp);
    for(int y : G[x]) if((y ^ fa[x]) && (y ^ hs[x])){
        dfs2(y);
    }
}
#define ls t[p].lc
#define rs t[p].rc
struct tree{
    int lc, rc, mx, mn, tag, pri, sz, rot, val;
    ll sum;
    inline void rotate(){
        swap(lc, rc);
        rot ^= 1;
    }
    inline void upd(int v){
        mx += v;
        mn += v;
        sum += 1ll * v * sz;
        tag += v;
        val += v;
    }
}t[N];
inline void push_down(int p){
    if(t[p].rot){
        if(ls) t[ls].rotate();
        if(rs) t[rs].rotate();
        t[p].rot = 0;
    }
    if(t[p].tag){
        if(ls) t[ls].upd(t[p].tag);
        if(rs) t[rs].upd(t[p].tag);
        t[p].tag = 0;
    }
}
inline void push_up(int p){
    t[p].sz = t[ls].sz + t[rs].sz + 1;
    t[p].mn = min({t[ls].mn, t[rs].mn, t[p].val});
    t[p].mx = max({t[ls].mx, t[rs].mx, t[p].val});
    t[p].sum = t[ls].sum + t[rs].sum + t[p].val;
}
inline void split(int p, int &x, int &y, int v){
    if(!p){
        x = y = 0;
        return ;
    }
    push_down(p);
    if(t[ls].sz >= v){
        y = p;
        split(ls, x, t[y].lc, v);
        push_up(y);
    }
    else{
        x = p;
        split(rs, t[x].rc, y, v - t[ls].sz - 1);
        push_up(x);
    }
}
inline int Merge(int p, int q){
    if(!p || !q){
        return p | q;
    }
    push_down(p), push_down(q);
    if(t[p].pri < t[q].pri){
        t[p].rc = Merge(t[p].rc, q);
        push_up(p);
        return p;
    }
    else{
        t[q].lc = Merge(p, t[q].lc);
        push_up(q);
        return q;
    }
    return -1;
}
inline void get(int x, int y){
    vc.clear();
    if(dep[x] < dep[y]) swap(x, y);
    while(top[x] ^ top[y]){
        vc.push_back({dfn[top[x]], dfn[x]});
        x = fa[top[x]];
    }
    vc.push_back({dfn[y], dfn[x]});
}
inline int getlca(int x, int y){
    while(top[x] ^ top[y]){
        if(dep[top[x]] > dep[top[y]]) x = fa[top[x]];
        else y = fa[top[y]];
    }
    return dep[x] < dep[y] ? x : y;
}
inline void chkmax(ll &x, int y){
    if(x < y) x = y;
}
inline void chkmin(ll &x, int y){
    if(x > y) x = y;
}
int main(){
    // freopen("data.in", "r", stdin);
    // freopen("code.out", "w", stdout);
    scanf("%d%d%d", &n, &m, &Rt);
    for(int i = 1; i < n; i++){
        scanf("%d%d", &u, &v);
        G[u].push_back(v), G[v].push_back(u);
    }
    t[0].mn = inf;
    dfs(Rt);
    dfs2(Rt);
    for(int i = 1; i <= n; i++){
        t[rdfn[i]].pri = rand();
        t[rdfn[i]].sz = 1;
        rt = Merge(rt, rdfn[i]);
        // printf("dfn[%d] = %d\n", i, dfn[i]);
    }
    while(m--){
        scanf("%s", opt);
        if(opt[2] == 'c'){
            scanf("%d%d%d", &x, &y, &z);
            get(x, y);
            for(pii e : vc){
                split(rt, rt1, rt2, e.se);
                split(rt1, rt1, rt3, e.fi - 1);
                t[rt3].upd(z);
                rt = Merge(Merge(rt1, rt3), rt2);
            }
            // printf("rt = %d\n", rt);
            // for(int i = 1; i <= n; i++){
            //     printf("%d : %d %d %lld %d\n", i, t[i].lc, t[i].rc, t[i].sum, t[i].tag);
            // }
        }
        if(opt[2] == 'm'){
            scanf("%d%d", &x, &y);
            ans = 0ll;
            lca = getlca(x, y);
            get(x, lca);
            for(pii e : vc){
                split(rt, rt1, rt2, e.se);
                split(rt1, rt1, rt3, e.fi - 1);
                ans += t[rt3].sum;
                // cerr << e.fi << ' ' << e.se << ' ' << t[rt3].sum << endl;
                rt = Merge(Merge(rt1, rt3), rt2);
            }
            get(y, lca);
            for(pii e : vc){
                split(rt, rt1, rt2, e.se);
                split(rt1, rt1, rt3, e.fi - 1);
                // cerr << e.fi << ' ' << e.se << ' ' << t[rt3].sum << endl;
                ans += t[rt3].sum;
                rt = Merge(Merge(rt1, rt3), rt2);
            }
            get(lca, lca);
            for(pii e : vc){
                split(rt, rt1, rt2, e.se);
                split(rt1, rt1, rt3, e.fi - 1);
                ans -= t[rt3].sum;
                // cerr << e.fi << ' ' << e.se << ' ' << -t[rt3].sum << endl;
                rt = Merge(Merge(rt1, rt3), rt2);
            }
            printf("%lld\n", ans);
        }
        if(opt[2] == 'j'){
            scanf("%d%d", &x, &y);
            ans = 0ll;
            lca = getlca(x, y);
            get(x, lca);
            for(pii e : vc){
                split(rt, rt1, rt2, e.se);
                split(rt1, rt1, rt3, e.fi - 1);
                chkmax(ans, t[rt3].mx);
                rt = Merge(Merge(rt1, rt3), rt2);
            }
            get(y, lca);
            for(pii e : vc){
                split(rt, rt1, rt2, e.se);
                split(rt1, rt1, rt3, e.fi - 1);
                chkmax(ans, t[rt3].mx);
                rt = Merge(Merge(rt1, rt3), rt2);
            }
            printf("%lld\n", ans);
        }
        if(opt[2] == 'n'){
            scanf("%d%d", &x, &y);
            ans = inf;
            lca = getlca(x, y);
            get(x, lca);
            for(pii e : vc){
                split(rt, rt1, rt2, e.se);
                split(rt1, rt1, rt3, e.fi - 1);
                chkmin(ans, t[rt3].mn);
                rt = Merge(Merge(rt1, rt3), rt2);
            }
            get(y, lca);
            for(pii e : vc){
                split(rt, rt1, rt2, e.se);
                split(rt1, rt1, rt3, e.fi - 1);
                chkmin(ans, t[rt3].mn);
                rt = Merge(Merge(rt1, rt3), rt2);
            }
            printf("%lld\n", ans);
        }
        if(opt[2] == 'v'){
            scanf("%d%d", &x, &y);
            get(x, y);
            reverse(vc.begin(), vc.end());
            nrt = 0;
            lst = 0;
            rts.clear();
            int sz = vc.size();
            assert(sz <= 20);
            for(pii x : vc){
                split(rt, rt1, rt2, x.fi - 1 - lst);
                split(rt2, rt3, rt, x.se - x.fi + 1);
                rts.push_back(rt1);
                nrt = Merge(nrt, rt3);
                lst = x.se;
            }
            rts.push_back(rt);
            // assert(rts.size() == sz + 1);
            t[nrt].rotate();
            rt = rts[0];
            for(int i = 1; i <= sz; i++){
                split(nrt, rt1, nrt, vc[i - 1].se - vc[i - 1].fi + 1);
                rt = Merge(rt, rt1);
                rt = Merge(rt, rts[i]);
            }
        }
    }
    return 0;
}
```
