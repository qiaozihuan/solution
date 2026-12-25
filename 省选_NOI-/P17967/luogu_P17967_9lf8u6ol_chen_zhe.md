该题解使用 ChatGPT 生成，已经通过测试数据评测验证

# 题意简述

给出 $F$ 条只在公共端点相接的线段，它们组成一个连通的平面图。每块地对应一个有界面，求这些面的面积平方和。

# 思路

同一段围栏两边可能各有一块地。把一条围栏拆成方向相反的两条有向边，并约定沿边行进时始终让正在遍历的面在左手边。这样每条有向边就只负责围栏的一侧，接下来只需确定从该边走到端点之后该向哪里拐。

假设刚沿 $u\to v$ 走到顶点 $v$。以 $v$ 为中心看，左手边的面紧靠反向射线 $v\to u$ 的顺时针一侧。沿这个方向转动，遇到的第一条出边恰好围住眼前的角域。沿它继续走，原来的面仍在左手边。因此，把每个顶点的出边按逆时针极角排成一个环，入边的后继就是它的反向边在环上的前一条。极角比较可以先按所在半圈分类，同一半圈内用方向向量的叉积比较。

顶点处的环形顺序保证每条有向边有唯一的前驱和后继。反复走后继必然围成一个闭合的绕行，且沿途一直贴着同一个面。因为整张图连通，每个面只有一趟这样的边界绕行。边界若经过割点，同一个顶点可能出现多次，所以标记应加在有向边上。

遍历一趟时，累加每条边的起点和终点的叉积，得到这趟边界的有符号面积的两倍。按约定，有界面内的区域在左边，而外部面绕行时左边则是无穷远一侧，所以二倍面积分别为正和负。即使有界面的边界经过割点，这个叉积和也会按方向加减对应区域的面积。记每个有界面的二倍面积为 $S$，将所有正的 $S$ 平方后求和，再除以 $4$。坐标是整数，可以用整数算到最后，再打印两位小数。

# 复杂度分析

端点编号和极角排序共需 $O(F\log F)$ 时间。求出每条有向边的后继后，访问全部边需 $O(F)$ 时间。总时间复杂度为 $O(F\log F)$，空间复杂度为 $O(F)$。

所有有界面都在边长为 $1000$ 的方框内，且内部互不重叠，二倍面积总和至多为 $2\cdot10^6$。因此二倍面积的平方和至多为 $4\cdot10^{12}$，64 位整数足以保存。

# 参考代码

极角排序后沿面行走的做法参考 NCPC 2024 官方赛包中的 nils.cpp。 [官方赛包](https://nordic.icpc.io/ncpc2024/)

```cpp
#include <bits/stdc++.h>
using namespace std;

struct Point {
    int x, y;
    Point operator-(const Point &p) const { return {x - p.x, y - p.y}; }
};

long long cross(Point a, Point b) {
    return 1LL * a.x * b.y - 1LL * a.y * b.x;
}

// 以正 x 轴为起点，先排上半圈，再排下半圈。
bool lowerHalf(Point p) {
    return p.y < 0 || (p.y == 0 && p.x < 0);
}

struct Edge {
    int from, to;
};

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int f;
    cin >> f;
    map<pair<int, int>, int> index;
    vector<Point> pt;
    vector<vector<int>> adj;
    vector<Edge> edges;

    auto getId = [&](int x, int y) {
        auto [it, inserted] = index.emplace(make_pair(x, y), pt.size());
        if (inserted) {
            pt.push_back({x, y});
            adj.emplace_back();
        }
        return it->second;
    };

    for (int i = 0; i < f; ++i) {
        int x1, y1, x2, y2;
        cin >> x1 >> y1 >> x2 >> y2;
        int u = getId(x1, y1), v = getId(x2, y2);
        adj[u].push_back(edges.size());
        edges.push_back({u, v});
        adj[v].push_back(edges.size());
        edges.push_back({v, u});
    }

    vector<int> next(2 * f);
    for (int u = 0; u < int(pt.size()); ++u) {
        auto &out = adj[u];
        sort(out.begin(), out.end(), [&](int i, int j) {
            Point a = pt[edges[i].to] - pt[u];
            Point b = pt[edges[j].to] - pt[u];
            if (lowerHalf(a) != lowerHalf(b))
                return lowerHalf(a) < lowerHalf(b);
            return cross(a, b) > 0;
        });
        for (int i = 0, d = out.size(); i < d; ++i) {
            // out[i] 的反向边进入 u，下一步取顺时针相邻出边。
            next[out[i] ^ 1] = out[(i + d - 1) % d];
        }
    }

    vector<bool> vis(2 * f);
    long long sum = 0;
    for (int i = 0; i < 2 * f; ++i) {
        if (vis[i]) continue;
        long long area = 0;
        int e = i;
        do {
            vis[e] = true;
            area += cross(pt[edges[e].from], pt[edges[e].to]);
            e = next[e];
        } while (e != i);
        if (area > 0) sum += area * area;
    }

    cout << sum / 4 << '.' << setw(2) << setfill('0') << 25 * (sum % 4) << '\n';
    return 0;
}
```
