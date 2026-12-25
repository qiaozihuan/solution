不是很 ez，但是肯定不算难，IOI 23 D1 签到题。

$83$ 分只要交换一下维度，写个树形 dp，$f_{u,i}$ 表示 $u$ 子树获得 $i$ 个点的最小代价，可能要加点 $\mathcal O(1)$ 的状态，$X\to Y$ 的链处理一下，应该能做到 $\mathcal O(n^2)$。然而这对于正解毫无帮助，这就是这题的幽默之处了。

想做到 $100$ 分 dp 显然是不太可行了，得往贪心的方面想。我们思考 Sub 1，显然可以直接每次选代价最小的加入。为什么这是正确的？因为两个连通块不相交，而对于树形依赖的部分，**越深的节点代价越贵，因此不会出现“先苦后甜”，即先拿个亏的节点，为了拿一个便宜的儿子节点的情况。**

能不能拓展到有相交的情况？考虑 $X\to Y$ 的链，如果相交意味着这条链上每个点都被取到了至少一次。我们可以先计算掉这一次的贡献，那么剩下的部分就是以 $\max (d_1,d_2) - \min(d_1, d_2)$ 的代价获得 $1$ 的贡献。我们发现去除这条链之后，挂出来的子树用不相交的做法就可以如法炮制了。

因此容易编出完整做法了：处理完链上的情况后，相当于每个物品是一个二元组 $(a_i, b_i)$：可以跳过，或者花 $a_i$ 代价获得 $1$ 的贡献，或者花 $b_i$ 代价获得 $2$ 贡献。（如果是链上的点，$b_i = +\infty$）

按照 $b$ 排序。那么显然不会出现 $b_i<b_j$，给 $i$ 选了跳过，但是给 $j$ 选了 $2$ 贡献。

因此最后答案的结构一定是一段前缀 $\ge 1$，一段后缀 $\le 1$。枚举前缀之后容易用数据结构维护，复杂度 $\mathcal O(n\log n)$。我偷懒写了 $\mathcal O(n\log ^2 n)$ 的二分。

```cpp
#include "closing.h"
#include <bits/stdc++.h>
using ll = long long;
using ld = long double;
using ull = unsigned long long;
using namespace std;
template <class T>
using Ve = vector<T>;
#define pii pair<ll, ll>
#define rep(i, a, b) for(int i = (a); i <= (b); ++i)
#define per(i, a, b) for(int i = (a); i >= (b); --i)
#define pb push_back
const int maxN = 2e5 + 9;
const ll INF = 2e18;
Ve<pii> to[maxN];
Ve<int> path;
bool flag;
ll dis[2][maxN], dep[maxN], c1[maxN], c2[maxN];
void dfs(int x, int fa, int id) {
    dis[id][x] = dep[x];
    for(auto [y, w] : to[x]) {
        if (y != fa) dep[y] = dep[x] + w, dfs(y, x, id);
    }
}
void dfs2(int x, int fa, int tar){
    if(flag) return ;
    path.pb(x);
    if(x == tar) {
        flag = 1;
        return ;
    }
    for(auto [y, w] : to[x]) {
        if(y == fa) continue;
        if(flag) return ;
        dfs2(y, x, tar);
    }
    if(flag) return ;
    path.pop_back();
}
ll tmp[maxN << 1];
int len;
struct BIT {
    ll bit[maxN << 1], len;
    void Init(int _len) {
        len = _len;
        rep(i, 0, len + 1) bit[i] = 0;
    }
    void Upd(int x, ll k) {
        while(x <= len) bit[x] = min(INF, bit[x] + k), x += (x & (-x));
    }
    ll Query(int x) {
        ll res = 0;
        while(x) res = min(INF, res + bit[x]), x -= (x & (-x));
        return res;
    }
} B1, B2;
int Find(ll k) {
    int l = 1, r = len, pos = 1;
    while(l <= r) {
        int mid = (l + r) >> 1;
        if(B2.Query(mid) >= k) pos = mid, r = mid - 1;
        else l = mid + 1;
    }
    int ans = B1.Query(pos - 1);
    k -= B2.Query(pos - 1);
    if(tmp[pos] <= 0) ans += B1.Query(pos) - B1.Query(pos - 1);
    else ans += min(k / tmp[pos], B1.Query(pos) - B1.Query(pos - 1));
    return ans;
}
int max_score(int N, int X, int Y, ll K, Ve<int> U, Ve<int> V, Ve<int> W) {
    rep(i, 0, N - 1) to[i].clear();
    path.clear();
    rep(i, 0, N - 2) {
        to[U[i]].pb({V[i], W[i]});
        to[V[i]].pb({U[i], W[i]});
    }
    dep[X] = 0, dfs(X, -1, 0);
    dep[Y] = 0, dfs(Y, -1, 1);
    rep(i, 0, N - 1) {
        c1[i] = min(dis[0][i], dis[1][i]);
        c2[i] = max(dis[0][i], dis[1][i]);
    }
    flag = 0;
    dfs2(X, 0, Y);
    Ve<ll> c;
    rep(i, 0, N - 1) c.pb(c1[i]);
    sort(c.begin(), c.end());
    int ans = 0; ll tK = K;
    for(ll x : c) {
        if(tK >= x) tK -= x, ++ans;
    }
    int ans2 = 0;
    for(int x : path) {
        K -= c1[x], ++ans2;
        c1[x] = c2[x] - c1[x], c2[x] = INF;
    }
    if(K < 0) return ans;
    Ve<pii> A;
    len = 0;
    rep(i, 0, N - 1) A.pb({c1[i], c2[i]}), tmp[++len] = c1[i], tmp[++len] = c2[i] - c1[i];
    sort(tmp + 1, tmp + len + 1);
    len = unique(tmp + 1, tmp + len + 1) - tmp - 1;
    B1.Init(len), B2.Init(len);
    sort(A.begin(), A.end(), [&](pii a, pii b) {
        return a.second < b.second || (a.second == b.second && a.first < b.first);
    });
    Ve<pii> B;
    for(auto [x, y] : A){
        int px = lower_bound(tmp + 1, tmp + len + 1, x) - tmp;
        int py = lower_bound(tmp + 1, tmp + len + 1, y - x) - tmp;
        B.pb({px, py});
    }
    rep(i, 0, N - 1) {
        B1.Upd(B[i].first, 1);
        B2.Upd(B[i].first, A[i].first);
    }
    rep(i, 0, N) {
        if(K < 0) break;
        ans = max(ans, ans2 + Find(K) + i);
        if(i < N) {
            B1.Upd(B[i].first, -1);
            B2.Upd(B[i].first, -A[i].first);
            K -= A[i].first;
            B1.Upd(B[i].second, 1);
            B2.Upd(B[i].second, A[i].second - A[i].first);
        }
    }
    return ans;
}
```
