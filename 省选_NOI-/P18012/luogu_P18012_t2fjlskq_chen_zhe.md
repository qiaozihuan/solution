该题解使用 ChatGPT 生成，已经通过测试数据评测验证。

# 题意简述

给定一个由水平边和竖直边围成的多边形，激光从边界上的给定点沿 $(1,1)$ 方向射入，碰到边就按镜面反射。输出前 $m$ 次反射的坐标。多边形顶点的坐标都是偶数，激光起点的两个坐标一奇一偶，周长至多 $10^6$。

# 思路

逐次枚举每条边来找下一次反射，代价是 $O(nm)$。可以利用周长限制，把激光可能照到的边界点提前列出来，再为每个点预处理下一次会照到哪里。激光的横、纵方向分量始终是 $1$ 或 $-1$。从整数格点出发，碰到某面墙时，法向坐标刚好变化到另一个整数，切向坐标也恰好变化相同的整数距离。因此两坐标会同时改变奇偶性或同时保持奇偶性，激光始终只碰到一奇一偶的格点。

每条边的两个端点都是偶数坐标。沿边从距离起端一个单位的位置开始，每隔两个单位取一点，就能枚举这条边上所有一奇一偶的格点。顶点本身不会取到，且边的内部互不重叠，所以这些格点没有重复，也都能唯一确定所在的边是水平还是竖直。若多边形的周长为 $P$，枚举出的点恰有 $P/2$ 个，起点也在其中。

固定一条斜线后，激光向右就去横坐标更大的最近边界点，向左则去横坐标更小的最近边界点。这是因为一段光路上的横坐标严格单调，而斜线与墙相交时不会沿墙走，也不会碰到顶点。从当前边界点朝内部移动时，遇到的第一个边界点正是这次反射的位置。斜率为 $1$ 的斜线可用 $x-y$ 标记，斜率为 $-1$ 的斜线可用 $x+y$ 标记。将所有格点按 $(x-y,x)$ 排序，就能为每条斜率为 $1$ 的斜线找到左右邻点。按 $(x+y,x)$ 再做一次，得到斜率为 $-1$ 时的邻点。扫描时只连接首关键字相同的相邻点。

从起点开始模拟，每次根据方向的两个分量是否同号选择斜线类型，再根据横向分量的正负选右邻点或左邻点。到达邻点即输出该点坐标。竖直墙使横向分量变号，水平墙使纵向分量变号。因为反射位置不在顶点上，只翻转垂直于边的分量就会把光束转回多边形内部。起点已保证朝内，这个性质在每次反射后继续成立，所以这套邻点关系可以直接用到第 $m$ 次反射。

# 复杂度分析

枚举格点和两次排序分别用时 $O(n+P)$ 与 $O(P\log P)$。每次反射只需查表，时间复杂度为 $O(n+P\log P+m)$，空间复杂度为 $O(n+P)$。

# 参考代码

```cpp
#include <algorithm>
#include <cstdlib>
#include <iostream>
#include <numeric>
#include <utility>
#include <vector>
using namespace std;

struct Point {
    int x, y;
    bool vertical;
    // 第一维是斜线类别，第二维的 0、1 分别表示向左、向右。
    int to[2][2] = {{-1, -1}, {-1, -1}};
};

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n, m;
    cin >> n >> m;
    vector<pair<int, int>> v(n);
    for (auto &[x, y] : v) {
        cin >> x >> y;
    }
    int sx, sy;
    cin >> sx >> sy;

    vector<Point> p;
    int cur = -1;
    for (int i = 0; i < n; ++i) {
        auto [x, y] = v[i];
        auto [nx, ny] = v[(i + 1) % n];
        int dx = (nx > x) - (nx < x);
        int dy = (ny > y) - (ny < y);
        int len = abs(nx - x) + abs(ny - y);
        for (int d = 1; d < len; d += 2) {
            int px = x + d * dx, py = y + d * dy;
            if (px == sx && py == sy) {
                cur = static_cast<int>(p.size());
            }
            p.push_back({px, py, dx == 0});
        }
    }

    int cnt = static_cast<int>(p.size());
    vector<int> ord(cnt);
    iota(ord.begin(), ord.end(), 0);
    for (int type = 0; type < 2; ++type) {
        auto key = [&](int i) {
            return type == 0 ? p[i].x - p[i].y : p[i].x + p[i].y;
        };
        sort(ord.begin(), ord.end(), [&](int a, int b) {
            if (key(a) != key(b)) {
                return key(a) < key(b);
            }
            return p[a].x < p[b].x;
        });
        for (int i = 1; i < cnt; ++i) {
            int left = ord[i - 1], right = ord[i];
            if (key(left) == key(right)) {
                p[left].to[type][1] = right;
                p[right].to[type][0] = left;
            }
        }
    }

    int dx = 1, dy = 1;
    for (int i = 0; i < m; ++i) {
        cur = p[cur].to[dx != dy][dx > 0];
        cout << p[cur].x << ' ' << p[cur].y << '\n';
        if (p[cur].vertical) {
            dx = -dx;
        } else {
            dy = -dy;
        }
    }
    return 0;
}
```
