该题解使用 ChatGPT 生成，已经通过测试数据评测验证

# 题意简述

在整数网格上从原点出发，按给定顺序走到 $N$ 个目标点。每一步走向四邻格点，全程不能重复经过格点，到达最后一个目标点就要停下。路径至多有 $2\cdot10^6$ 步。正式数据的目标均匀随机生成，任意两个目标点以及原点到任意目标点的曼哈顿距离至少为 $20$。

# 思路

每接好一段，走过的格点就会挡住以后的路。如果总是从蛇头直接向目标点靠近，遇到旧路径可能要走很久才能绕过去。我们先沿旧路径搜索，在可以到达的位置里选出离目标最近的一个，再从那里向目标点走。

搜索时把已走过的格点视为障碍，只探索旧路径周围的一圈格点。具体来说，一个格点必须未被访问，并且与某个已走格点八邻接，才属于这一圈。再删去所有后续目标点，从蛇头开始做四方向 BFS，在搜索到的未走过格点中选出到当前目标的曼哈顿距离最小者。沿父边倒推到蛇头，再反过来走到选中位置。若没有搜索到新的位置，就留在蛇头直接尝试接下来的贪心。

贪心时，每步先排除走过的格点和以后才该访问的目标点。剩下的邻点中，优先选与所有后续目标的曼哈顿距离都至少为 $50$ 的格点，再从优先级相同的候选里选离当前目标最近的。这能尽量让后面要走到的目标周围留有空地。选定一步后立即更新已走格点，直至到达当前目标。

BFS 取回的是由不同格点构成的父边路径，且没有经过旧路径。贪心也只向尚未访问的格点移动，所以两段接上后依然没有重复点。两段都排除了尚未轮到的目标，阶段切换也只发生在到达当前目标之后。这样只要构造走完所有阶段，路径就满足顺序和终点要求。代码在添加每一步前还会检查总长度。

这个构造依赖正式数据的随机和稀疏性。距离阈值 $50$ 来自官方参考做法，是为了减小堵住后续目标的可能。局部选择仍可能走入死路，或者在步数耗尽前没能连到目标，因此这里只能保证构造完成时输出合法，无法保证所有符合坐标与间距条件的实例都能构造成功。

# 复杂度分析

记 $L$ 为本次构造已走的总步数。每次 BFS 搜索的格点数至多是之前路径格点数的常数倍，用哈希表查询格点，$N$ 次 BFS 的总时间为期望 $O(N(L+1))$。贪心每步最多给四个方向各检查 $N$ 个目标，总时间为 $O(NL)$。加上建立后续目标集合的 $O(N^2)$，总期望时间为 $O(N(L+N))$，空间复杂度为 $O(L+N)$。

# 参考代码

构造策略参考 Nils Gustafsson 在 NCPC 2024 官方赛包中的解法。实现增加了对后续目标点和路径长度的检查。 [官方赛包](https://nordic.icpc.io/ncpc2024/)

```cpp
#include <bits/stdc++.h>
using namespace std;

struct Point {
    int x, y;
};

const int dx[] = {1, 0, -1, 0};
const int dy[] = {0, 1, 0, -1};
const char dir[] = ">^<v";
const int danger = 50;
const int stepLimit = 2000000;

uint64_t key(Point p) {
    // 分别保存两个坐标的 32 位表示，负坐标也不会造成碰撞。
    return (uint64_t(uint32_t(p.x)) << 32) | uint32_t(p.y);
}

int dist(Point a, Point b) {
    return abs(a.x - b.x) + abs(a.y - b.y);
}

Point moveTo(Point p, int d) {
    return {p.x + dx[d], p.y + dy[d]};
}

struct Solver {
    vector<Point> target;
    unordered_set<uint64_t> used;
    Point head{0, 0};
    string ans;

    bool border(Point p) const {
        for (int x = -1; x <= 1; ++x)
            for (int y = -1; y <= 1; ++y)
                if (used.count(key({p.x + x, p.y + y}))) return true;
        return false;
    }

    bool take(int d) {
        if (ans.size() == stepLimit) return false;
        head = moveTo(head, d);
        used.insert(key(head));
        ans.push_back(dir[d]);
        return true;
    }

    // 在旧路径周围搜索，记录首次到达各格点所用的方向。
    bool approach(Point goal, const unordered_set<uint64_t> &future) {
        unordered_map<uint64_t, int> parent;
        queue<Point> q;
        q.push(head);
        Point best = head;
        int bestDist = INT_MAX;
        while (!q.empty()) {
            Point p = q.front();
            q.pop();
            for (int d = 0; d < 4; ++d) {
                Point to = moveTo(p, d);
                uint64_t id = key(to);
                if (used.count(id) || future.count(id) || parent.count(id))
                    continue;
                if (!border(to)) continue;
                parent.emplace(id, d);
                q.push(to);
                int cur = dist(to, goal);
                if (cur < bestDist) {
                    bestDist = cur;
                    best = to;
                }
            }
        }

        vector<int> path;
        while (key(best) != key(head)) {
            int d = parent.at(key(best));
            path.push_back(d);
            best.x -= dx[d];
            best.y -= dy[d];
        }
        for (auto it = path.rbegin(); it != path.rend(); ++it)
            if (!take(*it)) return false;
        return true;
    }

    bool reach(int i) {
        Point goal = target[i];
        unordered_set<uint64_t> future;
        for (int j = i + 1; j < int(target.size()); ++j)
            future.insert(key(target[j]));
        if (!approach(goal, future)) return false;

        while (dist(head, goal) > 0) {
            pair<int, int> best{2, 0};
            int bestDir = -1;
            for (int d = 0; d < 4; ++d) {
                Point to = moveTo(head, d);
                uint64_t id = key(to);
                if (used.count(id) || future.count(id)) continue;

                int near = 0;
                for (int j = i + 1; j < int(target.size()); ++j)
                    if (dist(to, target[j]) < danger) {
                        near = 1;
                        break;
                    }
                pair<int, int> score{near, dist(to, goal)};
                if (score < best) {
                    best = score;
                    bestDir = d;
                }
            }
            if (bestDir == -1 || !take(bestDir)) return false;
        }
        return true;
    }

    bool solve() {
        used.insert(key(head));
        for (int i = 0; i < int(target.size()); ++i)
            if (!reach(i)) return false;
        return true;
    }
};

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    cin >> n;
    Solver solver;
    solver.target.resize(n);
    for (Point &p : solver.target) cin >> p.x >> p.y;
    if (solver.solve()) cout << solver.ans << '\n';
    return 0;
}
```
