发现此题居然只有一篇 KM 的题解，而且码风还如此神秘，必须再来写一篇。

---

### 题目分析

问题本质是二分图最小权完美匹配：左侧为所有人，右侧为所有房子，数量相等。将边权定义为人到房子的曼哈顿距离（即移动步数），目标是求一个总花费最小的匹配方案。

由于 KM 算法通常用于求解最大权匹配问题，我们可以通过将边权取相反数的方法，将最小权匹配问题转化为最大权匹配问题。具体来说，我们构建一个完全二分图，边权定义为曼哈顿距离的相反数。

$$
w(i,j) = -(|x_i - x_j| + |y_i - y_j|)
$$

其中 $i$ 表示人的编号，$j$ 表示房子的编号。然后我们使用 KM 算法求出该图的最大权完美匹配，最后将得到的总权值取绝对值，即为原问题的最小总花费。

#### 正确性证明

1. **转化正确性**：对于任意一个匹配 $M$，其原始总花费 $cost = \sum_{(i,j) \in M} (|x_i - x_j| + |y_i - y_j|)$。那么，在我们构建的新图中，其权值和为 $W = \sum_{(i,j) \in M} w(i,j) = -cost$。因此，**最小化 $cost$ 等价于最大化 $W$**。
2. **KM 算法正确性**：KM 算法基于“可行顶标”与“相等子图”的概念。算法通过不断调整顶标来扩大相等子图，直到找到一个完美匹配。根据理论，相等子图上的完美匹配就是原图的最大权完美匹配。在我们的问题中，由于人和房子的数量相等，且图是完全二分图，完美匹配一定存在，KM 算法可以保证找到该最大权匹配。

#### 算法步骤

1. 读入网格，记录所有人和房子的坐标。
2. 对每个人 $i$ 和每个房子 $j$，计算曼哈顿距离，令邻接矩阵 $a[i][j] = -(|x_i - x_j| + |y_i - y_j|)$。
3. 初始化 KM 算法所需的顶标。
   - 左部顶标 $lx[i]$ 初始化为对应行边权的最大值。
   - 右部顶标 $ly[j]$ 初始化为 $0$。
4. 对每个左部点进行增广。
   - 利用匈牙利算法思想寻找增广路。
   - 若找不到，则根据松弛量调整顶标，扩大相等子图，然后继续尝试增广，直至找到完备匹配。
5. 计算匹配结果的总权值（此时为负数），取其绝对值作为最小总花费输出。

### 代码实现

```cpp
#include <bits/stdc++.h>
#define pi pair<ll, ll>
#define fr first
#define sc second
using namespace std;
using ll = long long;

const int N = 100 + 10;

ll a[N][N];    // 边权矩阵（取负后的曼哈顿距离）
ll mz[N];      // 顶标调整时的松弛量
ll lj[N];      // 匹配数组，lj[v] = u 表示右部点 v 匹配到左部点 u
ll lx[N], ly[N]; // KM 算法的左、右部顶标
ll vx[N], vy[N]; // 增广时的访问标记

vector<pi> mn, h; // 存储人和房子的坐标

/*
 * 匈牙利算法增广函数
 * u 当前尝试匹配的左部点编号
 * n 右部点总数
 * return 是否成功找到增广路
 */
bool dfs(ll u, ll n) {
    vx[u] = 1;
    for (int v = 0; v < n; v++) {
        if (vy[v]) continue;
        ll o = lx[u] + ly[v] - a[u][v];
        if (o == 0) {          // 满足相等子图条件
            vy[v] = 1;
            if (lj[v] == -1 || dfs(lj[v], n)) {
                lj[v] = u;
                return true;
            }
        } else if (o > 0) {    // 不满足，记录最小松弛量
            mz[v] = min(mz[v], o);
        }
    }
    return false;
}

/*
 * Kuhn-Munkres 算法求二分图最大权完美匹配
 * n 左部点数量
 * m 右部点数量
 * return 最大权匹配的总权值
 */
ll km(ll n, ll m) {
    for (int i = 0; i < n; i++) {
        memset(mz, 0x3f, sizeof(mz));
        while (true) {
            memset(vx, 0, sizeof(vx));
            memset(vy, 0, sizeof(vy));
            if (dfs(i, m)) break; // 成功匹配当前点，退出循环

            ll o = 1e9;
            for (int j = 0; j < m; j++)
                if (!vy[j]) o = min(o, mz[j]);

            // 调整顶标
            for (int j = 0; j < n; j++)
                if (vx[j]) lx[j] -= o;
            for (int j = 0; j < m; j++) {
                if (vy[j]) ly[j] += o;
                else mz[j] -= o;
            }
        }
    }

    ll ans = 0;
    for (int i = 0; i < m; i++)
        if (~lj[i]) ans += a[lj[i]][i];
    return ans;
}

/*
 * 处理单个测试用例
 */
void solve(ll n, ll m) {
    mn.clear();
    h.clear();

    // 读入地图，记录人和房子的坐标
    for (int i = 1; i <= n; i++) {
        for (int j = 1; j <= m; j++) {
            char c;
            cin >> c;
            if (c == 'm') mn.push_back({i, j});
            if (c == 'H') h.push_back({i, j});
        }
    }

    ll mc = mn.size(); // 人数
    ll hc = h.size();  // 房子数

    // 构建边权矩阵（取负值，将最小权匹配转为最大权匹配）
    for (int i = 0; i < mc; i++)
        for (int j = 0; j < hc; j++)
            a[i][j] = -(abs(mn[i].fr - h[j].fr) + abs(mn[i].sc - h[j].sc));

    // 初始化顶标与匹配数组
    memset(lx, 0, sizeof(lx));
    memset(ly, 0, sizeof(ly));
    memset(lj, -1, sizeof(lj));

    for (int i = 0; i < mc; i++)
        for (int j = 0; j < hc; j++)
            lx[i] = max(lx[i], a[i][j]);

    // 输出最小总花费（取负值还原）
    cout << -km(mc, hc) << "\n";
}

int main() {
    ll n, m;
    while (cin >> n >> m && n && m) {
        solve(n, m);
    }
    return 0;
}
```
