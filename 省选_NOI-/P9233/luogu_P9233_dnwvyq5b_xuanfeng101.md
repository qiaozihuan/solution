## 前言
算是一道**树上启发式合并**模板题。
## 题解
首先**树上启发式合并**就起源于树上数颜色类问题，所以对启发式合并有所了解的人不难想到可以用此算法。

树上启发式合并本质上是一种对于**暴力的优化算法**。对于此题，我们考虑暴力维护所以子树的所有颜色，很显然时间复杂度为 $O(n ^ 2)$ 不能通过此题。而分析其中原因就是我们可能对于**子树中的深度较深的某些节点**最多会算 $O(n)$ 次，导致复杂度爆炸。如果我们能控制每个节点计算次数为 $O(\log n)$ 次，那么整体的复杂度就可以接受。

于是就诞生了一种基于**重链剖分**的算法，也就是先求出所有节点的重儿子。对于**重儿子的子树**的贡献我们最后算且保留，对于**轻儿子**的**子树贡献**我们先算并且不保留。当重儿子算完之后再遍历一遍，统计答案而**不记录贡献**。由于**重链剖分**的天然特征，轻儿子的节点个数**小于等于子树大小的一半**，所以每个包含该节点的根节点的子树大小是**指数型增长**，也就有了前面所说 $O(\log n)$ 的计算次数的性质。

解决了大体框架，我们考虑具体怎么计算。我们可以维护两个信息 $sum$ 和 $mx$ 表示**该子树中不同颜色的个数**和**出现次数最多颜色的节点个数**，那么当一个子树所有颜色个数相同时就必然有 $sz_u = sum \cdot mx$，那么每次判断即可。不过需要注意的是，每次**第一遍访问轻儿子回溯**时要清空 $sum$ 和 $mx$。
## 时间复杂度
$O (n \log n)$
## Code
```cpp
#include <bits/stdc++.h>
#define int long long
using namespace std;
const int N = 2e5 + 10;
int n, c[N];
int e[N], ne[N], h[N], idx;
int son[N], sz[N], cnt[N], flag;
int mx, sum, ans, w[N];

void add(int a, int b)
{
    e[idx] = b, ne[idx] = h[a], h[a] = idx ++ ;
}

void dfs1(int u)
{
    sz[u] = 1;
    for (int i = h[u]; i != -1; i = ne[i])
    {
        int j = e[i];
        dfs1(j);
        sz[u] += sz[j];
        if (sz[j] > sz[son[u]]) son[u] = j;
    }
}

void add_tree(int u, int son)
{
    if (!cnt[w[u]]) sum ++ ;
    mx = max(mx, ++ cnt[w[u]]);
    for (int i = h[u]; i != -1; i = ne[i])
    {
        int j = e[i];
        if (j == son) continue;
        add_tree(j, son);
    }
}

void del(int u)
{
    cnt[w[u]] -- ;
    for (int i = h[u]; i != -1; i = ne[i])
    {
        int j = e[i];
        del(j);
    }
}

void dfs2(int u, bool op)
{
    for (int i = h[u]; i != -1; i = ne[i])
    {
        int j = e[i];
        if (j == son[u]) continue;
        dfs2(j, 0);
    }
    if (son[u]) dfs2(son[u], 1);
    add_tree(u, son[u]);
    if (sum * mx == sz[u]) ans ++ ;
    if (op) return;
    del(u);
    sum = mx = 0;
}

signed main()
{
    ios::sync_with_stdio(0);
    cin.tie(0), cout.tie(0);
    memset(h, -1, sizeof h);
    cin >> n;;
    for (int i = 1; i <= n; i ++ )
    {
        int x;
        cin >> w[i] >> x;
        if (x) add(x, i);
    }
    dfs1(1);
    dfs2(1, 1);
    cout << ans;
    return 0;
}
```
