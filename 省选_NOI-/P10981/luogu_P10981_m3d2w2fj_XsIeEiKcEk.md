模拟赛赛时做法。

设 $dp_i$ 为仅在前 $i$ 个任务中分开了任务，且分开了第 $i$ 个任务和后面的任务的答案，$pret_i = \sum_{j = 1} ^ i t_i$，$prec_i = \sum_{j = 1} ^ i c_i$。\
首先，初始化 $dp_0 = (s + pret_n) prec_n$。\
若 $dp_i$ 由 $dp_j$ 转移过来，计算时可以先减去第 $j$ 个任务后面所有任务带来的费用，再重新计算。\
但是我们又发现，转移时增减答案需要依赖之前分开过的次数，因为我们需要计算时间，于是考虑再设 $k_i$ 为得到 $dp_i$ 后分开的次数乘上 $s$，即多出的时间，于是可以得到转移方程：
$$\begin{aligned} dp_i & = \min_{j \lt i} \{dp_j - (pret_n + k_j) (prec_n - prec_j) + (pret_i + k_j) (prec_i - prec_j) + (pret_n + k_j + s) (prec_n - prec_i)\} \\ & = \min_{j \lt i} \{dp_j - pret_n prec_n - k_j prec_n + pret_n prec_j + k_j prec_j + pret_i prec_i + k_j prec_i - pret_i prec_j - k_j prec_j + pret_n prec_n + k_j prec_n + s \times prec_n - pret_n prec_i - k_j prec_i - s \times prec_i\} \\ & = \min_{j \lt i} \{dp_j + pret_n prec_j + pret_i prec_i - pret_i prec_j + s \times prec_n - pret_n prec_i - s \times prec_i\} \end{aligned}$$
我们惊讶地发现，$k_j$ 被消掉了！于是就可以愉快地斜率优化了。

:::success[赛时代码]{open}
由于我喜欢带 $\log$ 的数据结构，又之前写动态开点调怕了，于是我写的是离散化 + 李超线段树。
```cpp
#include <iostream>
#include <vector>
#include <algorithm>
using namespace std;
using ll = long long;

constexpr int MAXN = 3e5 + 10;

int n, S, t[MAXN], c[MAXN], s[MAXN << 2], cnt = 0;
ll pret[MAXN], prec[MAXN], dp[MAXN];
struct node {
    ll k, b;
    node(ll kk = 0, ll bb = 1e18) {k = kk, b = bb;}
    inline ll calc(int x) {return k * x + b;}
} a[MAXN];
vector<int> xs;

inline int newnode(ll k, ll b) {a[++cnt] = node(k, b); return cnt;}

#define ls u << 1
#define rs u << 1 | 1
#define mid (l + r >> 1)

inline void update(int u, int l, int r, int f) {
    if (!s[u]) return s[u] = f, void();
    ll s1 = a[f].calc(xs[mid]), s2 = a[s[u]].calc(xs[mid]);
    if (s1 < s2) swap(f, s[u]);
    if (l == r) return ;
    ll sl1 = a[f].calc(xs[l]), sl2 = a[s[u]].calc(xs[l]), sr1 = a[f].calc(xs[r]), sr2 = a[s[u]].calc(xs[r]);
    if (sl1 < sl2) update(ls, l, mid, f); 
    if (sr1 < sr2) update(rs, mid + 1, r, f);
}

inline ll query(int u, int l, int r, int x) {
    if (!s[u]) return 1e18;
    ll res = a[s[u]].calc(xs[x]);
    if (l == r) return res;
    if (x <= mid) res = min(res, query(ls, l, mid, x));
    else res = min(res, query(rs, mid + 1, r, x));
    return res;
}

int main() {
    freopen("plan.in", "r", stdin);
    freopen("plan.out", "w", stdout);
    ios :: sync_with_stdio(0);
    cin.tie(0), cout.tie(0);
    cin >> n >> S, xs.push_back(0);
    for (register int i = 1; i <= n; ++i) cin >> t[i] >> c[i], pret[i] = pret[i - 1] + t[i], prec[i] = prec[i - 1] + c[i], dp[i] = 1e18, xs.push_back(pret[i]);
    dp[0] = S * prec[n] + pret[n] * prec[n], sort(xs.begin(), xs.end()), xs.erase(unique(xs.begin(), xs.end()), xs.end());
    int m = xs.size();
    update(1, 0, m - 1, newnode(0, dp[0]));
    for (register int i = 1; i <= n; ++i) {
        dp[i] = query(1, 0, m - 1, lower_bound(xs.begin(), xs.end(), pret[i]) - xs.begin()) + pret[i] * prec[i] + S * prec[n] - pret[n] * prec[i] - S * prec[i], 
        update(1, 0, m - 1, newnode(-prec[i], dp[i] + pret[n] * prec[i]));
    }
    ll res = 1e18;
    for (register int i = 0; i <= n; ++i) res = min(res, dp[i]);
    cout << res;
    return 0;
}
```
:::
