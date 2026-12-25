#### Update
- 2026/3/3 修改了在推导超级源点时的错误。

这道题我做了很久才 AC，主观题解感觉都不是很易懂，故来分享一下自己的理解。

#### [题目传送门](https://www.luogu.com.cn/problem/P12976)
## 思路

这道题主要其实就是一个**差分约束**。
我们考虑两个点 $(a, i)$ 和 $(b, i)$。则根据题意，我们会得到：

$$
\begin{cases}
l_{a, i} \le x_a + y_i \le r_{a, i} \\
l_{b, i} \le x_b + y_i \le r_{b, i}
\end{cases}
$$

将第二个式子整体乘以 $-1$，得：

$$
-r_{b, i} \le -x_b - y_i \le -l_{b, i}
$$

将得到的这个式子与原来的第一个式子相加，得：

$$
l_{a, i} - r_{b, i} \le x_a - x_b \le r_{a, i} - l_{b, i}
$$

依题意，这个式子对于每个 $i$ 都一定有效，所以我们可以将其写成：

$$
\max_{1 \le i \le n}\{l_{a, i} - r_{b, i}\} \le x_a - x_b \le \min_{1 \le i \le n}\{r_{a, i} - l_{b, i}\}
$$

我们先用前面的一半，也就是 $\max_{1 \le i \le n}\{l_{a, i} - r_{b, i}\} \le x_a - x_b$ 来观察。发现这个式子的形式与最长路差分约束中的 $dis_v - dis_u \le w$ 极为相似。于是我们直接暴力建一个 $n^2$ 级别的图即可。时间复杂度 $\mathcal O(n^3)$。（至于为什么非要用最长路，后面你就知道了）。
现在，直接对这个图进行最长路，我们就可以得到所有的 $x$。但是现在我们有两个问题。

- 如何保证所有的 $x \ge 0$？
- 如何保证字典序最小？

第一个问题的解决方案很简单，$x \ge 0$，意味着 $x - 0 \ge 0$。发现跟最长路 $v - u \ge w$ 很像，所以直接将 $0$ 作为超级源点向每个点建一条权值为 $0$ 的边即可。

第二个问题，我们仔细看看最长路的性质。如果模拟最长路的过程的话，我们会发现其实最开始 $dis$ 数组就是一个极小值，然后随着松弛，$dis$ 会不断变大。这就像先给一个理论字典序最小的序列，然后不断一点点调大直到满足条件。所以最后得出的序列一定满足字典序最小，这是最长路算法自带的性质。

说到这里，相信大家就理解为什么不能最短路了，因为最短路相当于从最大的字典序开始不断向下调整，最后得到的字典序是最大的，并不满足题目说的字典序最小。所以不能用最短路。

好，现在我们就明白了 $x$ 数组的求法，那 $y$ 数组怎么求？

我们直接回归到最初题目给的那个式子：

$$
l_{i, j} \le x_i + y_j \le r_{i, j}
$$

移项得：

$$
l_{i, j} - x_i \le y_j \le r_{i, j} - x_i
$$
为了让 $y_j$ 最小，我们应当取 $l_{i, j} - x_i$ 的最大值作为 $y_j$ 的值。这是可以直接暴力求出来的。因为 $x$ 的字典序已经最小，所以 $y$ 数组绝对是正数，否则我们可以通过将 $x$ 数组全体减一并让 $y$ 加一来把 $y$ 调成正数。这个操作并不会改变差分约束的情况，也满足题意，但是与 $x$ 的字典序最小矛盾，所以 $y$ 数组绝对是正数。

讲到这里，来整理一下代码步骤：

- 先按照我们的结论建图。
- 跑最长路。
- 求解 $x$ 与 $y$。

接下来，就是看代码的时间了。

## 代码

```cpp
#include <iostream>
#include <utility>
#include <cstring>
#include <vector>
#include <queue>
#define int long long
using namespace std;
int n, l[505][505], r[505][505], x[505], y[505];

struct Edge {
    int v, w;
};

vector <Edge> g[505]; //邻接表
int dis[505], in[505], cnt[505]; //SPFA 用

bool spfa() { //SPFA 板子，这里不写注释了，如果不懂可以去 P3385
    memset(dis, 0x3f, sizeof(dis));
    queue <int> q;
    dis[0] = 0;
    in[0] = 1;
    cnt[0] = 1;
    q.push(0);
    while (!q.empty()) {
        int u = q.front();
        q.pop();
        in[u] = 0;
        for (Edge nxt : g[u]) {
            int v = nxt.v;
            int w = nxt.w;
            if (dis[v] > dis[u] + w) {
                dis[v] = dis[u] + w;
                if (!in[v]) {
                    cnt[v]++;
                    if (cnt[v] > n) return 1;
                    in[v] = 1;
                    q.push(v);
                }
            }
        }
    }
    return 0;
}

signed main() {
    //输入
    cin >> n;
    for (int i = 1; i <= n; i++) {
        for (int j = 1; j <= n; j++) {
            cin >> l[i][j];
        }
    }
    for (int i = 1; i <= n; i++) {
        for (int j = 1; j <= n; j++) {
            cin >> r[i][j];
        }
    }
    //建图
    for (int u = 1; u <= n; u++) {
        for (int v = 1; v <= n; v++) {
            if (u == v) continue;
            int w = -0x3f3f3f3f3f3f3f3f; //赋值为一个极小值
            for (int i = 1; i <= n; i++) {
                w = max(w, l[v][i] - r[u][i]); //不停取 max
            }
            g[u].push_back({v, -w}); //这是一个求解最长路的技巧，通过将边权全部取反然后跑最短路，就能实现跟最长路一样的效果
            // cout << u << ' ' << v << ' ' << w << '\n';
        }
    }
    for (int i = 1; i <= n; i++) {
        g[0].push_back({i, 0}); //超级源点
    }
    //最长路（我存的负权所以下面其实就是正常最短路）
    bool sta = spfa();
    if (sta) { //如果存在正环，就无解（最短路就是负环，最长路就是正环）
        cout << -1;
        return 0;
    }
    for (int i = 1; i <= n; i++) x[i] = -dis[i]; //赋值，注意前面我们用的是取反的边权，现在要还原
    for (int i = 1; i <= n; i++) {
        for (int j = 1; j <= n; j++) {
            y[i] = max(y[i], l[j][i] - x[j]); //推 y[i]
        }
    }
    //输出
    for (int i = 1; i <= n; i++) cout << x[i] << ' ';
    cout << '\n';
    for (int i = 1; i <= n; i++) cout << y[i] << ' ';
    return 0;
}
```
谢谢大家的阅读！

## End
