该题解使用 ChatGPT 生成，已经通过测试数据评测验证

# 题意简述

平面上有 $n$ 个部件。若从 $p$ 处喷出的氦气能到达某个漏气部件 $q$，即 $y_q-y_p\ge 2|x_q-x_p|$，$p$ 的测试就是阳性。给定部分测试结果，求能解释所有结果的最少漏气部件数。若不存在这样的解释，则输出 `impossible`。

# 思路

氦气扩散区域的两条斜边可以用新的坐标轴来描述。把每个部件的坐标换成 $u=y+2x$、$v=y-2x$。把绝对值不等式拆成两个方向后，条件就变成 $u_q\ge u_p$ 且 $v_q\ge v_p$。下文称满足这两个条件的 $q$ 能覆盖 $p$。若把 $q$ 选为漏点，它覆盖的每个部件都会测出阳性。

先筛掉不能漏气的部件。只要一个点覆盖了任意阴性点，就不能选它。将点按 $(u,v)$ 字典序从小到大排序，扫到当前点时，记已见阴性点的最小 $v$，当前点若是阴性则先计入。已见的点都有不大于当前点的 $u$，所以只要当前点的 $v$ 达到这个最小值，就要剔除它。尚未扫描的阴性点，要么 $u$ 更大，要么 $u$ 相同但 $v$ 更大，均不会影响这次判断。如果一个阳性点也被剔除，那么所有能覆盖它的点都会覆盖同一个阴性点，该阳性无法解释。

剩下的候选点用来解释阳性，仍利用同一排序，但这次从后向前扫。处理阳性点 $p$ 时，此前选过的所有漏点都已有足够大的 $u$，检查其中是否有点的 $v$ 达到 $v_p$ 即可。若没有，必须新增一个漏点。此时已扫描的候选点都已有足够大的 $u$，而 $p$ 本身也在其中。选其间 $v$ 最大的点，既能覆盖 $p$，也尽可能兼顾后续的阳性点。

要证明这个选择能保留最优解，设某个最优解已包含之前选出的全部漏点。新遇到的阳性尚未被这些漏点覆盖，则该最优解中必有另一个点 $q$ 覆盖它。$q$ 位于当前点或扫描过的位置，因此新选点的 $v$ 至少是 $v_q$。若最优解里还没有新选点，就用它替换 $q$。此前的阳性已经由之前的选择覆盖。尚未处理的点的 $u$ 不超过 $u_p$，新选点的 $u$ 至少为 $u_p$，因此在这些点中，凡是原先被 $q$ 覆盖的依然能被新选点覆盖。替换后仍有一个同样大小的最优解，并且包含目前做出的全部选择。

实际扫描时只需求漏点数，维护已扫描候选点的最大 $v$ 和已选漏点的最大 $v$ 即可。每当需要新增漏点，就用前一个最大值更新后一个。没有阳性点时，扫描不会做出任何选择，答案为 $0$。

# 复杂度分析

排序和两次扫描共耗时 $O(n\log n)$，存储部件所需的空间复杂度为 $O(n)$。

# 参考代码

坐标变换和扫描方法参考 Ulf Lundström 的 [NCPC 2020 赛后讲解](https://nordic.icpc.io/ncpc2020/)。

```cpp
#include <algorithm>
#include <iostream>
#include <limits>
#include <tuple>
#include <vector>
using namespace std;

struct Point {
    long long u, v;
    char type;
    bool allowed = true;
};

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    cin >> n;
    vector<Point> a(n);
    for (auto &p : a) {
        long long x, y;
        cin >> x >> y >> p.type;
        p.u = y + 2 * x;
        p.v = y - 2 * x;
    }
    sort(a.begin(), a.end(), [](const Point &p, const Point &q) {
        return tie(p.u, p.v) < tie(q.u, q.v);
    });

    long long minNeg = numeric_limits<long long>::max();
    for (auto &p : a) {
        if (p.type == 'N') minNeg = min(minNeg, p.v);
        p.allowed = p.v < minNeg;
        if (p.type == 'P' && !p.allowed) {
            cout << "impossible\n";
            return 0;
        }
    }

    long long best = numeric_limits<long long>::lowest();
    long long chosen = best;
    int ans = 0;
    for (auto it = a.rbegin(); it != a.rend(); ++it) {
        if (!it->allowed) continue;
        best = max(best, it->v);
        // 需要新选漏点时，使用已扫描候选中纵坐标最大的一个。
        if (it->type == 'P' && it->v > chosen) {
            ++ans;
            chosen = best;
        }
    }
    cout << ans << '\n';
    return 0;
}
```
