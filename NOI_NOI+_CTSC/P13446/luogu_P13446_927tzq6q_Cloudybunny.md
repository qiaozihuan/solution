# P13446 [GCJ 2009 #3] Football Team 题解

[题目链接](https://www.luogu.com.cn/problem/P13446)

打模拟赛被此题单杀了，刚开始还以为是水蓝呢/fn。主要是考场上想到了性质一，感觉稳了，结果T了……感觉映象挺深刻的，来写篇题解纪念一下。

~~不要脸的安利一下[我的博客](https://www.cnblogs.com/Cloudybunny)。~~

## I. 题意

有 $N$ 名球员，每人位置为 $(x,y)$，其中 $y$ 表示排号，$x$ 表示该排内的横坐标，所有 $x$ 互不相同。
若存在两名球员 $(x_1,y_1)$ 和 $(x_2,y_2)$，满足 $x_1 < x_2$，且 $y_1-1 \le y_2 \le y_1+1$，并且不存在 $x_3$ 使得在 $(x_3,y_2)$ 有球员且 $x_1 < x_3 < x_2$，则这两名球员颜色必须不同。

## II. 大致方向

直接做肯定是不好做的，既然这么多约束，尝试往图论方面想，就是把每个球员看成顶点，在两个颜色不同的球员之间连一条边，约束转化成无向图的染色问题，问题就转化为求这个无向图的最小染色数。

## III. 重要性质 1

按 $x$ 从大到小处理球员，每个点最多有 $3$ 个已处理的邻点，因此总可以从 $4$ 种颜色中选一种，**所以答案 $\le 4$**。

- 若无边（所有球员的颜色没有限制，可以一样），答案为 $1$。
- 若图是二分图，即可以黑白染色，答案为 $2$。
- 否则至少需要 $3$ 色或 $4$ 色。

我赛时就是发现这个性质，判断 $3$ 色和 $4$ 色时用的是 dfs 贪心染色求答案。

:::info[赛时代码]

```cpp

/*
author: Nimbunny
powered by c++14
*/

#include <bits/stdc++.h>
#define endl '\n'
#define pi pair<int, int>
// #define int long long
// #pragma GCC optimize(2)

using namespace std;
bool Mbe;
const double eps = 1e-6;
const int inf = 0x3f3f3f3f;
const int mod = 1e9 + 7;
const int N = 1e3 + 10;
int n, id[N], a[N];
vector<int> v[40];
int col[N];

int pre[N], k;
struct node {
    int to, next;
} e[N << 2];

inline void add(int u, int v) {
    e[++k] = {v, pre[u]};
    pre[u] = k;
    return;
}

inline void init() {
    memset(pre, 0, sizeof pre);
    k = 0;
    for (int i = 1; i <= 30; i++) v[i].clear();
    memset(col, 0, sizeof col);
    return;
}

vector<int> order;

bool dfs(int idx) {
    if (idx == n) return true;
    int u = order[idx];
    bool used[5] = {false};
    for (int i = pre[u]; i; i = e[i].next) {
        int v = e[i].to;
        if (col[v]) used[col[v]] = true;
    }
    for (int c = 1; c <= 3; c++) {
        if (!used[c]) {
            col[u] = c;
            if (dfs(idx + 1)) return true;
            col[u] = 0;
        }
    }
    return false;
}

inline int solve() {
    init();
    cin >> n;
    for (int i = 1, x, y; i <= n; i++) {
        cin >> x >> y;
        v[y].push_back(x);
        id[x] = i;
        a[i] = x;
    }
    for (int i = 1; i <= 30; i++) sort(v[i].begin(), v[i].end());

    for (int i = 1; i <= 30; i++) {
        for (int x : v[i]) {
            int u = id[x];
            if (i != 1) {
                auto pos = upper_bound(v[i - 1].begin(), v[i - 1].end(), x);
                if (pos != v[i - 1].end()) add(u, id[*pos]);
            }
            {
                auto pos = upper_bound(v[i].begin(), v[i].end(), x);
                if (pos != v[i].end()) add(u, id[*pos]);
            }
            if (i != 30) {
                auto pos = upper_bound(v[i + 1].begin(), v[i + 1].end(), x);
                if (pos != v[i + 1].end()) add(u, id[*pos]);
            }
        }
    }

    if (k == 0) return 1;

    vector<int> adj[N];
    for (int u = 1; u <= n; u++) {
        for (int i = pre[u]; i; i = e[i].next) {
            int v = e[i].to;
            adj[u].push_back(v);
            adj[v].push_back(u);
        }
    }
    int f[N];
    memset(f, 0xff, sizeof f);
    bool flag = true;
    for (int i = 1; i <= n; i++) {
        if (f[i] != -1) continue;
        queue<int> q;
        q.push(i);
        f[i] = 0;
        while (!q.empty() && flag) {
            int u = q.front();
            q.pop();
            for (int v : adj[u]) {
                if (f[v] == -1) {
                    f[v] = f[u] ^ 1;
                    q.push(v);
                } else if (f[v] == f[u]) {
                    flag = false;
                    break;
                }
            }
        }
    }
    if (flag) return 2;

    order.clear();
    for (int i = 1; i <= n; i++) order.push_back(i);
    sort(order.begin(), order.end(), [&](int u, int v) { return a[u] > a[v]; });

    if (dfs(0)) return 3;
    return 4;
}

signed main() {
    // freopen("jersey.in", "r", stdin);
    // freopen("jersey.out", "w", stdout);
    cin.tie(nullptr)->sync_with_stdio(false);
    int _;
    cin >> _;
    for (int tc = 1; tc <= _; tc++) cout << "Case #" << tc << ": " << solve() << endl;
    return 0;
}
```
:::

然后 TLE 了。

### 3. 重要性质 2

我们可以尝试找找答案为 $3$ 的图的特点。

对于某个数据（我们模拟赛的样例）：
```text
1
6
12 3
4 2
2 2
5 1
3 1
7 2
```
将颜色必须不同的球员连线：
![](https://cdn.luogu.com.cn/upload/image_hosting/0czjwoea.webp)

更直观的图：
![](https://cdn.luogu.com.cn/upload/image_hosting/yn50aqfs.webp)

假设我们可以用 $3$ 种颜色来完成染色：将 $2$ 号点染成颜色 $1$，将 $1$ 号点染成颜色 $2$，则 $3$ 号点必须染成颜色 $3$，$5$ 号点必须染成颜色 $2$，$4$ 号点必须染成颜色 $3$，$6$ 号点必须染成颜色 $2$。但因为 $6$ 号点与 $1$ 号点相邻且颜色相同，所以假设矛盾。这样一来我们就要用 $4$ 种颜色进行染色。

一般的，若有**一个内部点**的度数为奇数（即有一个奇环环绕该点），则染色数为 $4$；否则可以用 $3$ 种颜色来染色。

考虑对于一个**内部点**，有哪些其他点与之连边。如下图：
![](https://cdn.luogu.com.cn/upload/image_hosting/4azv3dj0.webp)

图片说明：橙点是我们现在的内部点，$4$ 个黄点是必须要有的点，绿点是可有可无的，可能会有多个，但只会出现在粉色区域。

:::info[什么是内部点]
对于一个点，若其有 $4$ 个完整的黄色点，则为内部点。只有内部点外围才会有环。
如图：
![](https://cdn.luogu.com.cn/upload/image_hosting/q5lc6r5p.webp)

黄点之间会连线，橙点与黄点之间会连线，黄点之间会构成一个环，围绕橙点。若有隐藏点，其中两个黄点会与其相连，仍然构成一个环。若缺少一个黄点，则不能构成一个环，就一定能用 $3$ 种颜色来染色。
:::

若我们设定绿点为隐藏点，同行左边最靠近橙点的黄点为 $L$，其横坐标为 $x_L$，则隐藏点的数量 $k$ 为粉色区间点的数量，即 $\{(x', y-1) \mid x_L < x' < x_X\}$ 和 $\{(x', y+1) \mid x_L < x' < x_X\}$ 两个集合的元素数量。

则内部点的度数为隐藏点的数量和黄点的数量的总和，即 $k + 4$。因为 $k+4$ 与 $k$ 同奇偶，所以只需判断 $k$ 奇偶性即可。

单组总时间复杂度为 $\mathcal{O}(n \log n)$，空间复杂度为 $\mathcal{O}(n)$。

## V. 代码

写代码的时候注意别将横坐标和编号混淆，我在赛场上调了好久才发现……

```cpp
/*
author: Nimbunny
powered by c++14
*/

#include <bits/stdc++.h>
#define endl '\n'
#define pi pair<int, int>
// #define int long long
// #pragma GCC optimize(2)

using namespace std;
bool Mbe;
const double eps = 1e-6;
const int inf = 0x3f3f3f3f;
const int mod = 1e9 + 7;
const int N = 1e3 + 10;
int n, id[N], a[N], ay[N];
vector<int> v[40];
int col[N];
bool vis[N];
bool F;

int pre[N], k;
struct node {
    int to, next;
} e[N << 2];

inline void add(int u, int v) {
    e[++k] = {v, pre[u]};
    pre[u] = k;
    return;
}

inline void init() {
    memset(pre, 0, sizeof pre);
    k = 0;
    for (int i = 1; i <= 30; i++) v[i].clear();
    memset(col, 0, sizeof col);
    memset(vis, false, sizeof vis);
    return;
}

inline int solve() {
    init();
    cin >> n;
    for (int i = 1, x, y; i <= n; i++) {
        cin >> x >> y;
        v[y].push_back(x);
        id[x] = i;
        a[i] = x;
        ay[i] = y;
    }
    for (int i = 1; i <= 30; i++) sort(v[i].begin(), v[i].end());

    for (int i = 1; i <= 30; i++) {
        for (int x : v[i]) {
            int u = id[x];
            if (i != 1) {
                auto pos = upper_bound(v[i - 1].begin(), v[i - 1].end(), x);
                if (pos != v[i - 1].end()) add(u, id[*pos]);
            }
            {
                auto pos = upper_bound(v[i].begin(), v[i].end(), x);
                if (pos != v[i].end()) add(u, id[*pos]);
            }
            if (i != 30) {
                auto pos = upper_bound(v[i + 1].begin(), v[i + 1].end(), x);
                if (pos != v[i + 1].end()) add(u, id[*pos]);
            }
        }
    }

    if (k == 0) return 1;

    vector<int> adj[N];
    for (int u = 1; u <= n; u++) {
        for (int i = pre[u]; i; i = e[i].next) {
            int to = e[i].to;
            adj[u].push_back(to);
            adj[to].push_back(u);
        }
    }
    int f[N];
    memset(f, 0xff, sizeof f);
    bool flag = true;
    for (int i = 1; i <= n; i++) {
        if (f[i] != -1) continue;
        queue<int> q;
        q.push(i);
        f[i] = 0;
        while (!q.empty() && flag) {
            int u = q.front();
            q.pop();
            for (int to : adj[u]) {
                if (f[to] == -1) {
                    f[to] = f[u] ^ 1;
                    q.push(to);
                } else if (f[to] == f[u]) {
                    flag = false;
                    break;
                }
            }
        }
    }
    if (flag) return 2;

    for (int u = 1; u <= n; u++) {
        int x = a[u], y = ay[u];
        
        auto itL = lower_bound(v[y].begin(), v[y].end(), x);
        if (itL == v[y].begin()) continue;
        int Lx = *(--itL);
        
        auto itR = upper_bound(v[y].begin(), v[y].end(), x);
        if (itR == v[y].end()) continue;
        
        if (y - 1 < 1) continue;
        auto itU = upper_bound(v[y - 1].begin(), v[y - 1].end(), x);
        if (itU == v[y - 1].end()) continue;
        
        if (y + 1 > 30) continue;
        auto itD = upper_bound(v[y + 1].begin(), v[y + 1].end(), x);
        if (itD == v[y + 1].end()) continue;
        
        int kcnt = 0;
        kcnt += lower_bound(v[y - 1].begin(), v[y - 1].end(), x) -
                upper_bound(v[y - 1].begin(), v[y - 1].end(), Lx);
        kcnt += lower_bound(v[y + 1].begin(), v[y + 1].end(), x) -
                upper_bound(v[y + 1].begin(), v[y + 1].end(), Lx);
        if (kcnt & 1) return 4;
    }
    return 3;
}

signed main() {
    // freopen("jersey.in", "r", stdin);
    // freopen("jersey.out", "w", stdout);
    cin.tie(nullptr)->sync_with_stdio(false);
    int _;
    cin >> _;
    for (int tc = 1; tc <= _; tc++) cout << "Case #" << tc << ": " << solve() << endl;
    return 0;
}
```
