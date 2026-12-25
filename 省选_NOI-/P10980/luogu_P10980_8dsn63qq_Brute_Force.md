本文介绍斜率优化及其 CDQ 分治优化。
# 朴素做法
首先写出转移方程式：
$$dp_i = \min^{i-1}_{j=0}\{dp_j + (s + st_i - st_j) \times (sc_n - sc_j)\}$$
其中 $st_i$ 表示完成前 $i$ 个任务需要完成的总时间，$sc_i$ 表示前 $i$ 个任务的费用系数之和。

这么做时间复杂度 $O(n^2)$，过不去，考虑优化。
# 斜率优化
我们将 $dp_j + (s + st_i - st_j) \times (sc_n - sc_j)$ 化简：
$$dp_j + s \times sc_n - s \times sc_j + st_i \times sc_n - st_i \times sc_j - st_j \times sc_n + st_j \times sc_j$$
斜率优化最巧妙的一点是把数据映射到了二维平面上。如果设：
$$
\begin{cases}
  x = sc_i \\
  y = dp_i - s \times sc_i + st_i \times sc_i - st_i \times sc_n
\end{cases}
$$
则问题转化为了在平面上取其中一点，做一条斜率为 $st_i$ 的直线使截距最小。

这个时候，就可以维护点之间的斜率了。

不难发现，我们需要维护的是**下凸壳**（如果不理解可以画画图）。而此时，点之间的斜率就已经成单调性，就可以用单调队列进行维护了，理想情况下随着 DP 的决策，横坐标 $x$ 和斜率 $k$ 都会增大，一个单调队列足以搞定。

但是，本题不满足这两点，因此我们得考虑其他办法优化。
# CDQ 分治优化
CDQ 分治可以将原有决策顺序打乱，从而使 $x$ 和 $k$ 变得有序起来。

首先，CDQ 分治会把决策序列一分为二，先递归解决左半边的决策。此时，左半边由于被解决无需再考虑先后顺序；右半边由于只考虑左边的影响而无需再考虑先后顺序。我们就~~无耻~~的将左半边按 $x$ 排序，右半边按 $k$ 排序。这样，就可以用单调队列处理当前序列。完成以后再递归右半边，这个问题就解决啦！

时间复杂度 $O(n\log^2n)$，并且常数小，非常推荐大家写。
# 注意事项
+ 十年 OI 一场空，不开 `long long` 见[祖宗](/discuss/898803)；
+ 一定要更新以后将序列恢复原序：
+ 一定要更新完、恢复原序后再递归右半边；
+ 计算两点斜率时一定要注意两点的顺序，否则会因[此](/discuss/923525)挂分。
# 代码
```cpp
#include <bits/stdc++.h>
#define int long long
using namespace std;
const int N = 3e5 + 5;
struct node {int x, k, id;} p[N];
int st[N], sc[N], dp[N], n, s, q[N];
double k (int i) {return st[i];}
double x (int i) {return sc[i];}
double y (int i) {return dp[i] - s * sc[i] + st[i] * sc[i] - st[i] * sc[n];}
double sl (int p1, int p2) {
    if (x (p2) == x (p1)) return y (p2) > y (p1) ? 1e18 : -1e18; //特判，尤其注意
    return  (y (p2) - y (p1)) * 1.0 / (x (p2) - x (p1));
}
bool cmp_id (node p1, node p2) {return p1.id < p2.id;}
bool cmp_x (node p1, node p2) {return p1.x < p2.x;}
bool cmp_k (node p1, node p2) {return p1.k < p2.k;}
void cdq (int l, int r) {
    if (l >= r) return;
    int mid = l + r >> 1;
    cdq (l, mid);
    sort (p + l, p + mid + 1, cmp_x);
    sort (p + mid + 1, p + r + 1, cmp_k);
    int hd = 1, tl = 1; q[1] = p[l].id;
    for (int i = l + 1; i <= mid; i++) {
        while (hd < tl && sl (q[tl - 1], q[tl]) >= sl (q[tl], p[i].id)) tl--;
        q[++tl] = p[i].id;
    }
    for (int i = mid + 1; i <= r; i++) {
        while (hd < tl && sl (q[hd], q[hd + 1]) < p[i].k) hd++;
        dp[p[i].id] = min (dp[p[i].id], dp[q[hd]] + (s + st[p[i].id] - st[q[hd]]) * (sc[n] - sc[q[hd]]));
    }
    sort (p + mid + 1, p + r + 1, cmp_id);
    cdq (mid + 1, r);
}
signed main () {
    ios :: sync_with_stdio (0);
    cin.tie (0), cout.tie (0);
    cin >> n >> s;
    for (int i = 1; i <= n; i++) {
        cin >> st[i] >> sc[i];
        st[i] += st[i - 1];
        sc[i] += sc[i - 1];
        p[i].x = sc[i];
        p[i].k = st[i];
        p[i].id = i;
    }
    for (int i = 1; i <= n; ++i) dp[i] = 1e18;
    cdq (0, n);
    cout << dp[n];
    return 0;
}

```
