upd 26/10/7：经过各种卡常技巧后，荣获本题**最优解**：
![image.png](https://cdn.luogu.com.cn/upload/image_hosting/g7x8rbf4.webp)
优化方法：不使用 stl。对的。就是这样。
# 思路
看到这道题目，发现是一道暴力模拟题。那第一步肯定是把题面里给的点重新排成原多边形。稍加思考，我们可以想到，题面保证了不可能排出第二个合法的多边形，说明没有给出任何三点共线的数据。

我们考虑如何来构造这个多边形。考虑最右边的点。显然其中最上面的点一定连接了它下面的这个点，最下面的点也一定连接了它上面的这个点。又由于没有三点共线段，我们可以类似地推出多边形一定是在每个 $x$ 坐标对应的点集 $\{V_x\}$ 中，一定有且只有第 $2k+1$ 个点和第 $2k+2$ 个点之间两边。对 $y$ 坐标进行同理的操作，我们就得到了这个多边形上的所有边啦。

我们连完边后，任意钦定一个点作为起点，然后沿着抽到的第一条边的方向（顺时针或逆时针）去求得完整的多边形。

然后我们就是处理每个奶牛的散步路线了。不难想到，这种大模拟，我们尽量标准化每种情况，一定是百利而无一害的。所以我们除了**一定**得特判两只奶牛是否在同一条栅栏上的情况外，其他情况统一按照以下步骤处理：
1. 找到起点和终点分别在哪条边上，以及离边的端点顺环 / 逆环方向要走的距离。
2. 处理两条边的端点之间的最短距离。
3. 给最短距离加上第一个步骤中求得的零碎距离
4. 判断顺环还是逆环走。
5. 差分维护哪些栅栏被走到了。
这样做的好处在于不需要再加个在栅栏点上的特判，而且方便用函数封装。

思路大致如上，我们接下来就展示一下我的实现方法吧，保证**码风清爽，同时拥有易于理解的模块化封装**。
# 注意事项
- 特判两只奶牛有人可能会直接以为经过了 $0$ 个栅栏，但是也可能是绕了一圈然后经过了全部栅栏。
- 数组的下标自己写的时候一定要记清。~~不然喜提 RE 根本就是评测姬顺手的事~~
# AC Code
虽然有 [200 多行的 submission](https://www.luogu.com.cn/record/294289875)，但是跑进了[最优解第一页](https://www.luogu.com.cn/record/list?pid=P10278&user=&status=&orderBy=1&page=1)呢喵~
```cpp
/**
 * @author: peter_code
 * @date: 2026/8/20 19:36
 * @brief: P10278
*/
#include <bits/stdc++.h>
using namespace std;
typedef long long ll;
typedef pair<int, int> pii;
const int MOD = 1e9 + 7; // 998244353;
const int INF = 2e9; // const ll INF = 4e18
const int N = 2e5 + 5, P = 2e5 + 5;
struct Edge {
    int v, nxt;
    ll w;
} e[P << 2];
int head[P], tot;
void add_edge(int u, int v, ll w) {
    ++tot;
    e[tot] = Edge{v, head[u], w};
    head[u] = tot;
}
int n, p;
map<int, vector<pii>> mpx, mpy;
int dfn[N], rev[N];
ll ans[N];
struct Node {
    int x, y;
} a[P];
ll pre[P];
ll dist(ll x1, ll y1, ll x2, ll y2);
// 给输入的柱子排序
void sort_pole() {
    for (auto &i: mpx) {
        sort(i.second.begin(), i.second.end(), [](pii A, pii B) {
            return A.first < B.first;
        });
        // printf("mpx[%d]: ", i.first);
        // for (auto j: i.second) printf("%d ", j.first);
        // printf("\n");
        for (int j = 0; j < i.second.size(); j += 2) {
            // 给j和j+1连一条边
            // printf("(%d<->%d), w=%d\n", i.second[j].second, i.second[j + 1].second, i.second[j + 1].first - i.second[j].first);
            add_edge(i.second[j].second, i.second[j + 1].second, i.second[j + 1].first - i.second[j].first);
            add_edge(i.second[j + 1].second, i.second[j].second, i.second[j + 1].first - i.second[j].first);
        }
    }
    for (auto &i: mpy) {
        sort(i.second.begin(), i.second.end(), [](pii A, pii B) {
            return A.first < B.first;
        });
        // printf("mpy[%d]: ", i.first);
        // for (auto j: i.second) printf("%d ", j.first);
        // printf("\n");
        for (int j = 0; j < i.second.size(); j += 2) {
            // 给j和j+1连一条边
            // printf("(%d<->%d), w=%d\n", i.second[j].second, i.second[j + 1].second, i.second[j + 1].first - i.second[j].first);
            add_edge(i.second[j].second, i.second[j + 1].second, i.second[j + 1].first - i.second[j].first);
            add_edge(i.second[j + 1].second, i.second[j].second, i.second[j + 1].first - i.second[j].first);
        }
    }
    int lst = 0, cur = 1; // 记录当前在输入的哪个地方
    for (int i = 1; i <= p; ++i) {
        // printf("dfn[%d]=%d\n", cur, i);
        dfn[cur] = i;
        rev[i] = cur;
        for (int j = head[cur]; j; j = e[j].nxt) {
            int v = e[j].v;
            if (v == lst) continue;
            lst = cur;
            cur = v;
            break;
        }
    }
    // 将柱子按顺序排好
    for (auto &i: mpx)
        for (auto &j: i.second) {
            j.second = dfn[j.second];
            a[j.second] = {i.first, j.first};
        }
    for (auto &i: mpy)
        for (auto &j: i.second){
            j.second = dfn[j.second];
            a[j.second] = {j.first, i.first};
        }
    // 预处理前缀和
    for (int i = 2; i <= p; ++i) {
        pre[i] = pre[i - 1] + dist(a[i - 1].x, a[i - 1].y, a[i].x, a[i].y);
    }
    pre[p + 1] = pre[p] + dist(a[1].x, a[1].y, a[p].x, a[p].y);
}

// 二分查找最后一处<=x的地方
int find(vector<pii> &v, int x) {
    int l = 0, r = v.size() - 1;
    // printf("v: ");
    // for (auto i: v) printf("(%d, %d) ", i.first, i.second);
    // printf("\n");
    while (l < r) {
        int mid = l + r + 1 >> 1;
        if (v[mid].first <= x) l = mid;
        else r = mid - 1;
    }
    return l;
}

// 查找(x,y)所处的是哪根柱子上
pii find_pole(int x, int y) {
    // printf("Find pole for (%d, %d)\n", x, y);
    int idx;
    if (mpx.find(x) != mpx.end()) {
        // printf("mpx[%d] exists\n", x);
        idx = find(mpx[x], y);
        // printf("Found in %d\n", idx);
        int ly = mpx[x][idx].first;
        if (ly == y) { // 特判(x,y)为柱子的情况
            // return {mpx[x][idx].second, mpx[x][idx].second % n + 1};
            return {mpx[x][idx].second, mpx[x][idx].second};
        }
        if (idx % 2 == 0) { // 这根柱子的确在y方向连了一条向着这个点的边
            int ry = mpx[x][idx + 1].first;
            // 这根柱子的范围是(x, [ly, ry])
            if (ly <= y && y <= ry) {
                return {mpx[x][idx].second, mpx[x][idx + 1].second};
            }
        }
    }
    // 固定y，此时这个点必定在x方向的某条边上
    // if (x == 3 && y == 5)
    // printf("mpy[%d] exists\n", y);
    idx = find(mpy[y], x);
    if (mpy[y][idx].first == x) return {mpy[y][idx].second, mpy[y][idx].second};
    return {mpy[y][idx].second, mpy[y][idx + 1].second};
}

ll dist(ll x1, ll y1, ll x2, ll y2) {
    if (x1 == x2) return llabs(y2 - y1);
    return llabs(x2 - x1);
}
ll get_dist(int a, int b) {
    // printf("get_dist between pole %d ans pole %d\n", a, b);
    if (a <= b) return pre[b] - pre[a];
    return get_dist(1, b) + get_dist(a, p + 1);
}
ll d[P]; // 差分数组
void update(int l, int r) { // 区间加1
    // printf("Add 1 to interval [%d, %d]\n", l, r);
    if (l <= r) {
        ++d[l];
        --d[r + 1];
        return ;
    }
    update(l, p);
    update(1, r);
}
void solve() {
    int x1, y1, x2, y2;
    cin >> x1 >> y1 >> x2 >> y2;
    // 先找到(x1,y1),(x2,y2)与其分别的线段上两头的距离
    auto [l1, r1] = find_pole(x1, y1);
    if (l1 > r1) swap(l1, r1);
    if (l1 == 1 && r1 == p) swap(l1, r1);
    // 保证l1, r1按照环上顺序排列
    // printf("(%d, %d) is on Edge: %d(%d, %d)<->%d(%d, %d)\n", x1, y1, l1, a[l1].x, a[l1].y, r1, a[r1].x, a[r1].y);

    auto [l2, r2] = find_pole(x2, y2);
    if (l2 > r2) swap(l2, r2);
    if (l2 == 1 && r2 == p) swap(l2, r2);
    // 保证l2, r2按照环上顺序排列
    // printf("(%d, %d) is on Edge: %d(%d, %d)<->%d(%d, %d)\n", x2, y2, l2, a[l2].x, a[l2].y, r2, a[r2].x, a[r2].y);
    // 特判两点在同一线段上
    if (l1 == l2 && r1 == r2) {
        // 此时顺环距离仅为两点之间距离
        ll D = dist(x1, y1, x2, y2);
        // printf("distance between 2 points: D=%d\n", D);
        // printf("D=%d, full loop=%d\n", D, pre[p + 1]);
        if (D < pre[p + 1] - D) { // 顺着走更好
            // printf("DONT need to go from any pole\n");
            // update(r1, l2);
        }
        else {
            // 全走一遍
            // printf("need to go by full loop\n");
            update(1, p);
        }
        return ;
    }

    // 计算出两点之间顺环走距离，然后用环总距离相减可以得到逆着环走距离
    // 顺环距离
    ll D = dist(x1, y1, a[r1].x, a[r1].y) + dist(x2, y2, a[l2].x, a[l2].y); // 先算到栅栏端点的距离
    // printf("distance between 2 points: D=%d\n", D);
    D += get_dist(r1, l2); // 再算两个栅栏之间的距离
    // printf("D=%d, full loop=%d\n", D, pre[p + 1]);
    if (D < pre[p + 1] - D) { // 顺着走更好
        // printf("Go from pole %d(%d, %d) to %d(%d, %d)\n", r1, a[r1].x, a[r1].y, l2, a[l2].x, a[l2].y);
        update(r1, l2);
    }
    else {
        // printf("Go from pole %d(%d, %d) to %d(%d, %d)\n", r2, a[r2].x, a[r2].y, l1, a[l1].x, a[l1].y);
        update(r2, l1);
    }
}
int main()
{
    // freopen("D.in", "r", stdin);
    // freopen("D.out", "w", stdout);
    ios::sync_with_stdio(0);
    cin.tie(0);
    cin >> n >> p;
    for (int i = 1; i <= p; ++i) {
        int x, y;
        cin >> x >> y;
        mpx[x].push_back({y, i});
        mpy[y].push_back({x, i});
    }
    sort_pole(); // 清爽多了
    // for (int i = 1; i <= p; ++i)
    //     printf("%dth pole: (%d, %d)\n", i, a[i].x, a[i].y);
    
    while (n--) solve();

    for (int i = 1; i <= p; ++i) {
        // printf("d[%d]=%d\n", i, d[i]);
        d[i] += d[i - 1];
        ans[rev[i]] = d[i];
    }
    for (int i = 1; i <= p; ++i) {
        cout << ans[i] << '\n';
    }
    return 0;
}
```

~~管理大大求过 qwq~~
