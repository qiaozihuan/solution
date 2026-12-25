### 思路

直接枚举排列无法承受，但可以先研究购买结果相同的排列能整理成什么样子。两人都买的商品可以放到最前面，因为这些钱两人总要支付，提前支付不会影响其他本来会买的商品；两人都不买的商品则可以放到最后。中间只剩下一人购买的商品。若相邻两件价格满足 $c<d$，它们不可能由不同的人购买：没买第一件的人当时的钱已经少于 $c$，之后更买不起 $d$。因此这两件一定属于同一人，交换顺序仍然合法。不断交换后，中间部分可以按价格降序排列。

现在只需决定每件商品属于哪一类。先设两人共同购买的商品总价为 $L$，为它们预留预算之后，独占购买阶段的初始余额就是 $A-L,B-L$。按价格降序处理全部商品，用 $dp[r][a][b]$ 表示最大满意度：其中 $r$ 表示共同购买的预算还有多少尚未分配，$a,b$ 表示独占购买阶段两人的当前余额。我们不必把每个 $L$ 单独跑一遍，而是把所有 $dp[L][A-L][B-L]=0$ 都作为同一个 DP 的初态，因为后续转移只依赖 $r,a,b$。

考虑一件价格为 $c$、两人满意度为 $u,v$ 的商品。如果两人都买，只需满足 $r\ge c$，将 $r$ 减少 $c$，收益增加 $u+v$；其费用已在初态中预留，所以不再减少 $a,b$。如果仅 Alice 买，则必须满足 $a\ge c>b$，将 $a$ 减少 $c$，收益增加 $u$；仅 Bob 买时同理，要求 $b\ge c>a$。最后，还可以忽略这件商品，保持状态不变。处理完全部商品后，共同购买预算必须恰好用完，所以答案取所有 $dp[0][a][b]$ 的最大值。

“忽略商品”看起来没有检查两人是否买不起，其实不影响答案。把所有忽略的商品放到最后，如果有人还能买下，得到的是额外的正满意度。因此 DP 产生的任何值，都能被某个实际排列达到或超过。反过来，任意最优方案整理成前述顺序后，共同购买、独占购买和忽略三种选择都能由 DP 表示，所以最优答案也不会漏掉。两个方向合起来，说明这个放宽条件的 DP 仍然得到精确答案。

实现中使用一维数组存储三维状态，无法到达的状态设为负无穷。每次有效转移都只会减小某些坐标，所以按 $r,a,b$ 递增的顺序原地更新即可：新值落在已经扫描过的位置，不会让当前商品被再次使用。

### 复杂度分析

令 $W=\max(A,B)$。状态数为 $O(W^3)$，每件商品对每个状态进行常数次转移，总时间复杂度为 $O(NW^3+N\log N)$，空间复杂度为 $O(W^3)$。代码只枚举满足 $r+a\le A$、$r+b\le B$ 的状态。满意度总和使用 `long long`。

### 参考代码

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);
    int n, A, B;
    cin >> n >> A >> B;
    struct Item { int c, u, v; };
    vector<Item> items(n);
    for (auto &[c, u, v] : items) cin >> c >> u >> v;
    sort(items.begin(), items.end(), [](Item x, Item y) { return x.c > y.c; });
    int R = min(A, B), width = B + 1, layer = (A + 1) * width;
    const ll neg = -(1LL << 60);
    vector<ll> dp((R + 1) * layer, neg);
    auto id = [&](int r, int a, int b) { return r * layer + a * width + b; };
    for (int r = 0; r <= R; ++r) dp[id(r, A - r, B - r)] = 0;
    for (auto [c, u, v] : items) {
        // 所有转移只会减小坐标；正序原地更新不会重复使用商品。
        for (int r = 0; r <= R; ++r) {
            for (int a = 0; a + r <= A; ++a) {
                for (int b = 0; b + r <= B; ++b) {
                    ll cur = dp[id(r, a, b)];
                    if (cur == neg) continue;
                    if (r >= c) dp[id(r - c, a, b)] = max(dp[id(r - c, a, b)], cur + u + v);
                    if (a >= c && c > b) dp[id(r, a - c, b)] = max(dp[id(r, a - c, b)], cur + u);
                    if (b >= c && c > a) dp[id(r, a, b - c)] = max(dp[id(r, a, b - c)], cur + v);
                }
            }
        }
    }
    cout << *max_element(dp.begin(), dp.begin() + layer) << '\n';
}
```
