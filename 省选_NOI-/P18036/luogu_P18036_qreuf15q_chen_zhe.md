该题解使用 ChatGPT 生成，已经通过测试数据评测验证。

# 题意简述

给定一张连通无向图，路线的长度为经过的所有边权的异或和，重复经过的边也按次数计入。对每次询问 $(a,b)$，求从 $a$ 走到 $b$ 的最小长度。

# 思路

先在原图中选一棵生成树。若只沿树走，任意两个点之间都有一条可用的路径。记 $d_u$ 为根到 $u$ 的路径长度，那么 $a$ 到 $b$ 的树上路径长度是 $d_a\oplus d_b$，因为两条根路径共有的边在异或时恰好抵消。接下来要确定，允许在原图里绕行后，这个长度还能怎样变化。

对于一条边 $(u,v,w)$，可以先沿这条边从 $u$ 走到 $v$，再沿树回到 $u$。这一圈的长度是 $c=d_u\oplus d_v\oplus w$。即使起点是别的点 $a$，也能先沿树去 $u$，绕一圈，再沿来路回到 $a$。往返 $u$ 的两段路抵消，所以从 $a$ 出发也能增加同一个异或量 $c$。在沿树走向 $b$ 前，依次绕过选中的若干圈，就能把它们的 $c$ 全部异或到树上路径长度中。

任意路线产生的长度也一定能写成这种形式。对路线上的每一步，把边权 $w$ 写成 $d_u\oplus d_v\oplus c$。在相邻两步的交界处，上一步终点的 $d$ 与下一步起点的 $d$ 抵消。异或整条路线后，只有两端的 $d_a,d_b$ 和各步对应的 $c$ 留下。因此所有可能的长度，正是以 $d_a\oplus d_b$ 为起点，再异或若干个 $c$ 所得到的值。

用异或线性基压缩所有 $c$。插入一个数时，找到它当前的最高位。若已有以该位为最高位的基向量，就异或这个向量消去该位，再继续处理。若该位空缺，就把当前剩余的数存进去。这些变换都可逆，原数等于剩余部分再异或用到的旧向量，所以插入后的线性基保留了所有可能的异或组合。

查询时从 $d_a\oplus d_b$ 出发，按基向量的最高位从高到低处理。一个基向量是否选用，恰好决定它的最高位要不要翻转。已处理的高位保持原样，余下向量也改不了这一位，所以只在异或后数值变小时选用。逐位尽量取零，得到的就是所有可达长度中的最小值。

# 复杂度分析

边权小于 $2^{60}$，异或始终只涉及 $W=60$ 位。BFS 建树并求 $d$ 需要 $O(n+m)$ 时间，插入所有边产生的值需要 $O(mW)$ 时间，回答全部询问需要 $O(qW)$ 时间。空间复杂度为 $O(n+m+W)$。

# 参考代码

```cpp
#include <bits/stdc++.h>
using namespace std;
using ull = unsigned long long;

constexpr int W = 60;

struct Edge {
    int u, v;
    ull w;
};

struct Basis {
    array<ull, W> p{};

    // p[i] 非零时，其最高位恰好是第 i 位。
    void insert(ull x) {
        for (int i = W - 1; i >= 0 && x != 0; --i) {
            if ((x >> i & 1ULL) == 0) continue;
            if (p[i] == 0) {
                p[i] = x;
                return;
            }
            x ^= p[i];
        }
    }

    ull minimum(ull x) const {
        for (int i = W - 1; i >= 0; --i) {
            x = min(x, x ^ p[i]);
        }
        return x;
    }
};

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n, m, q;
    cin >> n >> m >> q;
    vector<Edge> edges(m);
    vector<vector<pair<int, ull>>> g(n + 1);
    for (auto &[u, v, w] : edges) {
        cin >> u >> v >> w;
        g[u].emplace_back(v, w);
        g[v].emplace_back(u, w);
    }

    vector<ull> d(n + 1);
    vector<bool> vis(n + 1);
    queue<int> que;
    vis[1] = true;
    que.push(1);
    while (!que.empty()) {
        int u = que.front();
        que.pop();
        for (auto [v, w] : g[u]) {
            if (vis[v]) continue;
            vis[v] = true;
            d[v] = d[u] ^ w;
            que.push(v);
        }
    }

    Basis basis;
    for (auto [u, v, w] : edges) {
        basis.insert(d[u] ^ d[v] ^ w);
    }
    for (int i = 0; i < q; ++i) {
        int a, b;
        cin >> a >> b;
        cout << basis.minimum(d[a] ^ d[b]) << '\n';
    }
    return 0;
}
```
