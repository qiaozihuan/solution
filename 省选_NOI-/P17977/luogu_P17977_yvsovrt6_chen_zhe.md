该题解使用 ChatGPT 生成，已经通过测试数据评测验证。

# 题意简述

街上的房屋按位置编号。每个包裹都要先在房屋 $a$ 取件，再到房屋 $b$ 送达。无人机可以同时携带任意数量的包裹，也可以任选起点和终点。求完成全部任务的最短路程。

# 思路

不妨从第一次取件的房屋出发，在最后一次送达时结束。设起点为 $s$、终点为 $t$，所有任务涉及的最左、最右房屋分别为 $L,R$，两端相距 $D=R-L$。先考虑先到 $L$、后到 $R$ 的路线。从 $L$ 一路走到 $R$ 再走回 $L$，两个方向的任务都能完成，路程为 $2D$。如果 $s>t$，路线至少要走完 $s$ 到 $L$、$L$ 到 $R$、$R$ 到 $t$ 这三段，合计 $2D+s-t>2D$。所以寻找最短路时只需考虑 $s\le t$。

把街道按相邻房屋之间的单位路段拆开，分别数每段需要经过几次。从 $L$ 到 $R$ 的过程保证每段至少向右经过一次。对于 $[s,t]$ 外的路段，起终点在它的同一侧，向右经过之后还要向左回过来，至少经过两次。对于 $[s,t]$ 内的路段，向右经过的次数恰好比向左多一次。若某个包裹必须向左经过该路段，那么它至少要向左经过一次、向右经过两次。没有这样的包裹时，至少向右经过一次即可。

将所有向左任务从取件处到送达处经过的路段标记出来，并记它们的并集为 $U$。和走两遍整条街的 $2D$ 相比，$[s,t]$ 内每个未标记的路段可以少走一次，每个已标记的路段需要多走一次。因此把未标记的路段赋权 $+1$、已标记的路段赋权 $-1$，则任意路线的路程都至少为 $2D$ 减去 $[s,t]$ 内的权值和。枚举所有 $s,t$ 就变成了求最大子段和，允许取空段。

接下来要保证经过次数的下界确实能对应一条送货路线。非空的最优区间两端都不可能是已标记的路段，因为去掉端点处的负权路段会让权值和更大。因此 $s,t$ 都不会把一段连续标记的路段截成两半。选择空段时取 $s=t=L$，走 $L\to R\to L$ 即可。

从 $s$ 向左走到 $L$，即可送达取件点在 $[L,s]$ 内的向左包裹。然后从 $L$ 总体向右走到 $R$，顺路完成所有向右的任务。若遇到 $[s,t]$ 内一段连续标记的路段 $[u,v]$，先走到 $v$，再向左走回 $u$，送完这一段的向左包裹后继续向右。最后从 $R$ 走回 $t$，完成 $[t,R]$ 内的向左任务。每件向左的包裹对应的任务区间都完整地落在这几类折返中的一类里，所以途中可以先取件再送达。于是每个路段的经过次数都达到前面数出的下界。

房屋可能很多，不能为每个单位路段单独建一个权值。用任务区间的端点和 $L,R$ 把街道切成若干段。每段内的标记情况相同，直接将该段长度作为正权或负权进行最大子段和转移即可。最优的非空子段若只取了开头或结尾的部分正权段，取完整的这段会更好，因此离散化不会漏掉最优解。实现时对端点排序，用扫描线维护向左任务区间的覆盖次数，覆盖非零时取负权。

对先到 $R$、后到 $L$ 的路线，左右对称。将任务的方向换成向右，按同样的方法计算最大节省量即可，因为权值序列反转不改变最大子段和。两种顺序的节省量取最大值，再从 $2D$ 中减去它。

# 复杂度分析

设任务数为 $n$。排序扫描线事件耗时 $O(n\log n)$，两次扫描共耗时 $O(n)$，额外空间复杂度为 $O(n)$。

# 参考代码

```cpp
#include <algorithm>
#include <iostream>
#include <utility>
#include <vector>
using namespace std;

// 扫描并集的覆盖次数，在线计算带符号路段长度的最大子段和。
long long best_gain(vector<pair<int, int>> &events, int L, int R) {
    events.emplace_back(L, 0);
    events.emplace_back(R, 0);
    sort(events.begin(), events.end());
    int cover = 0, last = L;
    long long best = 0, ending = 0;
    for (auto [x, delta] : events) {
        long long len = x - last;
        ending = max(0LL, ending + (cover > 0 ? -len : len));
        best = max(best, ending);
        cover += delta;
        last = x;
    }
    return best;
}

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int street, n;
    cin >> street >> n;
    int L = street, R = 1;
    vector<pair<int, int>> left, right;
    for (int i = 0; i < n; ++i) {
        int a, b;
        cin >> a >> b;
        int u = min(a, b), v = max(a, b);
        L = min(L, u);
        R = max(R, v);
        auto &events = (a > b ? left : right);
        events.emplace_back(u, 1);
        events.emplace_back(v, -1);
    }
    long long best = max(best_gain(left, L, R), best_gain(right, L, R));
    cout << 2LL * (R - L) - best << '\n';
    return 0;
}
```
