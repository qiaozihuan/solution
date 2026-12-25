好厉害的题。

用 $[l, r][x, y]$ 表示左端点在 $[l, r]$，右端点在 $[x, y]$ 的答案和。

考虑先找到区间最小值的位置 $p$，答案分为三类：

- 跨越位置 $p$
- $[l, p-1][l, p-1]$
- $[p+1,r][p+1,r]$

第一类很容易。第二类和第三类是对称的。

考虑第二类，使用差分。

$[l, p-1][l, p-1] = [l, n][l, n]-[p, n][p, n]-[l,p-1][p, n]$。

于是想要预处理 $f_i=[i,n][i, n]$。

显然 $f_i=f_{i+1}+[i, i][i, n]$。

设 $F_i=[i, i][i, n]$，考虑 $i$ 右边第一个小于 $a_i$ 的位置 $nxt$，则对于 $j\geq nxt$，区间 $[i, j]$ 的最小值显然等于区间 $[nxt, j]$ 的最小值；而对于 $j<nxt$，区间 $[i, j]$ 的最小值就是 $a_i$。故有 $F_i=F_{nxt}+a_i(nxt-i)$。

再考虑 $[l, p-1][p, n]$ 的答案。由于 $p$ 是区间最小值，对于 $j\in[l, p)$，$[j, j][p, n]=[p, p][p, n]=F_p$，所以答案就是 $F_p\times (p-l)$。

瓶颈在于区间最值的预处理，ST 表即可做到 $\mathcal O(n\log n+q)$。

[AC record](https://www.luogu.com.cn/record/214742718)

```cpp
int n, q, a[MAXN], mi[20][MAXN], typ; vector <int> st;
ull f[MAXN], F[MAXN], g[MAXN], G[MAXN], sum;

il int comb(int x, int y) {
    return a[x] < a[y] ? x : y;
}

il int query(int l, int r) {
    int k = __lg(r - l + 1);
    return comb(mi[k][l], mi[k][r - (1 << k) + 1]);
}

ull s, _a, b, c, lstans;
ull get() {
    return s ^= (_a + b * lstans) % c;
}

int main() {
    read(n, q, typ); rer(i, 1, n, a), mi[0][i] = i;
    rep1(i, 1, 16) rep1(j, 1, n - (1 << i - 1)) mi[i][j] = comb(mi[i - 1][j], mi[i - 1][j + (1 << i - 1)]);
    st.eb(n + 1);
    rep2(i, n, 1) {
        while (st.size() && a[st.back()] > a[i]) st.pop_back();
        int nxt = st.back(); st.eb(i);
        f[i] = f[i + 1] + (F[i] = F[nxt] + ull(nxt - i) * a[i]);
    } st.clear(); st.eb(0);
    rep1(i, 1, n) {
        while (st.size() && a[st.back()] > a[i]) st.pop_back();
        int lst = st.back(); st.eb(i);
        g[i] = g[i - 1] + (G[i] = G[lst] + ull(i - lst) * a[i]);
    }
    if (typ == 0) {
        int l, r; while (q--) {
            read(l, r); int p = query(l, r);
            ll ans = a[p] * ull(p - l + 1) * (r - p + 1);
            ans += f[l] - f[p] - F[p] * (p - l);
            ans += g[r] - g[p] - G[p] * (r - p);
            sum ^= ans;
        }
    } else {
        read(s, _a, b, c); int l, r;
        while (q--) {
            l = get() % n + 1, r = get() % n + 1;
            if (l > r) swap(l, r);
            int p = query(l, r);
            lstans = a[p] * ull(p - l + 1) * (r - p + 1);
            lstans += f[l] - f[p] - F[p] * (p - l);
            lstans += g[r] - g[p] - G[p] * (r - p);
            sum ^= lstans;
        }
    } cout << sum << endl;
    return 0;
}
```
