该题解使用 ChatGPT 生成，已经通过测试数据评测验证

# 题意简述

每名员工有两项每小时产出，员工可能离职。对于工时预算为 $t$ 的申请，判断现有员工能否在总工时不超过 $t$ 的情况下，分别完成至少 $\ell$ 和 $f$ 的两项产出。内部无法完成才批准申请，输出 `yes`。

# 思路

先把申请折算成每小时的最低要求 $(\ell/t,f/t)$，把每名员工的两项产出看成一个点。只要还有员工，达标的方案就可以用满 $t$ 小时，因为继续分配工时只会增加产出。用满工时后，各员工所占工时的比例就是凸组合的系数，所以公司能实现的平均产出恰好是员工点的凸包。

查询时，第一项产出必须至少为 $\ell/t$，在此基础上尽可能提高第二项产出。为此只需知道凸包从最高点到最右点的那段上边界。相同横坐标只保留最高的点，在最高点中只保留最右的点。这段边界从左往右严格下降，相邻边依次变陡，斜率严格递减。若目标横坐标超过边界的最右端，第一项要求就已无法满足。若在最左端以左，最高点已经满足第一项要求。其余情况下，恰好在目标横坐标处取边界上的点，第二项产出最高。只要比较这个高度与 $f/t$，就能得出结论。

员工只会离职，倒序处理事件就只需要在边界上加点。先加入始终在职的员工，再从最后一个事件向前处理。遇到离职就把该员工加回，遇到申请就查询当时的边界。旧点即便被从边界中删掉，仍可由其他员工点的凸组合达到或超过。同一批员工始终留在倒序维护的集合里，因此以后继续加入员工，也无需恢复这些旧点。

实际维护时，用 `map` 按横坐标排列边界顶点。对新点，查找横坐标不小于它的第一个旧顶点。如果旧顶点够高，它单独就能满足新点对应的两项产出。否则，先移除与新点同横坐标的较低顶点。如果新点左右都有旧顶点，而且新点不高于它们之间的连线，就省去这个新点。被替换的同横坐标顶点原先就在折线上，新点比它更高，因此替换时一定能通过连线检查。

保留新点后，向左删去纵坐标不超过新点的旧顶点。再分别检查两侧新出现的相邻三点，若叉积大于等于零，就删掉落在两端连线上或下方的中间点。每次删点后继续检查新接上的三点，直到恢复顺时针转向。凡是横跨新点横坐标的旧顶点连线，都在旧凸包内，不可能比新点更高，因此以新点为中间点的三点自然满足转向要求。修补完的折线保持纵坐标严格下降且斜率严格递减，覆盖了所有删去的点。折线各段本身又由员工点凸组合得到，因此它恰好能回答后续查询。

查询从 `map` 中找横坐标不小于 $\ell/t$ 的第一个顶点。如果它本身已经够高，直接拒绝申请。若它不够高且有左邻点，检查目标点相对两顶点连线的位置。用叉积比较时先乘 $t$ 消去分母，目标恰好在边界上也算达标。边界为空时无法找到右端顶点，直接批准申请。

# 复杂度分析

设员工数为 $n$，事件数为 $e$。每个员工点至多加入和删除一次，时间复杂度为 $O((n+e)\log(n+2))$，空间复杂度为 $O(n+e)$。

# 参考代码

```cpp
#include <bits/stdc++.h>
using namespace std;

struct Point {
    int x, y;
};

long long cross(Point a, Point b, Point c) {
    return 1LL * (b.x - a.x) * (c.y - a.y)
           - 1LL * (b.y - a.y) * (c.x - a.x);
}

class Hull {
    // 横坐标递增，纵坐标及相邻边斜率严格递减。
    map<int, int> hull;
    using It = map<int, int>::iterator;

    static Point point(It it) {
        return {it->first, it->second};
    }

public:
    void insert(Point p) {
        It r = hull.lower_bound(p.x);
        if (r != hull.end() && r->second >= p.y) return;
        if (r != hull.end() && r->first == p.x) r = hull.erase(r);
        if (r != hull.begin() && r != hull.end()
                && cross(point(prev(r)), p, point(r)) >= 0) return;

        // 新点使相邻的旧点被支配，或落到新连线下方。
        while (r != hull.begin()) {
            It l = prev(r);
            if (l->second > p.y && (l == hull.begin()
                    || cross(point(prev(l)), point(l), p) < 0)) break;
            hull.erase(l);
        }
        while (r != hull.end() && next(r) != hull.end()
                && cross(p, point(r), point(next(r))) >= 0) {
            r = hull.erase(r);
        }
        hull.emplace_hint(r, p.x, p.y);
    }

    bool canDo(int t, int x, int y) {
        It r = hull.lower_bound((x + t - 1) / t);
        if (r == hull.end()) return false;
        if (1LL * t * r->second >= y) return true;
        if (r == hull.begin()) return false;

        Point a = point(prev(r)), b = point(r);
        // 目标的横坐标落在边上，将叉积乘 t 消去分母。
        return 1LL * (b.x - a.x) * (y - 1LL * t * a.y)
               <= 1LL * (b.y - a.y) * (x - 1LL * t * a.x);
    }
};

struct Event {
    char type;
    int t, x, y;
};

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    cin >> n;
    vector<Point> p(n + 1);
    for (int i = 1; i <= n; ++i) cin >> p[i].x >> p[i].y;
    int e;
    cin >> e;
    vector<Event> events(e);
    vector<char> left(n + 1);
    for (auto &[type, t, x, y] : events) {
        cin >> type;
        if (type == 'q') {
            cin >> x;
            left[x] = true;
        } else {
            cin >> t >> x >> y;
        }
    }

    Hull hull;
    for (int i = 1; i <= n; ++i) {
        if (!left[i]) hull.insert(p[i]);
    }
    vector<char> ans;
    for (auto it = events.rbegin(); it != events.rend(); ++it) {
        auto [type, t, x, y] = *it;
        if (type == 'q') hull.insert(p[x]);
        else ans.push_back(!hull.canDo(t, x, y));
    }
    for (auto it = ans.rbegin(); it != ans.rend(); ++it) {
        cout << (*it ? "yes\n" : "no\n");
    }
}
```
