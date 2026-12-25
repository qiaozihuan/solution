ez，IOI 23 的签到题。

首先不考虑备用车。那么显然直接写个 dp 就能求出 $f_{i, j}$ 表示第 $i$ 辆车走到第 $j$ 个超车站的时间。转移的时候相当于按照上一层的时间排序，并去一个前缀 $\max$。很容易做到 $\mathcal O(nm \log n)$。

现在加入备用车。有一个重要的性质就是，**我们不需要考虑备用车对普通车的速度影响**。证明可以考虑比如我们的备用车让某辆车变慢，那么下一层的时候，如果按照正常计算，瓶颈取到这辆被影响的车，那么我们可以直接把瓶颈当成备用车的时间计算，这是没有区别的。

于是容易 $\mathcal O(m \log n)$ 解决单组询问，每一层二分一下求前缀 $\max$ 就行了。

优化的方法也很简单。我们发现，每个超车站实际上等价于一个段数 $\le 2n$ 的分段一次函数：到达时间的 $n$ 段，每段里面关于 $Y$ 可能分成取 $Y+XL$ 和前缀 $\max$ 的两段。而 dp 的转移相当于函数复合。因此总共有 $\le 2nm$ 段。

如果我们能求出这个分段函数，每次查询就可以直接 $\mathcal O(\log n + \log m)$ 二分了。求出函数也是容易的：因为我们在有序的情况下容易 $\mathcal O(l_1 + l_2)$ 合并两个段数为 $l_1, l_2$ 的分段函数。因此可以做分治卷积优化合并，时间复杂度 $\mathcal O(nm\log n + q(\log n + \log m))$。

```cpp
#include <bits/stdc++.h>
#include "overtaking.h"
using ll = long long;
using ld = long double;
using ull = unsigned long long;
using namespace std;
template <class T>
using Ve = vector<T>;
#define pii pair<ll, ll>
#define rep(i, a, b) for(ll i = (a); i <= (b); ++i)
#define per(i, a, b) for(ll i = (a); i >= (b); --i)
#define pb push_back 
const ll INF = 2e18;
Ve<Ve<ll> > dp, pre, st;
Ve<int> S;
int X, N, M;
struct Data {
    ll l, r, k, b;
};
Ve<Data> F;
Ve<Data> Convolution(int l, int r) {
    Ve<Data> res;
    if(l == r) {
        int len = S[l] - S[l - 1];
        ll lst = 0;
        rep(j, -1, N - 1) {
            ll pl = lst;
            ll pr = ((j < N - 1) ? st[l][j + 1] : INF);
            if(pl > pr) continue;
            ll mx = 0;
            if(~j) {
                ll k = j;
                while(k < N - 1 && st[l][k + 1] == st[l][j]) ++k;
                mx = pre[l][k];
            }
            // x + X * len >= mx
            ll pos = mx - 1ll * X * len;
            if(pos <= pl) res.pb({pl, pr, 1, 1ll * X * len});
            else if(pos > pr) res.pb({pl, pr, 0, mx});
            else {
                res.pb({pl, pos - 1, 0, mx});
                res.pb({pos, pr, 1, 1ll * X * len});
            }
            lst = pr + 1;
        }
        return res;
    }
    int mid = (l + r) >> 1;
    Ve<Data> L = Convolution(l, mid), R = Convolution(mid + 1, r);
    for(auto [l, r, k, b] : L) {
        if(!k) {
            int ql = 0, qr = R.size() - 1, pos = 0;
            while(ql <= qr) {
                int mid = (ql + qr) >> 1;
                if(R[mid].r >= b) pos = mid, qr = mid - 1;
                else ql = mid + 1;
            }
            res.pb({l, r, 0ll, 1ll * R[pos].k * b + R[pos].b});
            continue;
        }
        ll lf = l + b, rg = r + b;
        int ql = 0, qr = R.size() - 1, pos = 0;
        while(ql <= qr) {
            int mid = (ql + qr) >> 1;
            if(R[mid].r >= lf) pos = mid, qr = mid - 1;
            else ql = mid + 1;
        }
        while(pos < R.size() && R[pos].l <= rg) {
            ll pl = R[pos].l - b, pr = R[pos].r - b;
            pl = max(pl, l), pr = min(pr, r);
            res.pb({pl, pr, R[pos].k, R[pos].b + 1ll * R[pos].k * b});
            ++pos;
        }
    }
    return res;
} 
void init(int L, int _N, Ve<ll> T, Ve<int> W, int _X, int _M, Ve<int> _S) {
    N = _N, M = _M, X = _X, S = _S;
    dp.resize(M), pre.resize(M), st.resize(M);
    for(auto &v : dp) v.resize(N);
    for(auto &v : pre) v.resize(N);
    for(auto &v : st) v.resize(N);
    rep(i, 0, N - 1) dp[0][i] = T[i];
    rep(i, 1, M - 1) {
        int len = S[i] - S[i - 1];
        Ve<int> id(N); iota(id.begin(), id.end(), 0);
        sort(id.begin(), id.end(), [&](int x, int y) {
            return dp[i - 1][x] < dp[i - 1][y];
        });
        rep(j, 0, N - 1) st[i][j] = dp[i - 1][id[j]], pre[i][j] = dp[i - 1][id[j]] + 1ll * len * W[id[j]];
        rep(j, 1, N - 1) pre[i][j] = max(pre[i][j], pre[i][j - 1]);
        int ptr = -1;
        rep(j, 0, N - 1) {
            int u = id[j];
            while(ptr < N - 1 && st[i][ptr + 1] < dp[i - 1][u]) ++ptr;
            if(~ptr) dp[i][u] = pre[i][ptr];
            dp[i][u] = max(dp[i][u], dp[i - 1][u] + 1ll * len * W[u]);
        }
    }
    F = Convolution(1, M - 1);
}
ll arrival_time(ll Y) {
    int ql = 0, qr = F.size() - 1, pos = 0;
    while(ql <= qr) {
        int mid = (ql + qr) >> 1;
        if(F[mid].r >= Y) pos = mid, qr = mid - 1;
        else ql = mid + 1;
    }
    return 1ll * F[pos].k * Y + F[pos].b;
}
```
