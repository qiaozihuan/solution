这不是我们神秘市赛的题嘛。

图的边权均为 $1$，求最短路，考虑 bfs，每个点只需被松弛一次，依次保证复杂度。考察点 $u$ 能松弛怎么样的点 $v$：

- 若 $v \lt u$，则需有 $u - v \le p_u$ 和 $u - v \le p_v$，即可以松弛的 $v$ 满足 $v \in [u - p_u, u)$ 且 $v + p_v \ge u$。
- 若 $v \gt u$，则需有 $v - u \le p_u$ 和 $v - u \le p_v$，即可以松弛的 $v$ 满足 $v \in (u, u + p_u]$ 且 $v - p_v \le u$。

有区间范围限制，考虑线段树的结构。线段树上每个区间维护 $v + p_v$ 的最大值和 $v - p_v$ 的最小值以判断 $u$ 进入这个节点是否能松弛节点。由于每个节点至多被松弛一次，总复杂度 $\mathcal O(n\log n)$。

::::success[Code]
```cpp
const int N = 2e5 + 5, INF = 0x3f3f3f3f;
int n, s, t, a[N], dis[N];
queue<int> q;

namespace SegTree {
    int mx[N << 2], mn[N << 2]; // max j + p_j || min j - p_j.
    void U(int u) { mx[u] = max(mx[u << 1], mx[u << 1 | 1]), mn[u] = min(mn[u << 1], mn[u << 1 | 1]); }
    void B(int u, int l, int r) {
        if(l == r) {
            if(l == s) mx[u] = -INF, mn[u] = INF; // 无需再被松弛
            else mx[u] = min(l + a[l], n), mn[u] = max(l - a[l], 1);
        } else { int m = l + r >> 1; B(u << 1, l, m), B(u << 1 | 1, m + 1, r), U(u); }
    } void Mmx(int u, int l, int r, int ql, int qr, int lim, int v) { // update from vertex v, if j + p_j >= lim.
        if(ql > qr || l > qr || r < ql || mx[u] < lim) return;
        if(l == r) return dis[l] = dis[v] + 1, q.ep(l), mx[u] = -INF, mn[u] = INF, void(); // 无需再被松弛
        int m = l + r >> 1; Mmx(u << 1, l, m, ql, qr, lim, v), Mmx(u << 1 | 1, m + 1, r, ql, qr, lim, v), U(u);
    } void Mmn(int u, int l, int r, int ql, int qr, int lim, int v) { // update from vertex v, if j - p_j <= lim.
        if(ql > qr || l > qr || r < ql || mn[u] > lim) return;
        if(l == r) return dis[l] = dis[v] + 1, q.ep(l), mx[u] = -INF, mn[u] = INF, void(); // 无需再被松弛
        int m = l + r >> 1; Mmn(u << 1, l, m, ql, qr, lim, v), Mmn(u << 1 | 1, m + 1, r, ql, qr, lim, v), U(u);
    }
}

void solve() {
    cin >> n >> s >> t;
    for(int i = 1; i <= n; i++) cin >> a[i], dis[i] = INF;
    dis[s] = 0, q.ep(s), SegTree::B(1, 1, n);
    while(!q.empty()) {
        int u = q.front(); q.pop();
        SegTree::Mmx(1, 1, n, max(u - a[u], 1), u - 1, u, u);
        SegTree::Mmn(1, 1, n, u + 1, min(u + a[u], n), u, u);
    } cout << dis[t] << '\n';
}

int main() {
    // file(antennas);
    ios::sync_with_stdio(false), cin.tie(0), cout.tie(0);
    for(int Cas, i = (cin >> Cas, 1); i <= Cas; i++) solve();    
    return cout << flush, 0;
}
```
::::

类似题目：[P7214 [JOISC 2020] 治療計画](https://www.luogu.com.cn/problem/P7214)。
