可以用**直线分块 + 离线扫描线**，不依赖 KD-tree，也不依赖随机数据。取块大小 $B\approx\sqrt m$，时间复杂度为

$$
O\bigl(n\sqrt m\log(m+1)+(n+m)\log(n+m)\bigr),
$$

空间复杂度为 $O(n+m)$。整个算法使用整数运算，能够正确处理平行线、多线共点，以及交点非常接近等情况。

这道题的一个关键条件是：**询问点的横坐标都是整数。** 利用它，可以大幅简化块内交点的处理。

**先确定染色规则。**

给每条直线任选一侧作为它的“贡献侧”。对于点 $P$，记包含它的贡献侧数量为 $F(P)$，令

$$
\operatorname{color}(P)
=1\oplus\bigl(F(P)\bmod 2\bigr)
 \oplus\bigl(F(O)\bmod 2\bigr),
$$

其中 $O$ 是原点，$\oplus$ 表示异或。

这样原点的颜色一定是 $1$。两个区域如果有公共边，在这条边上避开所有交点，跨过边界时只会跨过一条直线，因此恰好有一项贡献改变，颜色一定相反。

所以，**合法输入一定有解，无须输出 `-1`**。接下来只需快速计算每个询问的 $F(P)$。

具体选择以下贡献侧：

- 对于竖直线 $x=c$，选择右侧，即 $q_x>c$ 时贡献 $1$。
- 对于其他直线，选择上侧，即直线在 $q_x$ 处的高度小于 $q_y$ 时贡献 $1$。

竖直线排序后可以二分计数。水平线也可以单独排序、二分处理。下面只考虑剩余的斜线。

**将直线分块，在每一块内维护从下到上的顺序。**

把每条斜线表示为

$$
y=\frac{ax+c}{b},\qquad b>0.
$$

每 $B$ 条直线分为一块，所有询问按横坐标递增排序。对于某一块，如果我们知道这些直线在当前横坐标处从下到上的顺序，就能二分找到有多少条直线位于询问点下方，将这个数量的奇偶性异或进答案。

扫描线向右移动时，两条直线的上下关系只会在它们的交点处改变。一块最多有 $O(B^2)$ 个交点，可以全部枚举。

直接按交点的实数横坐标排序，需要处理精度和同时相交的问题。这里利用询问坐标为整数，将交点横坐标 $s$ 转化成整数事件时间

$$
t=\lceil s\rceil.
$$

这个交点对整数横坐标询问的影响，从 $x=t$ 开始出现。因此，**可以把所有位于 $(t-1,t]$ 内的交点合并，在扫描到整数 $t$ 时一起处理。**

注意，同一组中的交点可能由多条直线连续相交产生，不能任意逐对交换。

正确的批量处理方法是：

1. 找出本组所有交点涉及的直线，去重。
2. 记录这些直线当前占据的所有位置。
3. 按它们在 $x=t$ 处的高度重新排序。
4. 将排序后的直线依次填回这些位置。

为什么只修改这些位置就够了？因为未被选中的直线在 $(t-1,t]$ 内没有与任何直线相交，它与其他每条直线的上下关系都不变，所以它的名次不变。受影响直线占据的位置集合也就不变，只需重新排列其中的直线。

若一个事件组只有一个交点，直接交换对应两条直线的位置即可。

**多线共点与整数精度的处理。**

如果几条直线在 $x=t$ 处高度相同，就按斜率递增排序。这表示扫描线刚刚越过 $t$ 时，它们从下到上的顺序。

对于恰好位于横坐标 $t$ 的询问，这个顺序仍然可以使用：询问点保证不在直线上，因此它不会落在这些等高直线之间，二分得到的数量不受影响。

两条直线的交点横坐标为

$$
s=\frac{c_jb_i-c_ib_j}{a_ib_j-a_jb_i}.
$$

把分母调整为正数后，用整数除法求上取整即可，不需要浮点数。直线高度比较则交叉相乘：

$$
(a_i x+c_i)b_j<(a_jx+c_j)b_i.
$$

这些中间结果使用 `__int128`。代码只保留询问横坐标范围内的交点，因此转换后的整数事件时间也一定在 $[-10^8,10^8]$ 内。

**复杂度分析。**

每块最多有 $O(B^2)$ 个交点，枚举和排序的复杂度为 $O(B^2\log(B+1))$。

对于一个含 $e$ 个交点的事件组，受影响的直线最多有 $2e$ 条。将所有事件组的重新排序代价相加，仍为 $O(B^2\log(B+1))$。每块回答所有询问需要 $O(m\log(B+1))$。

因此，总时间复杂度为

$$
O\left(
\left(nB+m\left\lceil\frac nB\right\rceil\right)\log(B+1)
+(n+m)\log(n+m)
\right).
$$

取 $B=\max(1,\lfloor\sqrt m\rfloor)$，得到开头给出的复杂度。每次只保存一个块的事件，空间复杂度为 $O(n+m+B^2)=O(n+m)$。

```cpp
#include <bits/stdc++.h>
using namespace std;

using ll = long long;
using i128 = __int128_t;

struct Line {
    ll a, b, c; // y = (a * x + c) / b, b > 0
};

struct Query {
    ll x, y;
    int id;
};

struct Event {
    int x, u, v; // ceil(交点横坐标)
    bool operator<(const Event &rhs) const {
        return x < rhs.x;
    }
};

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n, m;
    cin >> n >> m;
    vector<ll> vertical, horizontal;
    vector<Line> lines;
    int base = 0;

    for (int i = 0; i < n; ++i) {
        ll x1, y1, x2, y2;
        cin >> x1 >> y1 >> x2 >> y2;
        if (x1 == x2) {
            vertical.push_back(x1);
            base ^= (x1 < 0);
        } else if (y1 == y2) {
            horizontal.push_back(y1);
            base ^= (y1 < 0);
        } else {
            ll a = y2 - y1;
            ll b = x2 - x1;
            ll c = y1 * x2 - y2 * x1;
            if (b < 0) {
                a = -a;
                b = -b;
                c = -c;
            }
            lines.push_back({a, b, c});
            base ^= (c < 0);
        }
    }

    sort(vertical.begin(), vertical.end());
    sort(horizontal.begin(), horizontal.end());
    vector<Query> queries(m);
    vector<int> ans(m);
    for (int i = 0; i < m; ++i) {
        auto &[x, y, id] = queries[i];
        cin >> x >> y;
        id = i;
        int vx = lower_bound(vertical.begin(), vertical.end(), x)
                 - vertical.begin();
        int hy = lower_bound(horizontal.begin(), horizontal.end(), y)
                 - horizontal.begin();
        ans[i] = 1 ^ base ^ (vx & 1) ^ (hy & 1);
    }
    sort(queries.begin(), queries.end(), [](const Query &u, const Query &v) {
        return u.x < v.x;
    });

    ll xmin = queries.front().x, xmax = queries.back().x;
    int B = max(1, (int)sqrt((double)m));
    int N = (int)lines.size();

    for (int begin = 0; begin < N; begin += B) {
        int k = min(B, N - begin);
        const Line *p = lines.data() + begin;
        vector<int> ord(k), pos(k);
        iota(ord.begin(), ord.end(), 0);

        // 同高度时按斜率递增，表示扫描线刚越过 x 后的顺序。
        auto lessAt = [&](int u, int v, ll x) {
            i128 lhs = ((i128)p[u].a * x + p[u].c) * p[v].b;
            i128 rhs = ((i128)p[v].a * x + p[v].c) * p[u].b;
            if (lhs != rhs) return lhs < rhs;
            return (i128)p[u].a * p[v].b < (i128)p[v].a * p[u].b;
        };

        sort(ord.begin(), ord.end(), [&](int u, int v) {
            return lessAt(u, v, xmin);
        });
        for (int i = 0; i < k; ++i) pos[ord[i]] = i;

        vector<Event> events;
        events.reserve(k * (k - 1) / 2);
        for (int i = 0; i < k; ++i) {
            for (int j = i + 1; j < k; ++j) {
                i128 den = (i128)p[i].a * p[j].b
                         - (i128)p[j].a * p[i].b;
                if (den == 0) continue;
                i128 num = (i128)p[j].c * p[i].b
                         - (i128)p[i].c * p[j].b;
                if (den < 0) {
                    den = -den;
                    num = -num;
                }
                if (num <= (i128)xmin * den ||
                    num > (i128)xmax * den) {
                    continue;
                }

                // 负数除法向零取整，恰好就是负数的向上取整。
                i128 t = num >= 0 ? (num + den - 1) / den : num / den;
                events.push_back({(int)t, i, j});
            }
        }
        sort(events.begin(), events.end());

        vector<char> used(k, false);
        vector<int> ids, slots;
        ids.reserve(k);
        slots.reserve(k);
        size_t ptr = 0;

        for (const Query &q : queries) {
            while (ptr < events.size() && events[ptr].x <= q.x) {
                size_t end = ptr + 1;
                int t = events[ptr].x;
                while (end < events.size() && events[end].x == t) ++end;

                if (end == ptr + 1) {
                    int u = events[ptr].u, v = events[ptr].v;
                    swap(ord[pos[u]], ord[pos[v]]);
                    swap(pos[u], pos[v]);
                } else {
                    ids.clear();
                    slots.clear();
                    for (size_t z = ptr; z < end; ++z) {
                        int u = events[z].u, v = events[z].v;
                        if (!used[u]) {
                            used[u] = true;
                            ids.push_back(u);
                        }
                        if (!used[v]) {
                            used[v] = true;
                            ids.push_back(v);
                        }
                    }
                    for (int u : ids) {
                        slots.push_back(pos[u]);
                        used[u] = false;
                    }
                    sort(slots.begin(), slots.end());
                    sort(ids.begin(), ids.end(), [&](int u, int v) {
                        return lessAt(u, v, t);
                    });

                    // 未参与本组相交的直线名次不变，只重填被影响的位置。
                    for (int z = 0; z < (int)ids.size(); ++z) {
                        ord[slots[z]] = ids[z];
                        pos[ids[z]] = slots[z];
                    }
                }
                ptr = end;
            }

            int l = 0, r = k;
            while (l < r) {
                int mid = (l + r) / 2;
                const Line &cur = p[ord[mid]];

                // 此处数值不超过 4e16，long long 足够。
                if (cur.a * q.x + cur.c < cur.b * q.y) l = mid + 1;
                else r = mid;
            }
            ans[q.id] ^= (l & 1);
        }
    }

    for (int x : ans) cout << x << '\n';
    return 0;
}
```
