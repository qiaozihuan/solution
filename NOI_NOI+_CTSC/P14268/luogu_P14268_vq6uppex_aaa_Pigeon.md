## 题解

套路题。

设 $ p_i $ 为所有历史中包含 $ i $ 的连续亮灯段的右端点的最大值（若不存在则为 $ i - 1 $），则答案为 $ \sum (p_i - i + 1) $。

我们可以用一个 set 维护当前的连续段（均摊可以做到 $ O((n + q) \log n) $），然后就变成了区间取 $ max $，区间和。

吉司机线段树即可，时间复杂度 $ O((n + q) \log n) $。

## 代码

330 ms（常数巨大，根本没卡常），截至 2025/10/21 的最优解

```cpp
#include <bits/stdc++.h>
#define Code using
#define by namespace
#define zzx std
Code by zzx;

const int N = 300000;
const int inf = 0x3f3f3f3f;

struct Stree {
    int mi, se, cnt;
    int tag;
    long long tot;

    Stree() {
        mi = se = inf; cnt = tag = 0;
        tot = 0ll;
    }
}tr[4 * N + 10];

int n, q;
string S; int c[N + 10];
set<pair<int, int> > st;
set<pair<int, int> >::iterator it;

Stree merge(Stree u, Stree v) {
    Stree res; res.tot = u.tot + v.tot;
    if(u.mi < v.mi) {
        res.mi = u.mi; res.cnt = u.cnt;
        res.se = min(u.se, v.mi);
    }
    else if(u.mi == v.mi) {
        res.mi = u.mi; res.cnt = u.cnt + v.cnt;
        res.se = min(u.se, v.se);
    }
    else {
        res.mi = v.mi; res.cnt = v.cnt;
        res.se = min(u.mi, v.se);
    }
    return res;
}

void pushdown(int p) {
    if(tr[p * 2].mi < tr[p].tag) {
        tr[p * 2].tot += (long long)tr[p * 2].cnt * (long long)(tr[p].tag - tr[p * 2].mi);
        tr[p * 2].tag = tr[p * 2].mi = tr[p].tag;
    }
    if(tr[p * 2 + 1].mi < tr[p].tag) {
        tr[p * 2 + 1].tot += (long long)tr[p * 2 + 1].cnt * (long long)(tr[p].tag - tr[p * 2 + 1].mi);
        tr[p * 2 + 1].tag = tr[p * 2 + 1].mi = tr[p].tag;
    }
    tr[p].tag = 0;
}

void build(int s, int t, int p) {
    if(s == t) {
        tr[p].mi = c[s]; tr[p].cnt = 1;
        tr[p].tot = (long long)c[s];
        return;
    }
    int mid = (s + t) >> 1;
    build(s, mid, p * 2); build(mid + 1, t, p * 2 + 1);
    tr[p] = merge(tr[p * 2], tr[p * 2 + 1]);
}

void update(int s, int t, int p, int l, int r, int x) {
    if(l <= s && t <= r) {
        if(x <= tr[p].mi) return;
        else if(x < tr[p].se) {
            tr[p].tot += (long long)tr[p].cnt * (long long)(x - tr[p].mi);
            tr[p].tag = tr[p].mi = x;
            return;
        }
    }
    pushdown(p); int mid = (s + t) >> 1;
    if(l <= mid) update(s, mid, p * 2, l, r, x);
    if(mid < r) update(mid + 1, t, p * 2 + 1, l, r, x);
    tr[p] = merge(tr[p * 2], tr[p * 2 + 1]);
}

int query(int s, int t, int p, int x) {
    if(s == t) return tr[p].tot;
    pushdown(p); int mid = (s + t) >> 1;
    if(x <= mid) return query(s, mid, p * 2, x);
    return query(mid + 1, t, p * 2 + 1, x);
}

long long Query() {
    return tr[1].tot - (long long)n * (long long)(n - 1) / 2ll;
}

int main() {
    ios::sync_with_stdio(0); cin.tie(0); cout.tie(0);
    cin >> n >> q; cin >> S;
    for(int l = 1, r; l <= n; l = r + 1) {
        r = l;
        if(S[l - 1] == '0') {
            c[l] = l - 1; continue;
        }
        while(r < n) {
            if(S[r] == '1') ++r;
            else break;
        }
        for(int i = l; i <= r; ++i) c[i] = r;
        st.insert(make_pair(l, r));
    }
    build(1, n, 1);
    cout << Query() << '\n';
    while(q--) {
        int opt, l, r; cin >> l >> r >> opt;
        while(true) {
            it = st.lower_bound(make_pair(l, 0));
            if(it == st.end()) break;
            if(it->second <= r) st.erase(it);
            else if(it->first <= r) {
                int tmp = it->second;
                st.erase(it); st.insert(make_pair(r + 1, tmp));
                break;
            }
            else break;
        }
        it = st.lower_bound(make_pair(l, 0));
        if(it != st.begin()) {
            it = prev(it);
            if(it->second > r) {
                int tmpl = it->first, tmpr = it->second;
                st.erase(it);
                st.insert(make_pair(tmpl, l - 1));
                st.insert(make_pair(r + 1, tmpr));
            }
            else if(it->second >= l) {
                int tmp = it->first;
                st.erase(it);
                st.insert(make_pair(tmp, l - 1));
            }
        }
        if(opt == 1) {
            st.insert(make_pair(l, r));
            int tmpl = l, tmpr = r;
            it = st.find(make_pair(l, r));
            if(it != st.begin()) {
                it = prev(it);
                if(it->second == l - 1) {
                    tmpl = it->first; st.erase(it);
                }
            }
            it = st.find(make_pair(l, r));
            if(next(it) != st.end()) {
                it = next(it);
                if(it->first == r + 1) {
                    tmpr = it->second; st.erase(it);
                }
            }
            it = st.find(make_pair(l, r)); st.erase(it);
            st.insert(make_pair(tmpl, tmpr));
            update(1, n, 1, tmpl, tmpr, tmpr);
        }
        cout << Query() << '\n';
    }
    return 0;
}
```
