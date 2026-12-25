其实是简单题（

显然对于任意一个根，将 $k$ 个守卫放到叶子肯定是最优的，那么考虑对这棵树长剖。取长链中长度前 $k$ 大作为路线。但是直接做的时间复杂度是 $\mathcal{O}(n^2\log n)$，无法通过。

考虑直接套路换根，讨论从 $u = f_v$ 换到 $v$ 的情况：

- $v$ 是 $u$ 的长儿子：断开 $u \to v$ 的长儿子边，然后从 $u$ 的其他儿子**与父亲**中选择一个次大的长链连接，不过有可能 $v$ 到 $u$ 的长链更长，考虑断开 $v \to ls_v$ 的长儿子边，连接 $u$ 的长链。
- $v$ 不是 $u$ 的长儿子：直接断开 $v \to ls_v$ 的长儿子边，然后连接 $v \to u$ 的长儿子边。

我们进一步讨论长链更换的方式，容易发现可以直接拿两个 set（注意元素可重）$S, T$，其中 $|S| = k$ 用于记录前 $k$ 大，$T$ 用于存储剩余的。显然一次长链更改只会造成常数次 $S, T$ 的改变，所以时间复杂度 $\mathcal{O}(n \log n)$。

:::info[code & tips]

- 一眼了，然后怒调 $2$ 小时😡，调过了，但是因为 `std::set` 拷贝时间复杂度为 $\mathcal{O}(n)$ 导致 T 飞，豪取 $56/100$pts。

```cpp
#include <bits/stdc++.h>
#define int long long
#define pii std::pair< int, int >
const int N = 1e5 + 5;
int n, k, T, B[N], L[N], A[N], c = 0;
std::vector< pii > G[N]; bool I[N]; std::set< pii > P, Q;
signed main() {
    // freopen("build.in", "r", stdin); freopen("build.out", "w", stdout);
    std::ios::sync_with_stdio(0), std::cin.tie(0), std::cout.tie(0);
    std::cin >> n >> k;
    for (int i = 1; i < n; ++i) { int U, V, W; std::cin >> U >> V >> W; G[U].push_back({V, W}); G[V].push_back({U, W}); }
    auto d1 = [&](auto&& f, int x, int p) -> void {
        int mx = 0;
        for (auto [v, w] : G[x]) if (v != p) { f(f, v, x); L[B[v]] += w; if (!mx || L[B[v]] > L[mx]) mx = B[v]; }
        if (mx) B[x] = mx; else B[x] = ++T;
    };
    d1(d1, 1, 0);
    auto a = []() -> void {
        while (P.size() < k && Q.size() > 0) { auto it = Q.begin(); c += -it->first; I[it->second] = 1; P.insert(*it); Q.erase(it); }
        while (P.size() > k) { auto it = std::prev(P.end()); c -= -it->first; I[it->second] = 0; Q.insert(*it); P.erase(it); }
        while (P.size() > 0 && Q.size() > 0 && P.rbegin()->first > Q.begin()->first) {
            auto it1 = std::prev(P.end()), it2 = Q.begin();
            c -= -it1->first; c += -it2->first; I[it1->second] = 0; I[it2->second] = 1;
            pii p1 = *it1, p2 = *it2;
            P.erase(it1); Q.erase(it2); P.insert(p2); Q.insert(p1);
        }
    }; auto u = [&](int id, int ov, int nv) -> void {
        if (ov == nv) return;
        if (I[id]) { P.erase({-ov, id}); c -= ov; P.insert({-nv, id}); c += nv; }
        else { auto it = Q.find({-ov, id}); if (it != Q.end()) Q.erase(it); Q.insert({-nv, id}); }
        a();
    }; for (int i = 1; i <= T; ++i) Q.insert({-L[i], i});
    a();
    auto d2 = [&](auto&& f, int x, int p) -> void {
        int mx = 0, eq = B[x];
        for (auto [v, w] : G[x]) if (v != p) if (B[v] != B[x] && (!mx || L[B[v]] > L[mx])) mx = B[v];
        if (p && (!mx || L[B[p]] > L[mx])) mx = B[p];
        for (auto [v, w] : G[x]) if (v != p) {
            if (B[v] == B[x]) {
                int tmp = B[x], t2 = B[v], olm = L[mx], olt = L[tmp];
                B[x] = mx; L[mx] += w; L[B[v]] -= w;
                if (L[mx] > L[B[v]]) B[v] = mx;
                u(mx, olm, L[mx]), u(tmp, olt, L[tmp]);
                A[v] = c, f(f, v, x);
                u(tmp, L[tmp], olt), u(mx, L[mx], olm);
                B[x] = tmp; L[mx] = olm; L[tmp] = olt; B[v] = t2;
            } else {
                int tmp = B[v];
                int ole = L[eq], olt = L[tmp];
                L[eq] += w; L[tmp] -= w;
                if (L[eq] > L[B[v]]) B[v] = eq;
                u(eq, ole, L[eq]), u(tmp, olt, L[tmp]);
                A[v] = c, f(f, v, x);
                u(tmp, L[tmp], olt), u(eq, L[eq], ole);
                L[eq] = ole; L[tmp] = olt; B[v] = tmp;
            }
        }
    }; A[1] = c, d2(d2, 1, 0);
    for (int i = 1; i <= n; ++i) std::cout << A[i] << "\n";
    return 0;
}
```

:::
