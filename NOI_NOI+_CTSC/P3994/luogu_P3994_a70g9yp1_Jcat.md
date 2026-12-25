:::epigraph[——Jcat]
2026/8/14
:::

## 题意

本题要求在一棵 $n - 1$ 条带权边的树上，求出除根节点外每个点到根节点的最小乘车费用。两点间的费用公式为：

$$
\text{cost}(i, j) = P_i \times D + Q_i,
$$

其中 $j$ 是 $i$ 的祖先，$D$ 为 $i$ 到 $j$ 的距离，且 $P_i$ 随深度单调递增。

## 思考

因为 $j$ 必为 $i$ 的祖先，所以上式可改写为：

$$
\text{cost}(i, j) = P_i \times (\text{dep}_i - \text{dep}_j) + Q_i,
$$

其中 $\text{dep}_i$ 表示根节点到 $i$ 节点的距离（非费用）。

由此可自然得出动态规划的状态与转移。设 $f_i$ 为从 $i$ 号城市出发到首都（根节点）的最小费用，则

$$
f_i = \min_{j \in \text{anc}(i)} \{ f_j + \text{cost}(i, j) \}.
$$

将 $\text{cost}(i, j)$ 代入并展开：

$$
f_i = \min_{j \in \text{anc}(i)} \{ f_j + P_i \times \text{dep}_i - P_i \times \text{dep}_j + Q_i \}.
$$

由于 $P_i \times \text{dep}_i + Q_i$ 与 $j$ 无关，可提取到最小值外：

$$
f_i = \min_{j \in \text{anc}(i)} \{ f_j - P_i \times \text{dep}_j \} + P_i \times \text{dep}_i + Q_i.
$$

因此只需最小化 $f_j - P_i \times \text{dep}_j$。

设

$$
A = \min_{j \in \text{anc}(i)} \{ f_j - P_i \times \text{dep}_j \}.
$$

若 $j$ 为最优决策点，则

$$
f_j - P_i \times \text{dep}_j = A \iff f_j = P_i \times \text{dep}_j + A.
$$

这是 $y = kx + b$ 的形式，其中横坐标 $x = \text{dep}_j$ 单调递增，因此可自然想到斜率优化。

但需注意：树上不同子树的 $P_i$ 不具单调性，因此不能直接使用单调队列的头弹出操作。暴力删除与添加会导致最坏 $O(n^2)$ 的复杂度。

不过我们只需维护从根到当前节点路径上的凸包。因此可以在 DFS 过程中，通过二分查找最优决策点，并在回溯时恢复单调队列的状态，时间复杂度为 $O(n \log n)$。

## 实现

本题的斜率优化式子形式简洁，每一项均为单项式，难度主要集中于二分的实现。

```cpp line-numbers
#include <bits/stdc++.h>
using namespace std;
const int N = 1e6 + 10;

int n;
int fa[N], s[N], p[N], Q[N];
vector <pair <int, int>> g[N];

int dep[N];
void Dep(int u){
    for(auto i : g[u]){
        dep[i.first] = dep[u] + i.second;
        Dep(i.first);
    }
}

long long f[N];
inline double x(int i){return dep[i];}
inline double y(int i){return f[i];}
inline double k(int i){return p[i];}
inline double slope(int i, int j){return (y(i) - y(j)) / (x(i) - x(j));}
inline long long cost(int i, int j){return p[i] * (dep[i] - dep[j]) + Q[i];}
int head = 1, tail = 1, q[N];

void dfs(int u){
    int ch = head, ct = tail;
    // 二分查找最优决策点
    int l = head, r = tail - 1, ans = -1;
    while(l <= r){
        int mid = (l + r) >> 1;
        if(slope(q[mid], q[mid + 1]) > k(u)){
            r = mid - 1;
            ans = mid;
        }
        else{
            l = mid + 1;
        }
    }
    if(ans != -1) head = ans;
    else head = tail;

    f[u] = f[q[head]] + cost(u, q[head]);

    // 二分查找插入位置并维护凸性
    l = head + 1, r = tail, ans = -1;
    while(l <= r){
        int mid = (l + r) >> 1;
        if(slope(q[mid - 1], u) > slope(q[mid - 1], q[mid])){
            l = mid + 1;
            ans = mid;
        }
        else{
            r = mid - 1;
        }
    }
    if(ans != -1) tail = ans;
    else tail = head;

    int cq = q[++ tail];
    q[tail] = u;

    for(auto i : g[u]){
        dfs(i.first);
    }

    // 回溯恢复状态
    head = ch;
    q[tail] = cq;
    tail = ct;
}

signed main(){
    cin.tie(0)->sync_with_stdio(0);
    cin >> n;
    for(int i = 2; i <= n; i ++){
        cin >> fa[i] >> s[i] >> p[i] >> Q[i];
        g[fa[i]].push_back({i, s[i]});
    }
    Dep(1);
    head = tail = 1;
    q[head] = 1;
    dfs(1);
    for(int i = 2; i <= n; i ++){
        cout << f[i] << '\n';
    }
    return 0;
}
```

## 探究

若题目中 $P_i$ 不随深度递增，则上述斜率优化的单调性不再成立。但式子仍保持 $y = kx + b$ 的形式。

此时可将每个祖先 $j$ 视为一条关于自变量 $x$（即斜率 $P_i$）的直线：

$$
y = (-\text{dep}_j) \cdot x + f_j.
$$

我们需要在给定 $x = P_i$ 处，查询所有祖先直线对应的纵坐标最小值。该问题可用李超线段树解决，同样需在 DFS 回溯时撤销插入操作。

由于传统李超线段树不易直接删除直线，可采用可撤销李超线段树（通过栈记录每次修改的节点历史版本进行回退），或使用线段树分治离线处理。

因 $0 \le P_i \le 2^{31}$，需将 $P_i$ 离散化至 $[1, n]$ 后再处理。限于篇幅，具体实现留给读者自行完成。



## 后记
::::info[AI使用说明]{open}
本题解在写作完成后使用 DeepSeek 进行了符号、公式的规范。
::::
