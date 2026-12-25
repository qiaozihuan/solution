[Link](https://www.luogu.com.cn/problem/P14090).

选自 [DP 合集 T7]().

题目对 $nK$ 有限制，先离散化将值域变成 $\mathcal O(n)$，考虑基于值域设计状态：设 $f(i, j)$ 为考虑到数 $i$，选择了 $i$ 后共选了 $j$ 个数时，获奖的最大队伍数。转移：

$$f(i, j) = \max_{i' \lt i} f(i', j - 1) + h(i', i)$$

，其中，$h(i', i)$ 为包含 $i$ 且不包含 $i'$ 的整数对的数量，这样就有了 $\mathcal O(n ^ 3K)$ 的做法。

考虑转换：对于同时包含 $i$ 和 $i'$ 的整数对，将其贡献算到 $i$ 中。

记 $S_i$ 为包含 $i$ 的整数对组成的集合，设 $g_i(i', j)$ 为在不考虑 $S_i$ 的情况下，考虑到数 $i'$，选择了 $i'$ 后共选了 $j$ 个数时，获奖的最大队伍数。重写转移：

$$f(i, j) = \lvert S_i\rvert + \max_{i'\lt i} g_i(i', j - 1)$$

，$\lvert S_i\rvert$ 是容易维护的，考虑怎么动态维护 $g$，无非是考虑其比对应的 $f$ 少了什么东西。考虑转移时枚举 $i$ 的过程，单独考察一个整数对 $(l, r)$，在枚举到 $l$ 时 $(l, r)$ 第一次被算到了 $S_i$ 中，随着 $i$ 的枚举，其贡献逐步往后挂，直到枚举到 $r + 1$ 处时，$S_i$ 不再包含 $(l, r)$，其贡献于是被放回 $g_i$ 中。

整体思路已经很清楚了。放回 $g_i$ 中实质是对所有满足 $i' \in [l, r]$ 的 $g_i(i', j)$ 的整体加 $1$。考虑建 $k + 1$ 棵线段树 $\{T_0, T_1, \dots, T_k\}$，$T_x$ 的下标 $y$ 中维护当前的 $g_i(y, x)$，需要的操作有：

- 单点赋值，$g$ 有初始项 $g_i(i, j) = f(i, j) - \lvert S_i\rvert$；
- 区间加；
- 区间询问 $\max$。

随便维护，答案即为 $\max\limits_i f(i, k)$，复杂度 $\mathcal O(nK\log n)$。

::::success[Code]
```cpp
// godmoo's code
#include <bits/stdc++.h>
using namespace std;
#define eb emplace_back
#define ep emplace
#define fi first
#define se second
#define lbd lower_bound
#define ubd upper_bound
#define mathmod(a) (((a) % MOD + MOD) % MOD)
#define mem(a, b, c) memset(a, b, (c) * sizeof((a)[0]))
#define cpy(a, b, c) memcpy(a, b, (c) * sizeof((b)[0]))
#define all(a) a.begin(), a.end()
template<typename T, typename U> T ckmx(T &a, const U &b){ return a = max(a, (T)b); }
template<typename T, typename U> T ckmn(T &a, const U &b){ return a = min(a, (T)b); }
typedef long long ll; typedef long double ld; typedef pair<int, int> pii;

const int N = 1e4 + 5, V = N << 1;
int n, k, cnt[V]; pii a[N];
vector<int> dat, Del[V];

struct SegTree {
    vector<int> mx, lzy;
    void init(int n){ mx.resize(n << 2), lzy.resize(n << 2); }
    void up(int u){ mx[u] = max(mx[u << 1], mx[u << 1 | 1]); }
    void ptg(int u, int x){ mx[u] += x, lzy[u] += x; }
    void down(int u){ if(lzy[u]) ptg(u << 1, lzy[u]), ptg(u << 1 | 1, lzy[u]), lzy[u] = 0; }
    void change(int u, int l, int r, int p, int x) {
        if(l == r) return mx[u] = x, void();
        down(u); int m = l + r >> 1;
        p <= m ? change(u << 1, l, m, p, x) : change(u << 1 | 1, m + 1, r, p, x);
        up(u);
    }
    void modify(int u, int l, int r, int ql, int qr, int x) {
        if(ql <= l && r <= qr) return ptg(u, x);
        down(u); int m = l + r >> 1;
        if(ql <= m) modify(u << 1, l, m, ql, qr, x);
        if(qr > m) modify(u << 1 | 1, m + 1, r, ql, qr, x);
        up(u);
    }
    int query(int u, int l, int r, int ql, int qr) {
        if(ql <= l && r <= qr) return mx[u];
        down(u); int m = l + r >> 1, res = 0;
        if(ql <= m) ckmx(res, query(u << 1, l, m, ql, qr));
        if(qr > m) ckmx(res, query(u << 1 | 1, m + 1, r, ql, qr));
        return res;
    }
} T[N];

int main() {
    ios::sync_with_stdio(false), cin.tie(0), cout.tie(0);
    cin >> n >> k;
    for(int i = 1; i <= n; i++)
        cin >> a[i].fi >> a[i].se, dat.eb(a[i].fi), dat.eb(a[i].se);
    sort(all(dat)), dat.erase(unique(all(dat)), dat.end());
    auto lsh = [](int x){ return lbd(all(dat), x) - dat.begin() + 1; };
    for(int i = 1; i <= n; i++){
        a[i].fi = lsh(a[i].fi), a[i].se = lsh(a[i].se);
        cnt[a[i].fi]++, Del[a[i].se].eb(a[i].fi);
    }
    for(int i = 0; i <= k; i++) T[i].init(dat.size());
    vector<vector<int>> f((int)dat.size() + 1, vector<int>(k + 1, 0));
    for(int i = 1, S = 0; i <= (int)dat.size(); i++){
        S += cnt[i];
        for(int j = k; j; j--){
            f[i][j] = S + T[j - 1].query(1, 1, (int)dat.size(), 1, i);
            T[j].change(1, 1, (int)dat.size(), i, f[i][j] - S);
        }
        S -= (int)Del[i].size();
        for(int l : Del[i]) for(int j = 1; j <= k; j++) T[j].modify(1, 1, (int)dat.size(), l, i, 1);
    }
    int ans = 0;
    for(int i = 1; i <= (int)dat.size(); i++) ckmx(ans, f[i][k]);
    cout << ans << endl;
    return 0;
}
```
::::
