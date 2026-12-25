结论 $1$：若已到达一个点 $(x,y)$，那么对于任意满足 $\min(|x' - x|, |y' - y|) \leq k-1$ 且 $\max(|x' - x|, |y' - y|) \leq k$ 的点均能通过一次额外操作到达。

说人话就是：

![](https://cdn.luogu.com.cn/upload/image_hosting/2b5ws08s.png)

以图中 $k=3$ 为例，红色框起来的部分都可以如蓝色正方形内部的格子一样通过一次操作到达。

根据这个结论可以进行 $O(rcn^2)$ 的 `0-1bfs`。然而 $n$ 的范围太大，仍然不可过。继续观察。

结论 $2$：若到达当前节点后终点不在结论 $1$ 的范围内，则这个点到终点的任意一条路径必然至少经过一个结论 $1$ 图中边界上的 $4 \times (2n-1)$ 个点。

![](https://cdn.luogu.com.cn/upload/image_hosting/rgiuh59b.png)

如图， $T$ 为终点，涂色部分为必经点。

这条结论确实是废话，但由它可以得知我们在转移时只需要关注这些边界点，因为经过内部点的路径都一定会经过它们。除非当前节点与边界无障碍连通，否则由当前节点更新边界点的距离时至少要经过一次操作。因此在进行边权为 $1$ 即进行了一次操作的转移时并不需要更新除它们以外的节点的状态，因为不会更优。

于是可以做到 $O(rcn)$。

如果每行与每列用并查集来快速查询当前节点后第一个没被删除的节点，复杂度即可降为 $O(rc\alpha(r))$，可以通过。

代码中 $n,m,k$ 分别代表题目中的 $r,c,n$。

```cpp
#include<bits/stdc++.h>
#define mp make_pair
#define fi first
#define se second
#define ef emplace_front
#define eb emplace_back

using namespace std;

const int dx[] = {0, 0, 1, -1};
const int dy[] = {1, -1, 0, 0};

int n, m, k;
int sx, sy, tx, ty;

#define ingrid(x, y) ((x) >= 0 && (x) < n && (y) >= 0 && (y) < m)
#define enc(x, y) ((x) * m + (y))
#define dec(x) mp((x) / m, (x) % m)

// ingrid(x, y): 查询 (x, y) 是否超出网格边界.
// enc(x, y): 将二维坐标转化为一维标号,方便使用并查集.
// dec(x, y): enc 的逆操作.

int find(int x, int *pa) {
    while (x != pa[x]) x = pa[x] = pa[pa[x]];
    return x;
}
void merge(int x, int y, int *parow, int *pacol) {
    // 在并查集中删除节点
    int id = enc(x, y);
    if (x + 1 < n && find(id, parow) == id) parow[id] = find(enc(x + 1, y), parow);
    if (y + 1 < m && find(id, pacol) == id) pacol[id] = find(enc(x, y + 1), pacol);
    return;
}
void solve() {
    cin >> n >> m >> k;
    cin >> sx >> sy >> tx >> ty;
    --sx, --sy, --tx, --ty;
    char c[n * m + 10];
    int dis[n * m + 10]; memset(dis, 0x3f, sizeof dis);
    int parow[n * m + 10], pacol[n * m + 10];
    iota(parow, parow + n * m, 0), iota(pacol, pacol + n * m, 0);
    bool upd[n * m + 10] = {};
    for (int i = 0; i < n; ++i)
        for (int j = 0; j < m; ++j) cin >> c[enc(i, j)];
    // 0-1 bfs
    deque<int> q; q.eb(enc(sx, sy)), dis[enc(sx, sy)] = 0;
    merge(sx, sy, parow, pacol);
    int ans = INT_MAX;
    while (!q.empty()) {
        int x, y; tie(x, y) = dec(q.front()), q.pop_front();
        int p = enc(x, y), d = dis[p];
        if (upd[p]) continue;
        upd[p] = true;
        // 更新答案 (注意第二种情况不能 continue, 因为当前点可能与终点连通)
        if (x == tx && y == ty) {
            ans = min(ans, d);
            continue;
        }
        else if (min(abs(x - tx), abs(y - ty)) <= k - 1 && max(abs(x - tx), abs(y - ty)) <= k) ans = min(ans, d + 1);
        // 不操作
        for (int i = 0; i < 4; ++i) {
            int xx = x + dx[i], yy = y + dy[i];
            int id = enc(xx, yy);
            if (!ingrid(xx, yy) || dis[id] <= d || c[id] == '#') continue;
            dis[id] = d, q.ef(id), merge(xx, yy, parow, pacol);
        }
        // 上边界
        int xx, yy; xx = max(0, x - k);
        for (yy = max(0, y - k + 1); yy < y + k && yy < m; ++yy) {
            yy = dec(find(enc(xx, yy), pacol)).se;
            int id = enc(xx, yy);
            if (dis[id] <= d + 1 || yy >= y + k) continue;
            dis[id] = d + 1, q.eb(id), merge(xx, yy, parow, pacol);
        }
        // 下边界
        xx = min(n - 1, x + k);
        for (yy = max(0, y - k + 1); yy < y + k && yy < m; ++yy) {
            yy = dec(find(enc(xx, yy), pacol)).se;
            int id = enc(xx, yy);
            if (dis[id] <= d + 1 || yy >= y + k) continue;
            dis[id] = d + 1, q.eb(id), merge(xx, yy, parow, pacol);
        }
        // 左边界
        yy = max(0, y - k);
        for (xx = max(0, x - k + 1); xx < x + k && xx < n; ++xx) {
            xx = dec(find(enc(xx, yy), parow)).fi;
            int id = enc(xx, yy);
            if (dis[id] <= d + 1 || xx >= x + k) continue;
            dis[id] = d + 1, q.eb(id), merge(xx, yy, parow, pacol);
        }
        // 右边界
        yy = min(m - 1, y + k);
        for (xx = max(0, x - k + 1); xx < x + k && xx < n; ++xx) {
            xx = dec(find(enc(xx, yy), parow)).fi;
            int id = enc(xx, yy);
            if (dis[id] <= d + 1 || xx >= x + k) continue;
            dis[id] = d + 1, q.eb(id), merge(xx, yy, parow, pacol);
        }
    }
    cout << ans << endl;
    return;
}

int main() {
    ios:: sync_with_stdio(false);
    cin.tie(0), cout.tie(0);
    solve();
    return 0;
}

```
