大家好，我非常讨厌线段树，于是我用吉司机线段树过了此题。（吉司机线段树要维护最小值，结果我维护了最大值导致 6 次罚时）

题意：

给定长度为 $n$ 的整数序列 $a_1, a_2, \cdots, a_n$，第 $i$ 次修改会将 $a_{x_i}$ 的值增加 $v_i$。在每次修改之后，回答以下询问：令 $f_i = \max(a_1, a_2, \cdots, a_i)$ 以及 $g_i = \max(a_i, a_{i + 1}, \cdots, a_n)$，计算 $\sum\limits_{i = 1}^n \left( \min(f_i, g_i) - a_i \right)$

对两个前缀最大值和后缀最大值取 $\min$ 太黑暗了，将其转化为 $\sum\limits_{i = 1}^n \left(f_i + g_i - \max(f_i,g_i) - a_i \right)$。然后我们就只用维护 $f,g$。用吉司机线段树维护 $f,g$ 即可。还有，记得开 int128。

代码：

```
#include <bits/stdc++.h>
using namespace std;
typedef long long ll;

const ll Pig = 1e5 + 10;

long long a[Pig], sum;

struct node {
    ll sum, mx2, mx, len, cnt_mx, tag = -1;

    void chg(ll v) {
        if (v == -1)
            return ;

        if (mx <= v) {
            sum += cnt_mx * (v - mx);
            mx = v;
            tag = v;
        }
    }
};

struct s_t {
#define ls(i) (i << 1)
#define rs(i) ((i << 1) | 1)
    node tr[Pig << 2];

    void push_up(ll i) {
        tr[i].len = tr[ls(i)].len + tr[rs(i)].len;
        tr[i].sum = tr[ls(i)].sum + tr[rs(i)].sum;
        tr[i].mx = min(tr[ls(i)].mx, tr[rs(i)].mx);
        tr[i].cnt_mx = (tr[ls(i)].mx == tr[i].mx ? tr[ls(i)].cnt_mx : 0)
                     + (tr[rs(i)].mx == tr[i].mx ? tr[rs(i)].cnt_mx : 0);
        tr[i].mx2 = 1e32;

        for (ll j : {tr[ls(i)].mx2, tr[rs(i)].mx2, tr[ls(i)].mx, tr[rs(i)].mx})
            if (j != tr[i].mx)
                tr[i].mx2 = min(tr[i].mx2, j);
    }

    void push_down(ll i) {
        tr[ls(i)].chg(tr[i].tag);
        tr[rs(i)].chg(tr[i].tag);
        tr[i].tag = -1;
    }

    void build(vector<ll> &v, ll i, ll l, ll r) {
        if (l == r) {
            tr[i].len = tr[i].cnt_mx = 1;
            tr[i].mx = tr[i].sum = v[l];
            tr[i].mx2 = 1e32;
            tr[i].tag = -1;
            return ;
        }

        tr[i].tag = -1;
        ll m = ((l + r) >> 1);
        build(v, ls(i), l, m);
        build(v, rs(i), m + 1, r);
        push_up(i);
    }

    void upd(ll i, ll l, ll r, ll s, ll t, ll v) {
        if (tr[i].mx > v)
            return ;

        if (l <= s and t <= r) {
            if (v < tr[i].mx2) {
                tr[i].chg(v);
                return ;
            }
        }

        ll m = ((s + t) >> 1);
        push_down(i);

        if (l <= m)
            upd(ls(i), l, r, s, m, v);
        if (r > m)
            upd(rs(i), l, r, m + 1, t, v);

        push_up(i);
    }
} f, g, mx;

void write(ll x) {
    if (x > 9)
        write(x / 10);

    putchar(x % 10 + '0');
}

void solve() {
    long long n, q;
    cin >> n;
    sum = 0;

    vector<ll> f_(n + 2), g_(n + 2), mx_(n + 2);

    for (ll i = 1; i <= n; i++) {
        cin >> a[i];
        sum += a[i];
        f_[i] = max(f_[i - 1], ll(a[i]));
    }

    for (ll i = n; i >= 1; i--) {
        g_[i] = max(g_[i + 1], ll(a[i]));
        mx_[i] = max(f_[i], g_[i]);
    }

    f.build(f_, 1, 1, n);
    g.build(g_, 1, 1, n);
    mx.build(mx_, 1, 1, n);

    cin >> q;

    for (; q; q--) {
        long long x, v;
        cin >> x >> v;
        a[x] += v;
        sum += v;
        f.upd(1, x, n, 1, n, a[x]);
        mx.upd(1, x, n, 1, n, a[x]);
        g.upd(1, 1, x, 1, n, a[x]);
        mx.upd(1, 1, x, 1, n, a[x]);

        write(f.tr[1].sum + g.tr[1].sum - mx.tr[1].sum - sum);
        putchar('\n');
    }
}

int main() {
    ios_base::sync_with_stdio(0);
    cin.tie(0);
    long long t;
    cin >> t;

    for (; t; t--)
        solve();

    return 0;
}
//多测不清空，爆零两行泪。
```
