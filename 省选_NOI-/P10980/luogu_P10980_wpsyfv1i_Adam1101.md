## 前置知识：简单的斜率优化 DP
对于一个形如：

$$
\textit{dp}_i = A_i + \min \{ Y_j + K_i \cdot X_j \}
$$

的转移方程，可以把它看成是一条斜率为 $K_i$，经过点 $(X_j, Y_j)$ 的直线的截距的最小值。

可以证明取到最小值的点一定在这几个点的下凸包上，于是可以用数据结构去维护这个凸包以优化转移。

## 题意简述
有 $n$ 个任务，完成第 $i$ 个任务的时间为 $t_i$，现在要将这 $n$ 个任务分为若干个连续组，每组用时为 $\sum t_i + s$，每个组顺序完成，每个任务的费用为 $(T + \sum t_i + s) \cdot c_i$，其中 $T$ 为之前所有组的完成时间之和，最小化总花费。

## 思路
### 暴力思路
不难想到一个 $O(n^2)$ 暴力 DP。

设 $dp_i$ 为完成前 $i$ 个任务的最小花费，则有：

$$
\textit{dp}_i = \min_{0 \le j < i} \{ \textit{dp}_j + \textit{st}_i (\textit{sc}_i - \textit{sc}_j) + s(\textit{sc}_n - \textit{sc}_j) \}
$$

其中 $\textit{st}$ 表示 $t$ 的前缀和，$\textit{sc}$ 表示 $c$ 的前缀和。

理解一下，把前面 $j$ 个先做完，第 $j + 1$ 到 $i$ 个放一组，但是我们没法知道前 $j$ 个分了几组，所以选择在每个 $\textit{dp}$ 中提前算好 $s$ 的影响，就是 $s (\textit{sc}_n - \textit{sc}_j)$。

所以其实严格来说 $\textit{dp}$ 数组的定义并不是那样的，只是真正的定义不太好描述，就这样好理解一些。

这其实就是[P2365 [IOI 2002] 任务安排](https://www.luogu.com.cn/problem/P2365)的做法，只是本题肯定超时，所以要优化。

### 优化
把转移方程展开：

$$
\textit{dp}_i = \min_{0 \le j < i} \{
\textit{dp}_j
+ \textit{st}_i \cdot \textit{sc}_i
- \textit{st}_i \cdot \textit{sc}_j
+ s \cdot \textit{sc}_n
- s \cdot \textit{sc}_j
\}
$$

把与 $j$ 无关的项提出来：

$$
\textit{dp}_i = 
\textit{st}_i \cdot \textit{sc}_i +
s \cdot \textit{sc}_n +
\min_{0 \le j < i} \{
\textit{dp}_j -
(\textit{st}_i + s) \cdot \textit{sc}_j
\}
$$

换一下元：

$$
\textit{dp}_i = 
\textit{st}_i \cdot \textit{sc}_i +
s \cdot \textit{sc}_n +
\min_{0 \le j < i} \{
Y_j - K_i \cdot X_j
\}
$$

（其中 $K_i = \textit{st}_i + s$，$Y_j = \textit{dp}_j$，$X_j = \textit{sc}_j$）

就成了斜率优化 DP 的标准式子。

如果 $t_i \ge 0$ 且 $c_i \ge 0$，那就是[P10979 任务安排 2](https://www.luogu.com.cn/problem/P10979)，斜率 $K$ 和横坐标 $X$ 都单调不降，直接单调队列维护下凸包就可以了。

但偏偏本题 $c_i$ 可以小于 $0$，横坐标 $X$ 单调的性质就没有了，意思是这个点可以在任意位置插入，可能影响凸包的形状，也可能把其他的点“挤”出凸包。

于是我们就需要一个支持任意位置插入和删除的数据结构。

平衡树显然可以做到，但是我们显然并不想写，于是我们请出 STL。

### vector
欸，`vector` 不正好可以 `insert` 和 `erase` 吗？我们试试看呗。

于是我写出了如下代码：

::::info[`vector` 做法]
```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;
using lll = __int128;
constexpr int N = 3e5 + 10;

int t[N], c[N];
ll st[N], sc[N];
ll dp[N];

struct Point {  // 点
    ll x, y;
};
vector<Point> hull;  // 凸包上的点

bool Bad(const Point& a, const Point& b, const Point& c) {  // 检查中间的点 b 是否可以删除
    return (lll)(a.y - b.y) * (b.x - c.x) >= (lll)(b.y - c.y) * (a.x - b.x);
}

void Insert(ll x, ll y) {  // 插入
    int l = 0, r = hull.size();  // 二分找到位置
    while (l < r) {
        int mid = l + r >> 1;
        if (hull[mid].x >= x) r = mid;
        else l = mid + 1;
    }
    int pos = l;

    if (pos < hull.size() && hull[pos].x == x) {  // 如有同一 x 坐标有多个点则取 y 较小的
        if (hull[pos].y <= y) return;
        hull.erase(hull.begin() + pos);
    }

    if (pos > 0 && pos < hull.size() && Bad(hull[pos - 1], {x, y}, hull[pos])) {  // 本身不在凸包上，返回
        return;
    }

    while (pos >= 2 && Bad(hull[pos - 2], hull[pos - 1], {x, y})) {  // “挤”掉左侧的点
        hull.erase(hull.begin() + pos - 1);
        --pos;
    }

    while (pos + 1 < hull.size() && Bad({x, y}, hull[pos], hull[pos + 1])) {  // “挤”掉右侧的点
        hull.erase(hull.begin() + pos);
    }

    hull.insert(hull.begin() + pos, {x, y});  // 真正的插入
}

bool Check(int mid, ll k) {  // 检查是否是最优决策点
    return hull[mid + 1].y - hull[mid].y > k * (hull[mid + 1].x - hull[mid].x);
}

ll Query(ll k) {  // 二分查找最优决策点
    int l = 0, r = hull.size() - 1;
    while (l < r) {
        int mid = l + r >> 1;
        if (Check(mid, k)) r = mid;
        else l = mid + 1;
    }
    return hull[l].y - k * hull[l].x;  // 公式
}

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n, s;
    cin >> n >> s;
    for (int i = 1; i <= n; ++i) {
        cin >> t[i] >> c[i];
        st[i] = st[i - 1] + t[i];
        sc[i] = sc[i - 1] + c[i];
    }

    Insert(0, 0);  // 初始决策点 (0, 0)

    for (int i = 1; i <= n; ++i) {
        dp[i] = st[i] * sc[i] + s * sc[n] + Query(st[i] + s);  // 转移
        Insert(sc[i], dp[i]);
    }

    cout << dp[n] << '\n';
}
```
::::

可以得到 [99 分](https://www.luogu.com.cn/record/301744283)的高分，TLE 了一个点。

经过分析我们发现，`vector` 的插入和删除是 $O(n)$ 的，虽然常数较小，但仍可以构造数据卡到 $O(n^2)$。

### set
其实解决这一点很简单，~~只要卡一卡就能过了~~，只要用一个能快速插入和删除的数据结构就好了，`set` 就是一个很好的选择。

于是我们可以仿照 `vector` 写出如下代码：

::::info[`set` 做法]
```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;
using lll = __int128;
constexpr int N = 3e5 + 10;

int t[N], c[N];
int st[N], sc[N];
ll dp[N];

struct Point {  // 点
    int x;
    ll y;

    bool operator<(const Point& other) const { return x < other.x; }  // set 需要比较器
};
set<Point> hull;

bool Bad(const Point& a, const Point& b, const Point& c) {  // 判断 b 是否不在凸包上
    return (lll)(a.y - b.y) * (b.x - c.x) >= (lll)(b.y - c.y) * (a.x - b.x);
}

void Insert(int x, ll y) {
    Point p = {x, y};
    auto it = hull.lower_bound(p);

    if (it != hull.end() && it->x == x) {  // 同 x 取 y 小的
        if (it->y <= y) return;
        it = hull.erase(it);
    }

    if (it != hull.begin() && it != hull.end() && Bad(*prev(it), p, *it)) {  // 不在凸包上
        return;
    }

    while (it != hull.begin()) {  // 向左删除
        auto it1 = prev(it);
        if (it1 == hull.begin()) break;
        if (Bad(*prev(it1), *it1, p)) hull.erase(it1);
        else break;
    }

    while (it != hull.end()) {  // 向右删除
        auto it1 = next(it);
        if (it1 == hull.end()) break;
        if (Bad(p, *it, *it1)) it = hull.erase(it);
        else break;
    }

    hull.insert(p);
}

template <typename It>
bool Check(It now, It nxt, ll k) {  // 判断是否是最有决策点
    return (lll)nxt->y - now->y < (lll)k * (nxt->x - now->x);
}

ll Query(ll k) {
    auto it = hull.begin();

    while (next(it) != hull.end() && Check(it, next(it), k)) ++it;

    return it->y - k * it->x;
}

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n, s;
    cin >> n >> s;
    for (int i = 1; i <= n; ++i) {
        cin >> t[i] >> c[i];
        st[i] = st[i - 1] + t[i];
        sc[i] = sc[i - 1] + c[i];
    }

    Insert(0, 0);  // 初始决策点

    for (int i = 1; i <= n; ++i) {
        dp[i] = 1LL * st[i] * sc[i] + 1LL * s * sc[n] + Query(st[i] + s);  // 转移
        Insert(sc[i], dp[i]);  // 插入凸包
    }

    cout << dp[n] << '\n';
}
```
::::

一交，发现只有 [78 分](https://www.luogu.com.cn/record/301768905)。

其实写的时候就应该察觉到了，`set` 不支持随机访问，导致不能二分，只能暴力查询，被卡到 $O(n^2)$ 直接爆炸。

所以，还要更强的数据结构。

### pbds
难道我们真的只能手写平衡树了吗？

不不不，我们还有 pbds 神器，而且现在 NOI 系列比赛都能用，我们直接套一个支持 `find_by_order` 随机访问的 `pbds::tree` 上去不就行了吗？

很遗憾，还是不行。

::::info[pbds::tree 做法]
```cpp
#include <bits/extc++.h>  // 引入头文件
using namespace std;
using ll = long long;
using lll = __int128;
namespace pbds = __gnu_pbds;  // 命名空间

template <typename T, typename Cmp = less<T>>
using ordered_set = pbds::tree<T, pbds::null_type, Cmp, pbds::rb_tree_tag,
                               pbds::tree_order_statistics_node_update>;  // 模板

constexpr int N = 3e5 + 10;
int t[N], c[N];
int st[N], sc[N];
ll dp[N];

struct Point {  // 点
    int x;
    ll y;

    bool operator<(const Point& other) const { return x < other.x; }
};
ordered_set<Point> hull;  // 凸包

bool Bad(const Point& a, const Point& b, const Point& c) {  // 判断是否可以删除点
    return (lll)(a.y - b.y) * (b.x - c.x) >= (lll)(b.y - c.y) * (a.x - b.x);
}

void Insert(int x, ll y) {  // 插入
    Point p = {x, y};
    auto it = hull.lower_bound(p);  // 二分查找插入位置

    if (it != hull.end() && it->x == x) {  // 同 x 取 y 更小的
        if (it->y <= y) return;
        it = hull.erase(it);
    }

    if (it != hull.begin() && it != hull.end() && Bad(*prev(it), p, *it)) {  // 不在凸包上
        return;
    }

    while (it != hull.begin()) {  // 向左
        auto it1 = prev(it);
        if (it1 == hull.begin()) break;
        if (Bad(*prev(it1), *it1, p)) hull.erase(it1);
        else break;
    }

    while (it != hull.end()) {  // 向右
        auto it1 = next(it);
        if (it1 == hull.end()) break;
        if (Bad(p, *it, *it1)) it = hull.erase(it);
        else break;
    }

    hull.insert(p);
}

bool Check(const Point& p1, const Point& p2, ll k) {  // 检查是否可以作为决策点
    return (lll)p2.y - p1.y > (lll)k * (p2.x - p1.x);
}

ll Query(ll k) {  // 二分查找最优决策点
    int l = 0, r = hull.size() - 1;
    while (l < r) {
        int mid = l + r >> 1;
        Point p1 = *hull.find_by_order(mid);  // find_by_order 随机访问
        Point p2 = *hull.find_by_order(mid + 1);
        if (Check(p1, p2, k)) r = mid;
        else l = mid + 1;
    }

    Point p = *hull.find_by_order(l);
    return p.y - k * p.x;
}

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n, s;
    cin >> n >> s;
    for (int i = 1; i <= n; ++i) {
        cin >> t[i] >> c[i];
        st[i] = st[i - 1] + t[i];
        sc[i] = sc[i - 1] + c[i];
    }

    Insert(0, 0);

    for (int i = 1; i <= n; ++i) {
        dp[i] = 1LL * st[i] * sc[i] + 1LL * s * sc[n] + Query(st[i] + s);  // 转移
        Insert(sc[i], dp[i]);
    }

    cout << dp[n] << '\n';
}
```
::::

还是[过不了](https://www.luogu.com.cn/record/301772868)。

冷静分析原因发现，`pbds::tree` 的 `find_by_order` 是 $O(\log n)$ 的，再加上外层的二分就是 $O(n \log^2 n)$ 的，虽然理论应该可过，但是因为 `pbds::tree` 常数太大或者是我写得太丑被卡掉了。

### FHQ Treap
最终我们还是被迫回到了手写平衡树上。

因为自己写的 Treap 或 Splay 能在树上二分查找，可以省掉一个 $\log$，$O(n \log n)$ [轻松通过](https://www.luogu.com.cn/record/301808426)。

具体地，对每个节点维护一个 `lmost` 和 `rmost`，表示该节点子树内最靠左和最靠右的节点，用来查找前面的和后面的，然后其他操作就是基本的 FHQ Treap 操作了，具体可以参见代码。

::::success[FHQ Treap]
```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;
using ull = unsigned long long;
using lll = __int128;
constexpr int N = 3e5 + 10;
int t[N], c[N];
int st[N], sc[N];
ll dp[N];

struct Point {  // 点
    int x;
    ll y;
};

struct Node {
    int ls, rs;
    int siz;
    ull dat;
    int lmost, rmost;
    Point val;
} tr[N];
int tot, rt;
mt19937 rng(chrono::steady_clock::now().time_since_epoch().count());

int NewNode(const Point& p) {  // 新建节点
    ++tot;
    tr[tot] = {0, 0, 1, rng(), tot, tot, p};
    return tot;
}

void PushUp(int node) {  // 向上更新信息
    tr[node].siz = tr[tr[node].ls].siz + tr[tr[node].rs].siz + 1;
    tr[node].lmost = tr[node].ls ? tr[tr[node].ls].lmost : node;
    tr[node].rmost = tr[node].rs ? tr[tr[node].rs].rmost : node;
}

void Split(int node, int val, int& a, int& b) {  // 分裂
    if (!node) return a = b = 0, void();
    if (tr[node].val.x < val) {
        a = node;
        Split(tr[node].rs, val, tr[node].rs, b);
    } else {
        b = node;
        Split(tr[node].ls, val, a, tr[node].ls);
    }
    PushUp(node);
}

int Merge(int a, int b) {  // 合并
    if (!a || !b) return a + b;
    if (tr[a].dat < tr[b].dat) {
        tr[a].rs = Merge(tr[a].rs, b);
        PushUp(a);
        return a;
    } else {
        tr[b].ls = Merge(a, tr[b].ls);
        PushUp(b);
        return b;
    }
}

int PopRight(int node) {  // 删除 node 子树中最靠右的节点，用于维护凸包
    if (!tr[node].rs) return tr[node].ls;
    tr[node].rs = PopRight(tr[node].rs);
    PushUp(node);
    return node;
}

int PopLeft(int node) {  // 删除 node 子树中最靠左的节点
    if (!tr[node].ls) return tr[node].rs;
    tr[node].ls = PopLeft(tr[node].ls);
    PushUp(node);
    return node;
}

bool Bad(const Point& a, const Point& b, const Point& c) {
    return (lll)(a.y - b.y) * (b.x - c.x) >= (lll)(b.y - c.y) * (a.x - b.x);
}

void Insert(int x, ll y) {  // 插入
    Point p = {x, y};

    int a, tmp, b, c;  // 分裂出这一棵树
    Split(rt, x, a, tmp);
    Split(tmp, x + 1, b, c);

    if (b) {  // 同 x 取 y 小的
        if (tr[b].val.y <= y) return rt = Merge(a, Merge(b, c)), void();
        b = 0;
    }

    if (a && c) {  // 若本身不在凸包上
        int pre = tr[a].rmost;
        int nxt = tr[c].lmost;
        if (Bad(tr[pre].val, p, tr[nxt].val)) return rt = Merge(a, c), void();
    }

    while (tr[a].siz > 1) {  // 向左
        int lst = tr[a].rmost;
        a = PopRight(a);
        int pre = tr[a].rmost;
        if (Bad(tr[pre].val, tr[lst].val, p)) continue;
        tr[lst].ls = 0;
        PushUp(lst);
        a = Merge(a, lst);
        break;
    }

    while (tr[c].siz > 1) {  // 向右
        int fst = tr[c].lmost;
        c = PopLeft(c);
        int nxt = tr[c].lmost;
        if (Bad(p, tr[fst].val, tr[nxt].val)) continue;
        tr[fst].rs = 0;
        PushUp(fst);
        c = Merge(fst, c);
        break;
    }

    int mid = NewNode(p);  // 新节点
    rt = Merge(a, Merge(mid, c));  // 记得把原树合并回去
}

bool Check(const Point& p1, const Point& p2, ll k) {
    return (lll)p2.y - p1.y >= (lll)k * (p2.x - p1.x);
}

int Query(int node, ll k) {  // 树上二分查找
    if (!node) return 0;

    if (tr[node].rs) {
        int nxt = tr[tr[node].rs].lmost;
        if (!Check(tr[node].val, tr[nxt].val, k)) return Query(tr[node].rs, k);
    }

    if (tr[node].ls) {
        int pre = tr[tr[node].ls].rmost;
        if (Check(tr[pre].val, tr[node].val, k)) return Query(tr[node].ls, k);
    }

    return node;  // 注意返回的是节点编号
}

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n, s;
    cin >> n >> s;
    for (int i = 1; i <= n; ++i) {
        cin >> t[i] >> c[i];
        st[i] = st[i - 1] + t[i];
        sc[i] = sc[i - 1] + c[i];
    }

    Insert(0, 0);

    for (int i = 1; i <= n; ++i) {
        ll k = st[i] + s;
        int node = Query(rt, k);
        ll best = tr[node].val.y - k * tr[node].val.x;
        dp[i] = 1LL * st[i] * sc[i] + 1LL * s * sc[n] + best;  // 转移
        Insert(sc[i], dp[i]);
    }

    cout << dp[n] << '\n';
}
```
::::

## 总结
对比一下几种数据结构：
|数据结构      |插入/删除     |查询        |总复杂度      |
|:--------:|:--------:|:--------:|:--------:|
|`vector`  |$O(n)$    |$O(\log n)$|$O(n^2)$  |
|`set`     |$O(\log n)$|$O(n)$    |$O(n^2)$  |
|`pbds::tree`|$O(\log n)$|$O(\log^2 n)$|$O(n \log^2 n)$|
|FHQ Treap |$O(\log n)$|$O(\log n)$|$O(n \log n)$|

~~还是自己写最靠谱。~~
