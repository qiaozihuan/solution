## 题目大意：

H 国拥有 $n$ 个城市，这 $n$ 个城市通过 $n - 1$ 条双向道路相互连通，构成一棵树状结构。城市 $1$ 被设定为首都，且是这棵树的根节点。

近期，首都爆发了一种危害性极高的传染病。当局为了控制疫情，决定在一些城市建立检查点，以确保从首都到达任何边境城市（树的叶子节点）时，每条路径上都至少经过一个检查点。需要注意的是，首都是不允许设置检查点的。

现在，在 H 国的一些城市中已经驻扎有军队。军队可以在相邻城市之间移动，并且可以在除首都以外的城市内建立检查点。但每支军队只能在一个城市设立检查点。

### 目标：
- 为了控制疫情并确保所有边境城市受到检查，我们需要设计一个算法，计算出部署检查点所需的最少时间，或者判断是否可以完成该操作。

### 思路：
- 实现一个图的深度优先遍历和路径计算，利用 DFS 及动态规划对图结构进行遍历。
- 使用相关的标记和关系来判断每个节点与其他节点的评估条件。
- 通过分析输入的关系和动态更新状态来计算最终的合法路径。

## Code

```cpp
#include <cstdio> // 引入标准输入输出库
#include <algorithm> // 引入算法库，包含 sort 和其他算法
using namespace std;

// 定义 long long 类型为 int
typedef long long ll;

// 常量定义
const int N = 3e5 + 5; // 最大节点数
const ll inf = 3e15; // 定义一个非常大的值，作为无穷大

// 边的结构体，用于存储边的权重和类型
struct edge {
    ll w; // 边的权重
    bool t; // 该边的类型标记
};

int n, m, R, C; // n: 节点数量, m: 边的数量, R: 处理的边数(行), C: 处理的边数(列)
edge e[N << 1]; // 边的数组，存储边的信息，总大小为 2*N
ll ans; // 用于存储最终结果
ll d[N], low[N], ow[N], w[N]; // d: 存储节点深度值，low: 存储可访问的最小边值，ow: 用于后续计算，w: 存储权重
ll len, X[N], Y[N], cy; // 一些临时变量
ll e[N]; // 存储每个标记边对应的边数
bool ok[N], c[N], p[N], q[N]; // 状态标记数组

// DFS 函数，深度优先遍历
void dfs(int u, int f, int x) {
    low[u] = (e[u] ? d[u] : inf); // 初始化 low[u]
    w[u] = d[u]; // 为当前节点赋值

    // 将当前节点的深度值存入对应的哈希数组中
    for (int i = 1; i <= e[u]; ++i)
        h[x].eb(d[u]); // 存储当前深度

    // 遍历邻接节点
    for (auto [v, w] : g[u]) {
        if (v != f) { // 如果不是回边（父亲节点）
            d[v] = d[u] + w; // 更新深度
            dfs(v, u, x ? x : v); // 递归 DFS
            low[u] = min(low[u], low[v]); // 更新当前节点的低值
        }
    }
}

// 计算函数，给定节点，父节点，标记值，以及阈值
void calc(int u, int f, int t, int T) {
    ww[u] = (e[u] && d[u] > T ? d[u] : inf); // 更新权重
    ok[u] = (low[u] - d[u] <= T); // 检查状态
    ow[u] = (e[u] && d[u] > T - t ? d[u] : inf); // 更新边值
    bool tmp1, tmp2, tmp3; // 临时标记
    tmp3 = tmp1 = tmp2 = (g[u].size() == 1 ? 0 : 1); // 判断当前节点邻接关系

    for (auto [v, w] : g[u]) { // 遍历邻接节点
        if (v != f) {
            calc(v, u, t ? t : w, T); // 递归调用
            tmp1 &= ok[v]; // 更新状态
            tmp3 &= q[v]; // 更新状态
            tmp2 &= p[v]; // 更新状态
            ow[u] = min(ow[u], ow[v]); // 更新边值
            ww[u] = min(ww[u], ww[v]); // 更新权重值
        }
    }

    ok[u] |= tmp1; // 更新标记
    p[u] = tmp2 | (ow[u] - d[u] <= T); // 更新状态
    q[u] = tmp3 | (ww[u] - d[u] <= T); // 更新状态
}

// 检查函数，判断当前阶段是否能成功
bool chk(int t) {
    calc(1, 0, 0, t); // 执行计算，初始状态
    cy = 0; // 重置计数
    memset(X, 0, sizeof X); // 清空 X 数组

    // 检查节点
    for (auto [v, o] : g[1]) {
        if (!ok[v]) { // 如果该节点不可达
            Y[++cy] = d[v]; // 用深度存储
        } else if (p[v] && q[v]) { // 如果 p 和 q 都满足
            for (int x : h[v]) // 遍历 H 数组
                if (w[x] <= t)
                    ++X[x]; // 更新计数
        } else if (p[v] && !q[v]) { 
            int i = 0, l = h[v].size(); // 获取 h[v] 的大小

            // 统计满足条件的值
            while (i < l && w[h[v][i]] <= t)
                ++i;

            for (int j = 0; j < i - 1; ++j)
                ++X[h[v][j]]; // 更新计数
        } else if (!p[v]) { // 如果不满足 p
            for (int x : h[v])
                if (w[x] <= t - o)
                    ++X[x]; // 更新计数

            Y[++cy] = d[v]; // 记录深度
        }
    }

    if (!cy) // 如果没有更多节点
        return 1; // 成功返回1

    // 计算是否能够满足所有条件
    for (int i = 1, cnt = 0; i <= len; ++i) {
        if (w[i] + Y[cnt + 1] > t)
            return 0;

        cnt += X[i]; // 更新计数

        if (cnt >= cy)
            return 1; // 能满足条件
    }

    return 0; // 失败返回0
}

signed main() {
    ios::sync_with_stdio(0); // 开启高效输入输出
    cin.tie(0); // 绑定输入输出流
    cout.tie(0);
    cin >> n; // 读取节点数量

    // 读取图的边并存储
    for (int u, v, w, i = 1; i < n; ++i)
        cin >> u >> v >> w, g[u].eb(v, w), g[v].eb(u, w); // 双向边

    cin >> k; // 读取阈值

    // 读取节点并更新
    for (int i = 1; i <= k; ++i) {
        cin >> a[i];
        ++e[a[i]]; // 增加边的记录
    }

    // 如果 k 小于 g[1] 的边数（无法控制），结束输出 -1
    if (k < g[1].size())
        return cout << -1, 0;

    dfs(1, 0, 0); // 开始 DFS
    stable_sort(w + 1, w + n + 1); // 维护稳定排序
    len = unique(w + 1, w + n + 1) - w - 1; // 去重
    stable_sort(g[1].begin(), g[1].end(), [&](pair<int, int> u, pair<int, int> v) {
        return u.second > v.second; // 按权重降序排序
    });

    // 处理每一条边
    for (auto [i, o] : g[1]) {
        c[i] = 1; // 标记
        stable_sort(h[i].begin(), h[i].end()); // 排序

        // 更新每条边
        for (int j = 0; j < h[i].size(); ++j)
            h[i][j] = lower_bound(w + 1, w + len + 1, h[i][j]) - w; // 转换索引
    }

    // 二分查找处理
    for (int l = 0, r = inf, m; l <= r;) {
        m = l + r >> 1; // 计算中点

        if (chk(m)) // 检查条件
            ans = m, r = m - 1; // 更新答案
        else
            l = m + 1; // 移动左边界
    }
    cout << ans; // 输出结果
    return 0;
}
```
