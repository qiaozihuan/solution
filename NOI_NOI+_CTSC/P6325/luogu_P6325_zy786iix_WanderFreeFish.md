## Analysis

提供一种不同的分块思路。

考虑什么样的学生会先被求助。容易发现，候选人 $j$ 排在 $i$ 前面**当且仅当** $B_j < B_k$ 或 $(B_j = B_k \land A_j < A_k)$。

我们不妨离线处理，将所有可能出现的学生按照 $B$ 升序为第一关键字，$A$ 升序为第二关键字进行排序。这样每个人都得到了一个排名。由于我们要找的是 $B_j \ge B_i$ 且 $A_j \ge A_i$ 的学生，在排序后的数组中，合法的求助对象 $j$ 的排名一定要严格大于 $i$ 的排名。

容易发现，按照排名从前向后遍历，只要找到第一个满足 $A_j \ge A_i$ 且已经加进来的学生，他**一定**是最优解。可以想到分块处理。

我们把排名划分为大小为 $\sqrt{N}$ 的块，并用 `vis[k]` 记录排名为 $k$ 的学生是否已经入场；用 `mx[k]` 记录第 $k$ 个块中，**已经入场**的学生的 $A$ 属性的最大值：

* 加入：将对应排名的 `vis[rk]` 设为 $1$，并用它的 $A$ 值更新所在块的最大值 `mx[bid[rk]]`。这一步是 $O(1)$ 的。
* 查询：我们要找排名大于 `rk` 的第一个符合条件的人：
	1. 块内零散部分：先在 `rk` 所在的块内，从 `rk + 1` 开始暴力向后找。如果找到符合条件的，直接作为答案返回。
	2. 跨块整块部分：如果同块内没找到，就按块的顺序依次向后跳。如果某个块的 `mx[k] < A[i]`，说明这个块里即使有人入场，能力也不够，**直接跳过整个块**；如果 `mx[k] >= A[i]`，说明答案必定在这个块内，直接从左到右暴力找出第一个符合条件的人。

## Code

```cpp
#include <iostream>
#include <algorithm>
#include <cmath>

constexpr int MAXN = 2e5 + 10;
constexpr int MAXB = 5e2 + 10;

struct Query { int typ, a, b, idx; } qry[MAXN];
struct Student { int a, b, id; } stu[MAXN];

int rank[MAXN], kth[MAXN];

int bid[MAXN], mx[MAXB], vis[MAXN];

int main() {
    std::ios::sync_with_stdio(false);
    std::cin.tie(nullptr);

    int n = 0, q;

    std::cin >> q;

    for (int i = 1; i <= q; i++) {
        char opt; std::cin >> opt;
        if (opt == 'D') {
            int a, b; std::cin >> a >> b;
            n++;
            stu[n] = {a, b, n};
            qry[i] = {1, a, b, n};
        } else {
            int idx; std::cin >> idx;
            qry[i] = {2, stu[idx].a, stu[idx].b, idx};
        }
    }

    std::sort(stu + 1, stu + 1 + n, [](const Student& x, const Student& y) { return x.b != y.b ? x.b < y.b : x.a < y.a; });

    for (int i = 1; i <= n; i++) {
        rank[stu[i].id] = i;
        kth[i] = stu[i].id;
    }

    int blen = std::sqrt(n);
    int cntblo = (n - 1) / blen + 1;

    for (int i = 1; i <= n; i++) {
        bid[i] = (i - 1) / blen + 1;
    }

    for (int _ = 1; _ <= q; _++) {
        auto [typ, a, b, idx] = qry[_];
        if (typ == 1) {
            int rk = rank[idx];
            mx[bid[rk]] = std::max(a, mx[bid[rk]]);
            vis[rk] = 1;
        } else {
            int rk = rank[idx];
            int ans = 0;
            for (int i = rk + 1; i <= std::min(n, bid[rk] * blen); i++) {
                if (vis[i] && stu[rk].a <= stu[i].a && stu[rk].b <= stu[i].b) {
                    ans = kth[i];
                    break;
                }
            }
            if (!ans) {
                for (int i = bid[rk] + 1; i <= cntblo; i++) {
                    if (mx[i] < a) continue;
                    for (int j = (i - 1) * blen + 1; j <= std::min(n, i * blen); j++) {
                        if (vis[j] && stu[rk].a <= stu[j].a && stu[rk].b <= stu[j].b) {
                            ans = kth[j];
                            break;
                        }
                    }
                    break;
                }
            }
            if (!ans) std::cout << "NE\n";
            else std::cout << ans << '\n';
        }
    }

    return 0;
}
```
