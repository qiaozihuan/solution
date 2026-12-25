# Description
给定长为 $n$ 的序列 $x_i,c_i$，长为 $m$ 的序列 $t_j$。选出若干位置 $1=p_1<p_2<\cdots<p_{k+1}=n$，每段收益 $ \sum |x_{p_{i+1}}-x_{p_i}-t_j|$，每个点代价 $c_{p_i}$，最大化总收益减代价。

$1\le n,m\le 3\times 10^5,0\le x_i\le 6\times 10^7,|t_j|\le 10^7,0\le c_i\le 10^9$

# Solution
设 $f_i$ 为考虑前 $i$ 个位置，且 $i$ 必选的 $\max$ 则：

$$f_i=\max_{j<i} \Big\{ f_j+F(x_i-x_j)\Big\}-c_i$$

其中 $F(x)=\sum |x-t_j|$。把每个 $j$ 看作折线 $G_j(x)=f_j+F(x-x_j)$ 那么需要查询 $x=x_i$ 处所有折线的上包络。

$F(x)$ 是好求的，显然 $t_j$ 可以排序，设 $p$ 为最大的 $t_p\le v$ 的位置，则

$$F(x)=px-\sum_{j\le p} t_j+\sum_{j>p} t_j-(m-p)v$$

可得 $F(x)$ 是凸函数，而且所有 $G_j$ 都是 $F$ 经过**平移**得来，天然满足李超树的函数间单交叉要求，因此直接上即可。离散化后复杂度 $O(n\log n\log m)$，空间 $O(n+m)$。

::::info[Code]
```cpp
#include <bits/stdc++.h>
using namespace std;

using i64 = long long;
using ui64 = unsigned long long;
using i128 = __int128;
using ui128 = unsigned __int128;
using f4 = float;
using f8 = double;
using f16 = long double;

template<class T>
bool chmax(T &a, const T &b) {
    if (a < b) { a = b; return true; }
    return false;
}

template<class T>
bool chmin(T &a, const T &b) {
    if (a > b) { a = b; return true; }
    return false;
}

constexpr i64 INF = 2e18;

signed main() {
    ios::sync_with_stdio(0);
    cin.tie(0), cout.tie(0);
    
    int n, m; cin >> n >> m;
    vector<int> X(n), C(n), T(m);
    for (int i = 0; i < n; i++) cin >> X[i];
    for (int i = 0; i < n; i++) cin >> C[i];
    for (int i = 0; i < m; i++) cin >> T[i];
    sort(T.begin(), T.end()); vector<i64> pre(m + 1);
    for (int i = 0; i < m; i++) pre[i + 1] = pre[i] + T[i];
    
    auto ind = X; sort(ind.begin(), ind.end());
    ind.erase(unique(ind.begin(), ind.end()), ind.end());
    int N = ind.size();
    for (int i = 0; i < n; i++)
        X[i] = lower_bound(ind.begin(), ind.end(), X[i]) - ind.begin();
    
    vector<i64> dp(n);
    auto func = [&](int id, int x) {
        int v = ind[x] - ind[X[id]];
        int p = upper_bound(T.begin(), T.end(), v) - T.begin();
        return dp[id] + (1ll * v * p - pre[p]) + ((pre[m] - pre[p]) - 1ll * v * (m - p));
    };
    
    vector<int> best(N << 2, -1);
    auto revise = [&](auto &&self, int u, int l, int r, int id) -> void {
        if (best[u] == -1) {
            best[u] = id;
            return;
        }
        int mid = (l + r) >> 1;
        if (func(id, mid) > func(best[u], mid)) swap(best[u], id);
        if (l == r) return;
        if (func(id, l) > func(best[u], l)) self(self, u << 1, l, mid, id);
        if (func(id, r) > func(best[u], r)) self(self, u << 1 | 1, mid + 1, r, id);
    };
    
    auto query = [&](auto &&self, int u, int l, int r, int p) -> i64 {
        i64 res = -INF;
        if (best[u] != -1) res = func(best[u], p);
        if (l == r) return res;
        int mid = (l + r) >> 1;
        if (p <= mid) chmax(res, self(self, u << 1, l, mid, p));
        else chmax(res, self(self, u << 1 | 1, mid + 1, r, p));
        return res;
    };
    
    for (int i = 0; i < n; i++) {
        i64 val = i == 0 ? 0 : query(query, 1, 0, N - 1, X[i]);
        dp[i] = val - C[i], revise(revise, 1, 0, N - 1, i);
    }
    cout << dp[n - 1];
    return 0;
}
```
::::
