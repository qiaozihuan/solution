考虑求出原图最短路 $D$，寻求一条边 $(u, v)$ 合法的充要条件。

- 新图的最短路要改变，因此要求所有最短路均经过边 $(u, v)$。

- 新图的最短路为 $D+1$，而边 $(u, v)$ 的长度增加了 $2$，因此新图最短路就是原图严格次短路。显然，新图的最短路一定不经过边 $(u, v)$，因为经过边 $(u, v)$ 的最短路显然是 $D+2$。

因此，只需在原图上跑一遍最短路和严格次短路，同时计数。若严格次短路不是 $D+1$，一定无解。否则，若原图的所有最短路均经过边 $(u, v)$，且原图中存在某条次短路不经过边 $(u, v)$，则该边合法。计数可能很庞大，使用哈希的思想。实现上使用了自然溢出，数据没卡。

时间复杂度 $\mathcal O(m\log m)$。出错大概率都是次短路计数出了问题。

[AC record](https://www.luogu.com.cn/record/213768900)

```cpp
int n, m, U[MAXN], V[MAXN], W[MAXN], vis[2][MAXN];
ll dis1[2][MAXN], disn[2][MAXN];
ull cnt1[2][MAXN], cntn[2][MAXN];
vector <pii> lnk[MAXN]; const ll inf = ~0Ull >> 2;

struct node {
    ll d; int x, t;

    il bool operator < (const node &p) const {
        return d > p.d;
    }
}; priority_queue <node> q;

il void dij(int s, ll dis[2][MAXN], ull cnt[2][MAXN]) {
    rep1(i, 1, n) dis[0][i] = dis[1][i] = inf, cnt[0][i] = cnt[1][i] = vis[0][i] = vis[1][i] = 0;
    dis[0][s] = 0; cnt[0][s] = 1; q.emplace(node{0, s, 0});
    while (q.size()) {
        auto [d, x, t] = q.top(); q.pop();
        if (vis[t][x]) continue;
        vis[t][x] = 1; ull c = cnt[t][x];
        for (auto [v, w] : lnk[x]) {
            ll k = d + w;
            if (k < dis[0][v]) dis[1][v] = dis[0][v], cnt[1][v] = cnt[0][v], cnt[0][v] = c, q.emplace(node{dis[0][v] = k, v, 0}), q.emplace(node{dis[1][v], v, 1});
            else if (k == dis[0][v]) cnt[0][v] += c;
            else if (k < dis[1][v]) cnt[1][v] = c, q.emplace(node{dis[1][v] = k, v, 1});
            else if (k == dis[1][v]) cnt[1][v] += c;
        }
    }
}

il void solve() {
    read(n, m);
    rep1(i, 1, n) lnk[i].clear();
    rep1(i, 1, m) {
        int &u = U[i], &v = V[i], &w = W[i]; read(u, v, w);
        lnk[u].eb(v, w); lnk[v].eb(u, w);
    } dij(1, dis1, cnt1); dij(n, disn, cntn);
    auto D = dis1[0][n]; ull sum0 = cnt1[0][n], sum1 = cnt1[1][n];
    if (dis1[1][n] != D + 1) return puts("0\n"), void();
    vector <int> opt;
    auto calc1 = [&](int u, int v, int w) {
        return (dis1[0][u] + w + disn[0][v] == D) * cnt1[0][u] * cntn[0][v];
    };
    auto calc2 = [&](int u, int v, int w) {
        ull cc = 0;
        if (dis1[0][u] + w + disn[1][v] == D + 1) cc += cnt1[0][u] * cntn[1][v];
        if (dis1[1][u] + w + disn[0][v] == D + 1) cc += cnt1[1][u] * cntn[0][v];
        return cc;
    };
    auto check = [&](int u, int v, int w) {
        return calc1(u, v, w) + calc1(v, u, w) == sum0 && calc2(u, v, w) + calc2(v, u, w) != sum1;
    };
    rep1(i, 1, m) if (check(U[i], V[i], W[i])) opt.eb(i);
    cout << opt.size() << '\n';
    for (auto v : opt) printf("%d ", v); puts("");
}

int main() {
    for (int T = read(); T--; ) solve();
    return 0;
}
```
