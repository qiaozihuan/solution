少见的平衡树做法。

## 前置知识：简单的斜率优化 DP
对于一个形如：

$$
\textit{dp}_i = A_i + \min \{ Y_j - K_i \cdot X_j \}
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

这其实就是 [P2365 [IOI 2002] 任务安排](https://www.luogu.com.cn/problem/P2365)的做法，只是本题肯定超时，所以要优化。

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

如果 $t_i \ge 0$ 且 $c_i \ge 0$，那就是 [P10979 任务安排 2](https://www.luogu.com.cn/problem/P10979)，斜率 $K$ 和横坐标 $X$ 都单调不降，直接单调队列维护下凸包就可以了。

但偏偏本题 $c_i$ 可以小于 $0$，横坐标 $X$ 单调的性质就没有了，意思是这个点可以在任意位置插入，可能影响凸包的形状，也可能把其他的点“挤”出凸包。

于是我们就需要一个支持任意位置插入和删除的数据结构。

想到平衡树。

### 插入
加入一个点 $(X_i, Y_i)$，我们先判断它是否在凸包上，设 $\mathit{pre}$ 和 $\mathit{nxt}$ 为其左右两点，若

$$
\frac{Y_i - Y_{\mathit{pre}}}{X_i - X_{\mathit{pre}}} \ge \frac{Y_{\mathit{nxt}} - Y_i}{X_{\mathit{nxt}} - X_i}
$$

即呈一个 `∧` 形，凹下去，则这个点根本就不在下凸包上，不用加入。

然后分别向左向右判断是否能把别的点“挤”出下凸包。

具体地，设 $\mathit{pre'}$ 为 $\mathit{pre}$ 左边的节点，若

$$
\frac{Y_{\mathit{pre}} - Y_{\mathit{pre'}}}{X_{\mathit{pre}} - X_{\mathit{pre'}}} \ge \frac{Y_i - Y_{\mathit{pre}}}{X_i - X_{\mathit{pre}}}
$$

则点 $\mathit{pre}$ 不在下凸包上，可以删除。

向右也是同理，若

$$
\frac{Y_{\mathit{nxt}} - Y_i}{X_{\mathit{nxt}} - X_i} \ge \frac{Y_{\mathit{nxt'}} - Y_{\mathit{nxt}}}{X_{\mathit{nxt'}} - X_{\mathit{nxt}}}
$$

则 $\mathit{nxt}$ 可以删除。

### 查询
由于我们平衡树里维护的就是下凸包上的节点，斜率单调不降，所以可以直接树上二分查找最后一个斜率大于等于当前待转移斜率的点，它就是最优决策点。

### 实现细节
对平衡树上每个节点维护 `lmost` 和 `rmost`，表示该节点子树内最靠左和最靠右的节点，用来查找左边的和右边的。

除法交叉相乘用乘法代替避免精度问题，乘积用 `__int128` 避免溢出。

## 复杂度分析
每个决策点最多被插入、删除一次，每次插入、删除复杂度 $O(\log n)$。

树上二分查询复杂度 $O(\log n)$。

总时间复杂度 $O(n \log n)$，空间线性。

## 代码实现
采用 FHQ Treap 实现，时间复杂度期望 $O(n \log n)$。
:::success[AC 代码]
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
:::
