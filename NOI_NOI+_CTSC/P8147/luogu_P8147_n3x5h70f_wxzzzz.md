### 思路

将 $s$ 经过 AC 自动机上的点以及 $t_0$ 建虚树，于是所有在 $s$ 中出现过的串的点都在虚树上。考虑二分答案，在虚树上统计 $cnt_i\times w_i\ge mid$ 的点数。

注意到虚树上一条边 $(x,y)$ 上所有点的 $cnt$ 都是 $y$ 的子树大小 $b_y$，因此只需统计原树这条路径上 $w_i\ge\lceil\frac{mid}{b_y}\rceil$ 的 $i$ 的数量，直接用主席树维护，复杂度总共 $O(n\log^2n)$。

### 代码

```cpp
#include <bits/stdc++.h>
#define ll long long
#define ull unsigned ll
#define pll pair<ll,ll>
#define fs first
#define sc second
#define all(v) v.begin(),v.end()
#define pb push_back
#define ppb pop_back
#define getc getchar
#define putc putchar
#define N 500005
using namespace std;
const ll nv = 1e3;
vector<ll> e[N];
inline void add(ll x, ll y) {
    e[x].pb(y);
}
struct ACAM {
    ll idt, ft[N], t[N][26];
    inline ll insert(string s) {
        ll p = 0;
        for (auto j : s) {
            ll c = j - 'a';
            if (!t[p][c])
                t[p][c] = ++idt;
            p = t[p][c];
        }
        return p;
    }
    inline void build() {
        queue<ll> q;
        for (ll i = 0; i < 26; i++)
            if (t[0][i])
                q.push(t[0][i]);
        while (q.size()) {
            ll x = q.front();
            q.pop();
            for (ll i = 0; i < 26; i++) {
                ll &y = t[x][i];
                if (y) {
                    ft[y] = t[ft[x]][i];
                    q.push(y);
                } else
                    y = t[ft[x]][i];
            }
        }
        for (ll i = 1; i <= idt; i++)
            add(ft[i], i);
    }
    inline void print() {
        cerr << "edge:\n";
        for (ll i = 0; i <= idt; i++)
            for (ll j = 0; j < 26; j++)
                if (t[i][j])
                    cerr << i << ' ' << t[i][j] << ' ' << char(j + 'a') << '\n';
        cerr << "\nlink:\n";
        for (ll i = 1; i <= idt; i++)
            cerr << ft[i] << ' ' << i << '\n';
    }
} acam;
struct SGT {
    ll idt, rt[N];
    struct node {
        ll ls, rs, sum;
    } t[N * 20];
    inline void pushup(ll p) {
        t[p].sum = t[t[p].ls].sum + t[t[p].rs].sum;
    }
    inline void change(ll p, ll &q, ll l, ll r, ll x, ll k) {
        q = ++idt, t[q] = t[p];
        if (l == r) {
            t[q].sum += k;
            return;
        }
        ll mid = l + r >> 1;
        if (x <= mid)
            change(t[p].ls, t[q].ls, l, mid, x, k);
        else
            change(t[p].rs, t[q].rs, mid + 1, r, x, k);
        pushup(q);
    }
    inline ll query(ll p, ll q, ll l, ll r, ll ql, ll qr) {
        if (ql > qr)
            return 0;
        if (l >= ql && r <= qr)
            return t[q].sum - t[p].sum;
        ll mid = l + r >> 1, ret = 0;
        if (ql <= mid)
            ret += query(t[p].ls, t[q].ls, l, mid, ql, qr);
        if (mid < qr)
            ret += query(t[p].rs, t[q].rs, mid + 1, r, ql, qr);
        return ret;
    }
} sgt;
ll n, m, ts, b[N], d[N], sz[N], son[N], top[N], dfn[N];
vector<ll> w[N], e1[N];
inline void add1(ll x, ll y) {
    e1[x].pb(y);
}
inline void dfs1(ll x) {
    sz[x] = 1;
    for (auto y : e[x]) {
        d[y] = d[x] + 1;
        sgt.rt[y] = sgt.rt[x];
        for (auto i : w[y])
            sgt.change(sgt.rt[y], sgt.rt[y], 1, nv, i, 1);
        dfs1(y), sz[x] += sz[y];
        if (!son[x] || sz[y] > sz[son[x]])
            son[x] = y;
    }
}
inline void dfs2(ll x, ll tp) {
    top[x] = tp, dfn[x] = ++ts;
    if (son[x])
        dfs2(son[x], tp);
    for (auto y : e[x])
        if (y != son[x])
            dfs2(y, y);
}
inline ll LCA(ll x, ll y) {
    while (top[x] != top[y]) {
        if (d[top[x]] < d[top[y]])
            swap(x, y);
        x = acam.ft[top[x]];
    }
    return d[x] < d[y] ? x : y;
}
inline void uniq(vector<ll> &v) {
    ll lim = unique(all(v)) - v.begin();
    while (v.size() > lim)
        v.ppb();
}
inline void dfs3(ll x) {
    for (auto y : e1[x])
        dfs3(y), b[x] += b[y];
}
vector<pll> lk;
inline bool check(ll mid, ll k) {
    ll sum = 0;
    for (auto i : lk) {
        ll x = i.fs, y = i.sc;
        sum += sgt.query(sgt.rt[x], sgt.rt[y], 1, nv, (mid - 1) / b[y] + 1, nv);
    }
    return sum >= k;
}
int main() {
    ios::sync_with_stdio(0);
    cin.tie(0);
    cin >> n >> m;
    for (ll i = 1; i <= n; i++) {
        string s;
        cin >> s;
        ll x;
        cin >> x;
        w[acam.insert(s)].pb(x);
    }
    acam.build();
    d[0] = 1, dfs1(0), dfs2(0, 0);
    while (m--) {
        string s;
        ll k, p = 0;
        cin >> s >> k;
        vector<ll> tp;
        tp.pb(0);
        for (auto i : s) {
            ll c = i - 'a';
            p = acam.t[p][c];
            tp.pb(p), b[p]++;
        }
        sort(all(tp), [&](ll x, ll y) {
            return dfn[x] < dfn[y];
        });
        uniq(tp);
        ll sz = tp.size();
        for (ll i = 1; i < sz; i++)
            tp.pb(LCA(tp[i - 1], tp[i]));
        sort(all(tp), [&](ll x, ll y) {
            return dfn[x] < dfn[y];
        });
        uniq(tp);
        lk.clear();
        for (ll i = 1; i < tp.size(); i++) {
            ll lca = LCA(tp[i - 1], tp[i]);
            add1(lca, tp[i]);
            lk.pb({lca, tp[i]});
        }
        dfs3(tp[0]);
        ll l = 1, r = 1e8, mid, ans = 0;
        while (l <= r) {
            mid = l + r >> 1;
            if (check(mid, k))
                ans = mid, l = mid + 1;
            else
                r = mid - 1;
        }
        cout << ans << '\n';
        for (auto i : tp)
            b[i] = 0, e1[i].clear();
    }
    return 0;
```
