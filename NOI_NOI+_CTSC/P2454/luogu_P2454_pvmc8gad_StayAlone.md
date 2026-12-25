好难写，肝了好久……

相比另一篇题解，侧重于环上的处理，并给出一些更细节的阐述和证明。

先二分答案 $T$，基环树的问题考虑环上和树上分开做，树上直接沿用 [P3523](https://www.luogu.com.cn/article/fhrkkd6l) 的贪心，唯一的区别是本题边权不全为 $1$，因而边权的变化不连续，贪心时若某子树 $x$ 内未被覆盖的最远点到 $x$ 的父亲的距离超过 $T$，则强制选择 $x$，累加计数器。另外题意中本身强制要求选的点当然也要选上。贪心结束后，只有环上的点未确定是否选择。

接下来考虑环。贪心时我们记录了 $f_i, g_i$ 分别表示 $i$ 子树内最远的未覆盖点，$i$ 子树内选择的最浅点。对于环上的点 $i, j$，若存在 $f_i+g_j+dis_{i, j}\le T$，意味着 $i$ 这个点可以被 $j$ 子树内某点覆盖。

排除上述情况后，只需考虑在环上选点。对于环上某点 $i$，限制形如需要在环上一段区间内至少选择一个点，该区间可以二分求出。容易证明最优的覆盖方案中，一定存在环上某条**边**未被覆盖，因此可以破环成链。这里有一些细节。

为了方便，叙述时将环上的点按 $1\sim n$ 编号。则现在是一条长度 $2n$ 的链。

- 若一个点的区间能覆盖整个环，特判。除此之外的区间长度不可能超过 $n$。
- 若可以 $i\to\cdots\to 1\to n$，将这个区间放置在跨过 $[n, n + 1]$ 的位置即可。
- 否则，找到的区间 $[l, r]$ 满足 $[l, r]\subseteq [1, n]$。则插入区间 $[l, r]$ 和 $[l+n,r+n]$。

接下来，枚举 $i\in[1, n]$，钦定 $i$ 点必选，求最小选择点数。这样处理后，可以宣称我们只在意右端点落在 $[i, i+n)$ 的区间：

- 若某区间的右端点 $p$ 小于 $i$，则区间 $[q, p]\subseteq [1, n]$，一定插入了区间 $[q + n, p+n]$，同时显然有 $p+n\in[i, i+n)$。
- 否则，该区间右端点 $p\geq i+n$。若左端点也满足 $q\geq i+n$，则区间 $[q-n,p-n]$ 一定被考虑；否则，$i+n\in[q, p]$，同时注意到 $i$ 点必选，即 $i+n$ 必选，故该区间一定被满足。

当 $i$ 点必选，选择的下一个点就是左端点大于 $i$ 的区间中，右端点最小的点。这个策略是固定的，可以倍增优化。

总时间复杂度 $\mathcal O(n\log n\log V)$。随便写了一发就最优解了，不过代码还有很大优化空间。

[AC record](https://www.luogu.com.cn/record/217919046)

```cpp
int n, m, k, cnt, vis0[MAXN], vis[MAXN], fx0[MAXN], fx[MAXN], r0[MAXN], w0[MAXN], deg[MAXN]; ll t, f[MAXN], g[MAXN];
int tot, pnt[MAXN], mii[MAXN], st[20][MAXN]; const ll inf = 1e15;

struct edge {
    int nxt, to, w;
} E[MAXN];

il void add(const int &x, const int &y, const int &w) {
    E[++tot].nxt = pnt[x]; E[tot].to = y; E[tot].w = w; pnt[x] = tot;
    E[++tot].nxt = pnt[y]; E[tot].to = x; E[tot].w = w; pnt[y] = tot;
    ++deg[x]; ++deg[y];
}

il void dfs(int x, int p, int pw = 1) {
    f[x] = -inf, g[x] = inf;
    for (int i = pnt[x]; i; i = E[i].nxt) {
        int v = E[i].to, w = E[i].w;
        if (v == p || vis[v]) continue;
        dfs(v, x, w), gmax(f[x], f[v] + w), gmin(g[x], g[v] + w);
    }
    if (fx[x]) f[x] = -inf, g[x] = 0;
    if (f[x] + g[x] <= t) f[x] = -inf;
    if (g[x] > t) gmax(f[x], 0ll);
    if (f[x] + pw > t) f[x] = -inf, g[x] = 0, ++cnt, !p && (fx0[x] = 1);
}

struct cycle {
    int crt; vector <int> rt, cvd, sfx;
    vector <pii> seg; vector <ll> sum;

    il void init(int p) {
        int g = p; rt.eb(0); rt.eb(g); g = r0[g];
        while (g != p) rt.eb(g), g = r0[g];
        crt = rt.size() - 1; cvd.resize(rt.size());
        rep1(i, 1, crt) rt.eb(rt[i]), vis0[rt[i]] = 0;
        sum.resize(rt.size()); sfx.resize(rt.size());
        rep1(i, 2, crt << 1) sum[i] = sum[i - 1] + w0[rt[i - 1]], sfx[i] = sfx[i - 1] + fx[rt[i]];
    }

    il int calc() {
        cnt = 0;
        rep1(i, 1, crt << 1) fx0[rt[i]] = fx[rt[i]];
        rep1(i, 1, crt) dfs(rt[i], cvd[i] = 0);
        rep1(i, 2, crt << 1) sfx[i] = sfx[i - 1] + fx0[rt[i]];
        ll pre = inf;
        rep1(i, 1, crt << 1) {
            gmin(pre, g[rt[i]] - sum[i]);
            if (pre <= t - f[rt[i]] - sum[i]) i > crt ? (cvd[i - crt] = 1) : (cvd[i] = 1);
        } pre = -inf;
        rep2(i, crt << 1, 1) {
            gmax(pre, t - g[rt[i]] - sum[i]);
            if (pre >= f[rt[i]] - sum[i]) i > crt ? (cvd[i - crt] = 1) : (cvd[i] = 1);
        }
        auto findl = [&](int p, int k) {
            int l = 1, r = p;
            while (l ^ r) {
                int mid = l + r >> 1;
                if (sum[p] - sum[mid] <= k) r = mid;
                else l = mid + 1;
            } return l;
        };
        auto findr = [&](int p, int k) {
            int l = p, r = crt << 1;
            while (l ^ r) {
                int mid = l + r + 1 >> 1;
                if (sum[mid] - sum[p] <= k) l = mid;
                else r = mid - 1;
            } return l;
        };
        rep1(i, 1, crt) if (!cvd[i]) {
            ll mored = t - f[rt[i]];
            if (mored * 2 >= sum[crt + 1]) seg.eb(1, crt), seg.eb(crt + 1, crt << 1);
            else if (sum[i] + w0[rt[crt]] > mored) {
                auto it = mp(findl(i, mored), findr(i, mored)); seg.eb(it);
                if (it.snd > crt) continue;
                seg.eb(it.fst + crt, it.snd + crt);
            } else seg.eb(findl(i + crt, mored), findr(i + crt, mored));
        } bool flg = 1;
        rep1(i, 1, crt << 1 | 1) mii[i] = n << 1 | 1;
        for (auto [l, r] : seg) {
            if (sfx[r] - sfx[l - 1]);
            else gmin(mii[l], r), flg = 0;
        }
        if (flg) return cnt;
        rep2(i, crt << 1, 1) gmin(mii[i], mii[i + 1]);
        int kt = __lg(crt);
        rep1(i, 1, crt << 1) st[0][i] = mii[i + 1];
        rep1(i, 1, kt) rep1(j, 1, (crt << 1) - (1 << i) + 1) st[i][j] = st[i - 1][st[i - 1][j]];
        int res = 1e9;
        rep1(i, 1, crt) if (!cvd[i]) {
            int now = 0, pos = i;
            rep2(j, kt, 0) if (st[j][pos] < i + crt) now |= 1 << j, pos = st[j][pos];
            gmin(res, now + 1);
        } seg.clear();
        rep1(i, 1, kt) rep1(j, 1, (crt << 1) - (1 << i) + 1) st[i][j] = st[i - 1][st[i - 1][j]];
        return res + cnt;
    }
}; vector <cycle> cys;

il bool check(ll x) {
    t = x; int now = 0;
    for (auto v : cys) if ((now += v.calc()) > k) return false;
    return true;
}

int main() {
    read(n, m, k); rer(i, 1, n, r0);
    rep1(i, 1, n) add(i, ++r0[i], w0[i] = read()), vis[i] = 1;
    rep1(i, 1, m) fx[read() + 1] = 1;
    queue <int> q;
    rep1(i, 1, n) if (deg[i] == 1) q.emplace(i);
    while (q.size()) {
        int x = q.front(); q.pop();
        vis[x] = 0;
        for (int i = pnt[x]; i; i = E[i].nxt) {
            int v = E[i].to, w = E[i].w;
            if (--deg[v] == 1) q.emplace(v); 
        }
    }
    rep1(i, 0, 19) rep1(j, 1, n << 1 | 1) st[i][j] = n << 1 | 1;
    rep1(i, 1, n) vis0[i] = vis[i];
    rep1(i, 1, n) if (vis0[i]) {
        cycle now; now.init(i); cys.eb(now);
    } ll l = 0, r = 1e10;
    while (l ^ r) {
        ll mid = l + r >> 1;
        if (check(mid)) r = mid;
        else l = mid + 1;
    } printf("%lld", l);
    return 0;
}
```
