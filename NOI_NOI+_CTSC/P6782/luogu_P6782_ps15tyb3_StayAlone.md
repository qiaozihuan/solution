考虑怎样计算答案。设 $f(u)$ 表示 $u$ 子树内的点数，则答案为 $\dbinom{f(u)}{2}-\sum\limits_{v\in son(u)}\dbinom{f(v)}{2}$。

查询区间内的 $f(u)$ 转到 dfs 序上就是二维数点问题。若 $u$ 的儿子数量不超过 $B$，则就是插入 $n$ 个点，询问 $qB$ 次。使用 $\mathcal O(\sqrt n)\sim \mathcal O(1)$ 的分块即可做到 $\mathcal O(n\sqrt n+qB)$。

对于儿子数量超过 $B$ 的情况，考虑用上面的做法处理前 $B$ 个重儿子。这样，所有点的轻儿子大小之和为 $\mathcal O(n\log_{B+1}n)$。将 $x$ 相同的询问挂到一起处理，使用莫队，即查询区间内在同一子树的点对数。离散化后，对于点数 $n_i$，询问 $m_i$ 的莫队，可做到 $\mathcal O(n_i
\sqrt m_i)$。而 $\mathcal O(\sum n_i\sqrt m_i)=\mathcal O(\sum n_i\sqrt{\sum m_i})=\mathcal O(n\sqrt m\log_{B+1}n)$。

显然，$B=\sqrt n$ 时，可平衡到 $\mathcal O(n\sqrt n+n\sqrt m+q\sqrt n)$。不过冷静分析一下，轻儿子大小之和极难卡满，莫队常数也较小，于是 $B=3$ 时就可以跑极快了。

[AC record](https://www.luogu.com.cn/record/217163905)

```cpp
const int B = 3;
int n, m, rt, stp, dfn[MAXN], siz[MAXN], son[B][MAXN];
vector <int> lnk[MAXN], qu1[MAXN], qu2[MAXN];
ll ans[MAXN];

il void add(const int &x, const int &y) {
    lnk[x].eb(y); lnk[y].eb(x);
}

il void dfs(int x, int p) {
    siz[x] = 1; dfn[x] = ++stp; p && (lnk[x].erase(find(begin(lnk[x]), end(lnk[x]), p)), 0);
    for (auto v : lnk[x]) dfs(v, x), siz[x] += siz[v];
    sort(begin(lnk[x]), end(lnk[x]), [&](const int &x, const int &y) {return siz[x] > siz[y];});
}

int len, bcnt, idx[MAXN], val[MAXN], sum[500];

il void init() {
    len = sqrt(n); bcnt = (n - 1) / len + 1;
    rep1(i, 1, n) idx[i] = (i - 1) / len + 1;
}

il void add(int x) {
    int p = idx[x];
    rep1(i, 1, p - 1) ++sum[i];
    rep1(i, (p - 1) * len + 1, x) ++val[i];
}

il int query(int x) {
    return sum[idx[x]] + val[x];
}

int tot, b[MAXN], c[MAXN], cnt[MAXN];
il void init(int x, int rt) {
    ++tot; b[tot] = x; c[x] = rt;
    for (auto v : lnk[x]) init(v, rt);
}

struct Query {
    int l, r, x;

    il void input(int i) {
        read(l, r, x); qu1[l - 1].eb(-i); qu1[r].eb(i);
        lnk[x].size() > B && (qu2[x].eb(i), 0);
    }

    il bool operator < (const Query p) const {
        return idx[l] ^ idx[p.l] ? idx[l] < idx[p.l] : (idx[l] & 1 ? r < p.r : r > p.r);
    }
} a[MAXN];

int main() {
    read(n, m, rt);
    rep1(i, 2, n) add(read(), read());
    dfs(rt, 0); init();
    rep1(i, 1, m) a[i].input(i);
    auto calc = [&](int x) {
        return query(dfn[x]) - query(dfn[x] + siz[x]);
    };
    rep1(i, 1, n) {
        add(dfn[i]);
        for (auto id : qu1[i]) {
            int k = id < 0 ? -1 : 1; id = abs(id);
            int x = a[id].x; ans[id] += k * calc(x);
            rep1(j, 0, min(B, (int)lnk[x].size()) - 1) son[j][id] += k * calc(lnk[x][j]);
        }
    }
    rep1(i, 1, m) {
        ans[i] = ans[i] * (ans[i] - 1);
        rep1(j, 0, min(B, (int)lnk[a[i].x].size()) - 1) ans[i] -= son[j][i] * (son[j][i] - 1ll);
        ans[i] >>= 1;
    }
    rep1(x, 1, n) if (qu2[x].size()) {
        tot = 0; int m = qu2[x].size();
        rep1(i, B, (int)lnk[x].size() - 1) init(lnk[x][i], lnk[x][i]);
        sort(b + 1, b + 1 + tot); len = tot / sqrt(2. / 3 * m) + 1;
        rep1(i, 1, tot) idx[i] = (i - 1) / len + 1;
        for (auto i : qu2[x]) {
            auto &[ql, qr, _] = a[i];
            ql = lower_bound(b + 1, b + 1 + tot, ql) - b; qr = upper_bound(b + 1, b + 1 + tot, qr) - b - 1;
        } sort(begin(qu2[x]), end(qu2[x]), [&](const int &x, const int &y) {return a[x] < a[y];});
        int l = 1, r = 0; ll now = 0;
        auto add = [&](int c) {now += cnt[c]++; };
        auto delt = [&](int c) {now -= --cnt[c]; };
        for (auto i : qu2[x]) {
            auto [ql, qr, _] = a[i];
            while (l > ql) add(c[b[--l]]);
            while (r < qr) add(c[b[++r]]);
            while (l < ql) delt(c[b[l++]]);
            while (r > qr) delt(c[b[r--]]);
            ans[i] -= now;
        }
    }
    rep1(i, 1, m) printf("%lld\n", ans[i]);
    return 0;
}
```
