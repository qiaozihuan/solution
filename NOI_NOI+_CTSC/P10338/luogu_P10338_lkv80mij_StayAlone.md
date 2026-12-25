重要性质：对于一个有 $a$ 张中奖，$b$ 张空奖的盒子，无论第几次抽，抽到奖的概率都是 $\dfrac{a}{a+b}$。

证明一：将抽奖所得序列写下来，那么每个奖在每个位置出现的概率是相等的。

证明二：考虑数学归纳法。

-----------

那么区间减、维护区间答案和以及单点修改都是很简单的，唯一的问题在于不能减多了。考虑到从头至尾最多产生 $n+m$ 个新的非空彩箱，只要能精确地找到这些位置，对其暴力修改复杂度也是正确的。简单地维护区间 $\min$ 即可。

由于求逆元，时间复杂度 $\mathcal O((n+m)
\log nV)$。

[AC record](https://www.luogu.com.cn/record/197807207)

```cpp
int n, q; const int mod = 1e9 + 7;

il ll qpow(ll a, int b) {
    ll ans = 1;
    while (b) {
        if (b & 1) (ans *= a) %= mod;
        (a *= a) %= mod; b >>= 1;
    } return ans;
}

struct setr {
    #define STZ MAXN << 2
    ll ans[STZ], sval[STZ]; int cmi[STZ], add[STZ];

    il void change(int x, int c) {
        add[x] += c; cmi[x] -= c;
        (ans[x] += sval[x] * c) %= mod;
    }

    il void pushdown(int x) {
        if (!add[x]) return;
        change(ls(x), add[x]); change(rs(x), add[x]);
        add[x] = 0;
    }

    il void pushup(int x) {
        sval[x] = (sval[ls(x)] + sval[rs(x)]) % mod;
        cmi[x] = min(cmi[ls(x)], cmi[rs(x)]);
        ans[x] = (ans[ls(x)] + ans[rs(x)]) % mod;
    }

    il void build(int x, int l, int r) {
        if (l == r) {
            int a, b; read(a, b);
            cmi[x] = a + b; sval[x] = a * qpow(a + b, mod - 2) % mod;
            return;
        } int mid = l + r >> 1;
        build(ls(x), l, mid); build(rs(x), mid + 1, r);
        pushup(x);
    }

    il ll query(int x, int l, int r, int ql, int qr) {
        if (l > qr || r < ql) return 0;
        if (l >= ql && r <= qr) return ans[x];
        int mid = l + r >> 1; pushdown(x);
        return (query(ls(x), l, mid, ql, qr) + query(rs(x), mid + 1, r, ql, qr)) % mod;
    }

    il void upd1(int x, int l, int r, int k, int a, int b) {
        if (l == r) {
            if (cmi[x] > 1e9 && sval[x] == 0) cmi[x] = a + b, sval[x] = a * qpow(a + b, mod - 2) % mod;
            else {
                int s = cmi[x] + a + b;
                (a += sval[x] * cmi[x] % mod) %= mod, (b += (1 - sval[x] + mod) * cmi[x] % mod) %= mod;
                sval[x] = a * qpow(a + b, mod - 2) % mod; cmi[x] = s;
            } return;
        } int mid = l + r >> 1; pushdown(x);
        k <= mid ? upd1(ls(x), l, mid, k, a, b) : upd1(rs(x), mid + 1, r, k, a, b);
        pushup(x);
    }

    il void upd2(int x, int l, int r, int ql, int qr, int c) {
        if (l > qr || r < ql) return;
        if (l == r) {
            int k = min(cmi[x], c);
            (ans[x] += k * sval[x]) %= mod;
            if (!(cmi[x] -= k)) sval[x] = 0, cmi[x] = inf;
            return;
        } int mid = l + r >> 1; pushdown(x);
        if (l >= ql && r <= qr) {
            if (cmi[x] <= c) {
                upd2(ls(x), l, mid, ql, qr, c); upd2(rs(x), mid + 1, r, ql, qr, c);
                pushup(x);
            } else change(x, c);
            return;
        } upd2(ls(x), l, mid, ql, qr, c); upd2(rs(x), mid + 1, r, ql, qr, c);
        pushup(x);
    }
} T;

int main() {
    read(n, q); T.build(1, 1, n);
    int op, x, y, c; while (q--) {
        read(op);
        if (op == 1) read(x, y, c), T.upd2(1, 1, n, x, y, c);
        else if (op == 2) read(x, y), printf("%lld\n", T.query(1, 1, n, x, y));
        else read(c, x, y), T.upd1(1, 1, n, c, x, y);
    }
}
```
