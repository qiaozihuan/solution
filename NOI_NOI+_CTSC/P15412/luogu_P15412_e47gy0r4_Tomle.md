非常奇异搞笑，大力维护过了。

因为回滚，主席树维护一下。

考虑查询时，主席树上分别二分出比 $a_n$ 大和小的最大下标，分别为 $d_1,d_2$，假定 $l\in[1,\min(d_1,d_2)]$ 都是合法的，不合法当且仅当 $a_l$ 是 $[1,n]$ 的后缀 $\min/\max$，减掉即可。

后缀 $\min/\max$ 的和可以直接主席树上二分+区间覆盖，但空间不行。

有一个神秘想法：插入了一个 $x$ 后，无论怎么变化 $x$ 前面的数不变，即 $x$ 前面的后缀 $\min/\max$ 不变，每次二分出第一个小于等于或大于等于 $x$ 的数即可维护后缀 $\min/\max$ 之和。

场上写的史：

```cpp
struct Seg {
    int ls, rs, mn, mx, sm;
    #define ls(p) tr[p].ls
    #define rs(p) tr[p].rs
    #define mn(p) tr[p].mn
    #define mx(p) tr[p].mx
    #define sm(p) tr[p].sm
} tr[N * 50];
#define M (L + R >> 1)

int n, o, op, x, lst;
int rt[N], tot;
int sm2[N], sm3[N], val[N];

ilv pushup(int p) {
    mn(p) = min(mn(ls(p)), mn(rs(p)));
    mx(p) = max(mx(ls(p)), mx(rs(p)));
    sm(p) = (sm(ls(p)) + sm(rs(p))) % mod;
}
int update(int p, int x, int k, int L, int R) {
    if (L == R) {
    // cout << "! " << x << " " << L << " " << k << endl;
        int q = ++tot; tr[q] = tr[p];
        ckmn(mn(q), k), ckmx(mx(q), k), sm(q) = (0ll + sm(q) + k) % mod;
        return q;
    }
    int q = ++tot; tr[q] = tr[p];
    if (x <= M) ls(q) = update(ls(p), x, k, L, M);
    else rs(q) = update(rs(p), x, k, M + 1, R);
    pushup(q); return q;
}
int q1(int p, int x, int L, int R) {
    // cout << p << " " << x << " " << L << " " << R << " " << mn(rs(p)) << endl;
    if (!p) return 0;
    if (L == R) return mn(p) < x ? L : 0;
    if (mn(rs(p)) < x) return q1(rs(p), x, M + 1, R);
    return q1(ls(p), x, L, M);
}
int q2(int p, int x, int L, int R) {
    if (!p) return 0;
    if (L == R) return mx(p) > x ? L : 0;
    if (mx(rs(p)) > x) return q2(rs(p), x, M + 1, R);
    return q2(ls(p), x, L, M);
}
int q3(int p, int l, int r, int L, int R) {
    if (l <= L && r >= R || !p) return sm(p);
    if (r <= M) return q3(ls(p), l, r, L, M);
    if (l > M)  return q3(rs(p), l, r, M + 1, R);
    return (q3(ls(p), l, r, L, M) + q3(rs(p), l, r, M + 1, R)) % mod;
}
int q4(int p, int l, int r, int L, int R) {
    if (l <= L && r >= R || !p) return mn(p);
    if (r <= M) return q4(ls(p), l, r, L, M);
    if (l > M)  return q4(rs(p), l, r, M + 1, R);
    return min(q4(ls(p), l, r, L, M), q4(rs(p), l, r, M + 1, R));
}
int q5(int p, int l, int r, int L, int R) {
    if (l <= L && r >= R || !p) return mx(p);
    if (r <= M) return q5(ls(p), l, r, L, M);
    if (l > M)  return q5(rs(p), l, r, M + 1, R);
    return max(q5(ls(p), l, r, L, M), q5(rs(p), l, r, M + 1, R));
}
vector <tuple <int, int, int> > seg;
void pia(int p, int l, int r, int L, int R) {
    if (l > r) return;
    if (l <= L && r >= R) return seg.pb({p, L, R});
    if (l <= M) pia(ls(p), l, r, L, M);
    if (r > M)  pia(rs(p), l, r, M + 1, R);
}
int q6(int p, int x, int k, int L, int R) {
    seg.clear(), pia(p, 1, x, 1, n);
    reverse(all(seg));
    for (auto [p, L, R] : seg) {
        if (!p) continue;
        if (mn(p) <= k) {
            while (L != R) {
                if (rs(p) && mn(rs(p)) <= k) p = rs(p), L = M + 1;
                else p = ls(p), R = M;
            }
            return L;
        }
    }
    return 0;
}
int q7(int p, int x, int k, int L, int R) {
    seg.clear(), pia(p, 1, x, 1, n);
    reverse(all(seg));
    for (auto [p, L, R] : seg) {
        if (!p) continue;
        if (mx(p) >= k) {
            while (L != R) {
                if (rs(p) && mx(rs(p)) >= k) p = rs(p), L = M + 1;
                else p = ls(p), R = M;
            }
            return L;
        }
    }
    return 0;
}
void solve() {
    mn(0) = INT_MAX, mx(0) = INT_MIN;
    rd(n), rd(o);
    rep(i, 1, n) {
        rd(op), rd(x);
        val[i] = x;
        x ^= o * lst;
        if (op == 2) rt[i] = rt[x];
        else {
            int p3 = q6(rt[i - 1], n, x, 1, n), p4 = q7(rt[i - 1], n, x, 1, n);
            rt[i] = update(rt[i - 1], i, x, 1, n);
            int p1 = q1(rt[i], x, 1, n), p2 = q2(rt[i], x, 1, n);
            // cout << i << " " << p1 << " " << p2 << endl;
            sm2[i] = (0ll + sm2[p3] + x) % mod;
            sm3[i] = (0ll + sm3[p4] + x) % mod;
            // cout << i << " " << p1 << " " << p2 << " " << p3 << " " << p4 << endl;
            if (!p1 || !p2) { lst = 0, puts("0"); continue; }
            int ans = q3(rt[i], 1, min(p1, p2), 1, n);
            // cout << "  " << ans << endl;
            if (p1 < p2) {
                p2 = q7(rt[i], p1, q5(rt[i], p1, n, 1, n), 1, n);
                ans = (ans - sm2[p1] + mod) % mod;
                ans = (0ll + ans - sm3[p2] + mod) % mod;
            } else {
                p1 = q6(rt[i], p2, q4(rt[i], p2, n, 1, n), 1, n);
                ans = (ans - sm3[p2] + mod) % mod;
                ans = (0ll + ans - sm2[p1] + mod) % mod;
            }
            wrt(lst = ans), putchar(10);  
        }
    }
}
```
