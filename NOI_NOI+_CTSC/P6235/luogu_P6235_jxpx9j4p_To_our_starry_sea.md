### Solution

感觉这道题的性质还是很好的，有一定的思维难度。

首先，一个最基本的 observation 是对于每一个格子，其能且只能被两条对角线覆盖。且对网格进行黑白染色后，黑点和白点互相独立。换言之，对于经过一个点的两条对角线，我们至少需要选择其中的一条进行染色。这显然是二分图最小权点覆盖模型，如果直接网络流做的话期望得分 30pts，加上特殊性质的 10pts 可以得到 40pts。

显然，图论建模的方法可优化空间不大，因此我们考虑从其他角度来刻画这个染色过程。我们不妨先只考虑一个方向的对角线，以***从左上到右下的对角线***为例。发现要么选这条对角线，要么对于该条对角线上的所有的点，经过其的另一条对角线都要选。我们按顺序观察每一条对角线，发现若某条对角线选择了前述的第二种方案，则同时也覆盖了其后的若干条对角线的若干个点，且对于第 $i$ 与第 $j$ 两条对角线，$i < j$，若其都选择了第二个方案，则第 $i$ 条的贡献必然被包含于第 $j$ 条的贡献中。由以上性质我们可以考虑用 dp 来求解该问题。设 $dp_i$ 表示考虑前 $i$ 条对角线，若第 $i$ 条对角线选择了用另一个方向的对角线覆盖，所需要的最小代价。则不难列出转移方程为 $dp_i = \min\limits_{j = 0}^{i - 1}(dp_j + \sum\limits_{k = j + 1}^{i - 1}a_k + cost(j, i))$，其中 $cost(j, i)$ 表示覆盖第 $i$ 条对角线上的未被用第二种方案覆盖第 $j$ 条对角线时染色的点的代价，这个是容易 $O(1)$ 计算的，而 $a_k$ 的和也容易用前缀和计算。从而我们得到了一个 $O(nm)$ 的解法，结合特殊性质可以得到 60pts。

接下来我们考虑进一步探究性质。回到原来的 dp 方程式，发现难以优化的便是 $cost(j, i)$ 这一个量。注意到一条从左下到右上的对角线，其可能有贡献的另一个方向的对角线恰好构成了一个区间。而我们考虑从 $j$ 转移到 $i$，发现每一条需要另外耗费代价的对角线，其的贡献区间恰好为一个前缀。因此我们考虑用线段树维护。预处理出对于每一条左下到右上的对角线，与其有交点的第一条和最后一条左上到右下的对角线，以及需要另外耗费代价的前缀区间。考虑在第一条有交点的对角线出加上代价，而后在最后一条处再减去代价，得到了 $O((n + m) \log(n + m))$ 的做法，可以获得满分。

我自己在写这道题的时候其实已经完成了以上的所有思考，但是注意到本题的预处理中会涉及比较复杂的讨论，故在代码实现上也有所参考了相关题解。

总之，本题在思维与实现上都有一定的难点，可以说是一道好题。

### Code


```cpp
#include <bits/stdc++.h>
using namespace std;
#define ll long long
#define ls(rt) (rt << 1)
#define rs(rt) (rt << 1 | 1)
#define PII pair<int, ll>
#define fi first
#define se second
const int MAXN = 500005;
const ll INF = 1e18;
int n, m;
ll ans = 0, a[MAXN], b[MAXN], sum[MAXN], dp[MAXN];
vector<PII> pos[MAXN], del[MAXN];
struct Segment_Tree {
    ll tr[MAXN << 2], layz[MAXN << 2];
    inline void pushup(int rt) {tr[rt] = min(tr[ls(rt)], tr[rs(rt)]);}
    inline void pushdown(int rt) {
        if (layz[rt]) {
            tr[ls(rt)] += layz[rt], layz[ls(rt)] += layz[rt];
            tr[rs(rt)] += layz[rt], layz[rs(rt)] += layz[rt];
            layz[rt] = 0;
        }
    }
    inline void build(int rt, int l, int r) {
        layz[rt] = 0;
        if (l == r) {
            tr[rt] = INF;
            return;
        }
        int mid = (l + r) >> 1;
        build(ls(rt), l, mid);
        build(rs(rt), mid + 1, r);
        pushup(rt);
    }
    inline void add(int rt, int l, int r, int qx, int qy, ll w) {
        if (qx <= l && r <= qy) {
            tr[rt] += w, layz[rt] += w;
            return;
        }
        int mid = (l + r) >> 1;
        pushdown(rt);
        if (qx <= mid) add(ls(rt), l, mid, qx, qy, w);
        if (qy > mid) add(rs(rt), mid + 1, r, qx, qy, w);
        pushup(rt);
    }
    inline void change(int rt, int l, int r, int way, ll w) {
        if (l == r) {
            tr[rt] = min(tr[rt], w);
            return;
        }
        int mid = (l + r) >> 1;
        pushdown(rt);
        if (way <= mid) change(ls(rt), l, mid, way, w);
        else change(rs(rt), mid + 1, r, way, w);
        pushup(rt);
    }
    inline ll query(int rt, int l, int r, int qx, int qy) {
        if (qx <= l && r <= qy) return tr[rt];
        int mid = (l + r) >> 1;
        ll res = INF;
        if (qx <= mid) res = query(ls(rt), l, mid, qx, qy);
        if (qy > mid) res = min(res, query(rs(rt), mid + 1, r, qx, qy));
        return res;
    }
} Tr;
inline void solve1() {
    int cnt = 0;
    for (int i = 1; i <= n + m - 1; i += 2) cnt++, sum[cnt] = sum[cnt - 1] + a[i];
    if (!cnt) return;
    ll res = sum[cnt];
    int st = 2 - (m & 1), mid = (m - 1) / 2 + 1;
    for (int i = st; i <= n + m - 1; i += 2) {
        int id = (i - st) / 2 + 1;
        if (i <= m) pos[(m - 1) / 2 - id + 2].push_back(make_pair((m - 1) / 2 - id + 1, i));
        else pos[id - mid + 1].push_back(make_pair(id - mid, i));
        if (i < n) del[(i + m) / 2].push_back(make_pair(abs((m - i) / 2), i));
        else del[n + (m - i) / 2].push_back(make_pair(abs((m - i) / 2), i));
    }
    Tr.build(1, 0, cnt);
    Tr.change(1, 0, cnt, 0, 0);
    for (int i = 1; i <= cnt; i++) {
        for (auto now : pos[i]) Tr.add(1, 0, cnt, 0, now.fi, b[now.se]);
        dp[i] = sum[i - 1] + Tr.query(1, 0, cnt, 0, i - 1);
        res = min(res, sum[cnt] - sum[i] + dp[i]);
        Tr.change(1, 0, cnt, i, dp[i] - sum[i]);
        for (auto now : del[i]) Tr.add(1, 0, cnt, 0, now.fi, -b[now.se]);
    }
    ans += res;
}
inline void solve2() {
    int cnt = 0;
    memset(sum, 0, sizeof(sum));
    memset(dp, 0, sizeof(dp));
    memset(Tr.tr, 0x3f, sizeof(Tr.tr));
    memset(Tr.layz, 0, sizeof(Tr.layz));
    for (int i = 2; i <= n + m - 1; i += 2) cnt++, sum[cnt] = sum[cnt - 1] + a[i];
    if (!cnt) return;
    for (int i = 1; i <= n + m + 1; i++) pos[i].clear(), del[i].clear();
    ll res = sum[cnt];
    int st = 1 + (m & 1), mid = m / 2;
    for (int i = st; i <= n + m - 1; i += 2) {
        int id = (i - st) / 2 + 1;
        if (i < m) pos[mid - id + 1].push_back(make_pair(mid - id, i));
        else pos[id - mid].push_back(make_pair(id - mid - 1, i));
        if (i < n) del[(i + m + 1) / 2 - 1].push_back(make_pair((abs(m - i) - 1) / 2, i));
        else del[n + (m - i + 1) / 2 - 1].push_back(make_pair((abs(m - i) - 1) / 2, i));
    }
    Tr.build(1, 0, cnt);
    Tr.change(1, 0, cnt, 0, 0);
    for (int i = 1; i <= cnt; i++) {
        for (auto now : pos[i]) Tr.add(1, 0, cnt, 0, now.fi, b[now.se]);
        dp[i] = sum[i - 1] + Tr.query(1, 0, cnt, 0, i - 1);
        res = min(res, sum[cnt] - sum[i] + dp[i]);
        Tr.change(1, 0, cnt, i, dp[i] - sum[i]);
        for (auto now : del[i]) Tr.add(1, 0, cnt, 0, now.fi, -b[now.se]);
    }
    ans += res;
}
inline int read() {
    int x = 0, f = 1; char ch = getchar();
    while (ch < '0' || ch > '9') {
        if (ch == '-')
            f = -1;
        ch = getchar();
    }
    while (ch >= '0' && ch <= '9') x = x * 10 + ch - '0', ch = getchar();
    return x * f;
}
int main() {
    n = read(), m = read();
    for (int i = 1; i <= n + m - 1; i++) a[i] = read();
    for (int i = 1; i <= n + m - 1; i++) b[i] = read();
    solve1();
    solve2();
    printf("%lld\n", ans);
    return 0;
}

```
