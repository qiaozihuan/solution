# [P11237 [KTSC 2024 R1] 警察与小偷 - 洛谷](https://www.luogu.com.cn/problem/P11237)

### 题目描述：

给定一棵 $n$ 个点的树，边有边权，$q$ 次询问，每次询问 $x,y,v_1,v_2$ 表示警察初始在 $x$ 点，最大移动速度为 $v_1$，小偷在 $y$ 点，最大移动速度为 $v_2$。

警察希望尽快抓住小偷，小偷反之。对于每次询问，求出警察抓住小偷的时间（分数形式）。可以证明结果唯一。

$n\le 10^5,q\le 10^5,x,y,v_1,v_2\le 10^6$。

## 题解：

首先分析一下小偷会怎么样移动。由于一条路走到头就不能够再走了，所以往远离警察的方向走不一定是最优的，小偷完全可能先往警察那边走一点，然后走一条更长的路径。

接下来需要抽象一下模型。

假设小偷在红色的点，警察在黑色的点。首先求出小偷能一直往警察方向走能到的最大位置 $p$。

![](https://cdn.luogu.com.cn/upload/image_hosting/gpg9gmqe.webp)

红色是小偷的路径，黑色是警察的路径。

那么在上幅图中，小偷可能的路径就是在 $4,3,2$ 中选一个节点，然后一直往下走到最深的叶子节点（需要排除警察方向的叶子节点）。

事实上，这种策略是通用且正确的。

下面分析这种策略上路径上的点的贡献：

设 $p$ 表示红色路径上的一个点，记这个点到**排除警察方向**的叶子节点的最大距离为 $maxd$，$d_2$ 表示 $p$ 到 $y$ 的距离，$d_1$ 表示 $p$ 到 $x$ 的距离。则这个点的贡献为：

- $v_2<v_1$：

  $$
  \min\left(\frac{maxd+d_1}{v_1},\frac{d_1-d_2}{v_1-v_2}\right)
  $$

- $v_2\ge v_1$：

  $$
  \frac{maxd+d_2}{v_2}
  $$

所以本题的关键，就是快速求出该条路径上所有点贡献的最大值。

目前待解决的问题很多，挨个处理：

#### 找到临界点 $p$：

仍然记 $p$ 到 $x$ 的距离为 $d_1$，$p$ 到 $y$ 的距离为 $d_2$。

本质上就是要找到距离 $x$ 最近的点满足：

$$
\frac{d_2}{v_2}<\frac{d_1}{v_1}
$$

当 $p$ 离 $x$ 越来越近的时候，$d_2$ 增加，$d_1$ 减少。可以二分。

由于树上编号不连续，使用树链剖分 + 二分解决。具体来说，就是用树链剖分将链划分为 $dfn$ 序连续的若干段区间，然后依次检查每个区间的边界是否满足条件。如果满足，则继续下一区间；否则在本段区间内二分。

时间复杂度仍为 $O(\log n)$。

#### 解决 $v_2<v_1$ 的情况：

考虑 $p$ 逐渐靠近 $x$ 的过程。分析一下两个式子的单调性，首先显然有：

$$
\frac{d_1-d_2}{v_1-v_2}
$$

单调递减。

然后我们分析一下第一个式子的单调性，$maxd$ 单增，$d_1$ 单减，感觉并没有明显的单调性。

但实际上，假设沿着路径向警察方向移动距离 $\Delta$，那么原先的最优逃跑路径依然可以选择：先沿当前路径向警察方向移动 $\Delta$，再接上原来的逃跑路径。因此新的 $maxd$ 至少增加 $\Delta$。

所以这个式子单调不降。从画图和直觉上来理解都可以。

那么两个取 $\min$ 的式子，一个单减，一个单增。交点处肯定最优，可以二分找到临界点，然后处理临界点两端的位置即可找到这个式子的最大值。

![](https://cdn.luogu.com.cn/upload/image_hosting/njivc4ta.webp)

具体和前面一样，也是树链剖分 + 二分，时间复杂度为 $O(\log n)$。

#### 解决 $v_2\ge v_1$ 的情况：

由于 $maxd+d_2$ 单增，直接找到临界点 $p$ 对应的值就行了。

#### 解决 $maxd$：

上文中 $maxd$ 的定义是这个点到**排除警察方向**的叶子节点的最大距离。但有一个严重问题就存在于排除两个字中。

**如何排除？**

比如下面的一种情况：

![](https://cdn.luogu.com.cn/upload/image_hosting/67kq8hvh.webp)

点 $8$ 需要排除点 $11$ 方向的叶子节点的贡献。

如 $8$ 在这种情形下的最深叶子节点应该是 $10$ 而不是 $14$。

为解决这个问题有两种做法：

##### $O(\log n)$ 正解：

考虑 $x$ 是 $y$ 祖先的情况，此时没有下降段，不用**排除警察方向**。

所以进行换根。

把一个询问挂到点 $x$ 上（即警察所在节点上），当根换到 $x$ 上时，处理所有与 $x$ 有关的询问。

由于只需要维护 $maxd$，所以换根是容易的，每个点开一个 `multiset` 存一下各个子节点方向的 $maxd$。

换根时：（伪代码如下，实际需小心处理边界）

```cpp
void move_rt(int x,int y,int w){//根从 x 换到 y
    son_d[x].erase(son_d[x].find(maxd[y]+w));
    maxd[x]=*son_d[x].rbegin();
    son_d[y].insert(maxd[x]+w);
    maxd[y]=*son_d[y].rbegin();
}

```
$O(\log^2 n)$ 省力写法：
二分到一个点时，需要排除掉警察方向的子节点的贡献，可以再用一次倍增求到这个子节点。

还是用 multiset 维护就行，不需要换根，实现应该更加简单。

### 代码：

```cpp

#include <bits/stdc++.h>
#include <vector>
#include <array>
using namespace std;

typedef long long ll;
const int N = 1e5 + 10;

int n, q;

struct Edge {
    int to, w;
};

vector<Edge> G[N];

// ==================== 树上预处理 ====================

int h_son[N], sz[N];
int depth[N], fa[N];
ll dis[N];

// 重链剖分
int dfn[N], total;
int link_tp[N];
int sa[N];

// maxd[x]：以当前根为根时，x 到其子树内最远叶子的距离
// son_d[x]：各个儿子方向的最大距离
ll maxd[N];
multiset<ll> son_d[N];

// 初始以 1 为根，计算子树大小、重儿子、深度、距离及 maxd
void init_h_son(int x, int last) {
    sz[x] = 1;
    fa[x] = last;
    depth[x] = depth[last] + 1;

    for (auto e : G[x]) {
        int to = e.to, w = e.w;
        if (to == last) continue;

        dis[to] = dis[x] + w;
        init_h_son(to, x);

        son_d[x].insert(maxd[to] + w);
        maxd[x] = max(maxd[x], maxd[to] + w);

        sz[x] += sz[to];
        if (sz[to] > sz[h_son[x]]) {
            h_son[x] = to;
        }
    }
}

// 按照重链剖分计算 dfn
void init_dfn(int x, int last, int lk_tp) {
    dfn[x] = ++total;
    link_tp[x] = lk_tp;
    sa[total] = x;

    if (h_son[x]) {
        init_dfn(h_son[x], x, lk_tp);
    }

    for (auto e : G[x]) {
        int to = e.to;
        if (to == last || to == h_son[x]) continue;

        init_dfn(to, x, to);
    }
}

// 树链剖分求 LCA
int lca(int a, int b) {
    if (depth[a] < depth[b]) swap(a, b);

    while (link_tp[a] != link_tp[b]) {
        if (depth[link_tp[a]] < depth[link_tp[b]]) {
            swap(a, b);
        }
        a = fa[link_tp[a]];
    }

    return depth[a] < depth[b] ? a : b;
}

// 树上距离
ll get_len(int a, int b) {
    int tp = lca(a, b);
    return dis[a] + dis[b] - 2 * dis[tp];
}

// 比较 a / b < c / d，使用 __int128 防止乘法溢出
bool cmp(ll a, ll b, ll c, ll d) {
    return (__int128)a * d < (__int128)c * b;
}

// 查询点 x 的最大儿子方向贡献
ll get_max(int x) {
    if (son_d[x].empty()) return 0;
    return *son_d[x].rbegin();
}

// ==================== 换根维护 ====================

// 将根从 x 换到 y，边权为 w
void move_rt(int x, int y, int w) {
    // 删除原来 y 方向对 x 的贡献
    auto it = son_d[x].find(maxd[y] + w);
    if (it != son_d[x].end()) {
        son_d[x].erase(it);
    }

    // 更新 x 的最大儿子方向贡献
    maxd[x] = get_max(x);

    // 此时 x 成为 y 的儿子，将 x 方向加入 y
    son_d[y].insert(maxd[x] + w);
    maxd[y] = get_max(y);
}

// ==================== 询问及答案 ====================

struct Query {
    int t, v1, v2, id;
};

vector<Query> ques[N];

pair<ll, ll> ans[N];

// ==================== 链上计算 ====================

// 处理 s -> lca 方向上的一个重链区间
// now：当前链段的底端
// lk_tp：当前链段的顶端
// v1、v2：内部使用的速度（小偷速度、警察速度）
// len：s 到 t 的距离
// s：小偷的起点
//
// 返回值表示是否可以继续处理后续链段
bool sol(int now, int lk_tp, int v1, int v2,
         ll len, pair<ll, ll> &res, int s) {

    // 首先二分临界点：
    // 找到从链顶向链底第一个满足
    // d1 / v1 < d2 / v2 的点
    int l = dfn[lk_tp], r = dfn[now];
    int mid, lim = now;
    bool found = false;

    while (l <= r) {
        mid = (l + r) >> 1;

        int p = sa[mid];
        ll d1 = dis[s] - dis[p];
        ll d2 = len - d1;

        if (cmp(d1, v1, d2, v2)) {
            r = mid - 1;
            lim = p;
            found = true;
        } else {
            l = mid + 1;
        }
    }

    if (v1 < v2) {
        // 二分两个贡献函数的交界位置
        int l = dfn[lim], r = dfn[now];
        int mid;
        int dfn_pos = -1;

        while (l <= r) {
            mid = (l + r) >> 1;

            int p = sa[mid];
            ll d1 = dis[s] - dis[p];
            ll d2 = len - d1;

            ll a = len - 2 * d1;
            ll b = v2 - v1;
            ll md = get_max(p);

            if (cmp(md + d2, v2, a, b)) {
                // 当前点取 maxd + d2 这一项
                if (cmp(res.first, res.second, md + d2, v2)) {
                    res.first = md + d2;
                    res.second = v2;
                }

                r = mid - 1;
                dfn_pos = mid;
            } else {
                // 当前点取另一项
                if (cmp(res.first, res.second, a, b)) {
                    res.first = a;
                    res.second = b;
                }

                l = mid + 1;
            }
        }

        // 当前链段的临界位置必须覆盖到 lim
        if (dfn_pos == -1 || sa[dfn_pos] != lim) {
            return 0;
        }
    } else {
        // v1 >= v2 时，贡献函数单调
        // 只需要检查临界点
        if (found) {
            int p = lim;

            ll d1 = dis[s] - dis[p];
            ll d2 = len - d1;
            ll md = get_max(p);

            if (cmp(res.first, res.second, md + d2, v2)) {
                res.first = md + d2;
                res.second = v2;
            }
        }
    }

    // 临界点没有到达当前链段顶端，后续链段不再需要处理
    if (lim != lk_tp) {
        return 0;
    }

    return 1;
}

// 处理 lca -> t 方向上的一个重链区间
// now：当前链段的底端
// lk_tp：当前链段的顶端
// t：警察的起点
//
// 与 sol 的区别在于路径方向相反，二分方向及边界处理也不同
bool sol_down(int now, int lk_tp, int v1, int v2,
              ll len, pair<ll, ll> &res, int t) {

    // 二分临界点：
    // 找到从链顶向链底最后一个满足
    // d1 / v1 < d2 / v2 的点
    int l = dfn[lk_tp], r = dfn[now];
    int mid, lim = lk_tp;
    bool found = false;

    while (l <= r) {
        mid = (l + r) >> 1;

        int p = sa[mid];
        ll d2 = dis[t] - dis[p];
        ll d1 = len - d2;

        if (cmp(d1, v1, d2, v2)) {
            l = mid + 1;
            lim = p;
            found = true;
        } else {
            r = mid - 1;
        }
    }

    if (v1 < v2) {
        // 二分两个贡献函数的交界位置
        int l = dfn[lk_tp], r = dfn[now];
        int mid;
        int dfn_pos = dfn[lk_tp] - 1;

        while (l <= r) {
            mid = (l + r) >> 1;

            int p = sa[mid];
            ll d2 = dis[t] - dis[p];
            ll d1 = len - d2;

            ll a = len - 2 * d1;
            ll b = v2 - v1;
            ll md = get_max(p);

            if (cmp(md + d2, v2, a, b)) {
                dfn_pos = mid;
                l = mid + 1;
            } else {
                r = mid - 1;
            }
        }

        // 检查交界位置左侧的贡献
        if (dfn_pos >= dfn[lk_tp]) {
            int p = sa[dfn_pos];

            ll d2 = dis[t] - dis[p];
            ll md = get_max(p);

            if (cmp(res.first, res.second, md + d2, v2)) {
                res.first = md + d2;
                res.second = v2;
            }
        }

        // 检查交界位置右侧的贡献
        if (dfn_pos < dfn[now]) {
            int p = sa[dfn_pos + 1];

            ll d2 = dis[t] - dis[p];
            ll d1 = len - d2;

            ll a = len - 2 * d1;
            ll b = v2 - v1;

            if (cmp(res.first, res.second, a, b)) {
                res.first = a;
                res.second = b;
            }
        }
    } else {
        // v1 >= v2 时，贡献函数单调
        if (found) {
            int p = lim;

            ll d2 = dis[t] - dis[p];
            ll md = get_max(p);

            if (cmp(res.first, res.second, md + d2, v2)) {
                res.first = md + d2;
                res.second = v2;
            }
        }
    }

    // 临界点没有到达当前链段底端，后续链段不再需要处理
    if (lim != now) {
        return 0;
    }

    return 1;
}

// ==================== 路径整体计算 ====================

// 计算小偷从 s 出发、警察从 t 出发时的答案
pair<ll, ll> calc(int s, int t, int v1, int v2) {
    int tp = lca(s, t);
    ll len = get_len(s, t);

    pair<ll, ll> res = {0, 1};

    // 第一部分：s -> lca
    // 从小偷一侧向 LCA 处理
    int now = s;

    while (depth[link_tp[now]] > depth[tp]) {
        int lk_tp = link_tp[now];

        if (!sol(now, lk_tp, v1, v2, len, res, s)) {
            return res;
        }

        now = fa[link_tp[now]];
    }

    // 处理最后一段到 LCA 的路径
    if (!sol(now, tp, v1, v2, len, res, s)) {
        return res;
    }

    // 第二部分：lca -> t
    // 先从 t 向上收集重链区间
    vector<pair<int, int>> seg;

    now = t;

    while (link_tp[now] != link_tp[tp]) {
        seg.push_back({link_tp[now], now});
        now = fa[link_tp[now]];
    }

    if (now != tp) {
        seg.push_back({h_son[tp], now});
    }

    // 反转后按照 LCA -> t 的顺序处理
    reverse(seg.begin(), seg.end());

    for (auto now : seg) {
        int l = now.first;
        int r = now.second;

        if (!sol_down(r, l, v1, v2, len, res, t)) {
            return res;
        }
    }

    return res;
}

// ==================== 离线换根处理 ====================

// 当前以 x 为根，处理挂在 x 上的询问
// 然后依次换根到各个儿子
void solve(int x, int last) {
    // 处理所有警察位于 x 的询问
    for (auto now : ques[x]) {
        int s = now.t;
        int v1 = now.v1;
        int v2 = now.v2;
        int id = now.id;

        ans[id] = calc(s, x, v1, v2);
    }

    // 递归换根
    for (auto e : G[x]) {
        int to = e.to;
        int w = e.w;

        if (to == last) continue;

        move_rt(x, to, w);
        solve(to, x);
        move_rt(to, x, w);
    }
}

// ==================== 主函数 ====================

std::vector<std::array<long long, 2>> police_thief(
    std::vector<int> A, std::vector<int> B, std::vector<int> D,
    std::vector<int> P, std::vector<int> V1,
    std::vector<int> T, std::vector<int> V2
) {
    n = (int)A.size() + 1;
    q = (int)P.size();

    // 清空全局数组，保证多次调用安全
    for (int i = 1; i <= n; i++) {
        G[i].clear();
        ques[i].clear();
        son_d[i].clear();

        h_son[i] = 0;
        sz[i] = 0;
        dis[i] = 0;
        dfn[i] = 0;
        link_tp[i] = 0;
        maxd[i] = 0;
        depth[i] = 0;
        fa[i] = 0;
        sa[i] = 0;
    }

    total = 0;

    // 建树，原编号从 0 开始，统一转换为 1-based
    for (int i = 0; i < (int)A.size(); i++) {
        int u = A[i] + 1;
        int v = B[i] + 1;
        int w = D[i];

        G[u].push_back({v, w});
        G[v].push_back({u, w});
    }

    // 将询问挂到警察所在点
    for (int j = 0; j < q; j++) {
        int s = P[j] + 1;
        int t = T[j] + 1;

        // 注意：内部计算时以小偷为 s、警察为 t，
        // 因此速度也交换存储：
        // v1 = 小偷速度，v2 = 警察速度
        ques[s].push_back({t, V2[j], V1[j], j + 1});
    }

    // 初始化答案
    for (int i = 1; i <= q; i++) {
        ans[i] = {0, 1};
    }

    // 初始以 1 为根进行预处理
    init_h_son(1, 0);
    init_dfn(1, 0, 1);

    // 换根 DFS，处理所有询问
    solve(1, 0);

    // 转换为题目要求的返回格式
    std::vector<std::array<long long, 2>> ret(q);

    for (int j = 0; j < q; j++) {
        ret[j][0] = ans[j + 1].first;
        ret[j][1] = ans[j + 1].second;
    }

    return ret;
}

```

本题解使用生成式 AI 辅助进行文字润色与 Markdown 格式和代码整理。
