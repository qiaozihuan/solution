## 思路

### 题目大意

有 $n$ 个纪念品，价格分别为 $a_i$。有 $m$ 张 VIP 优惠券，第 $j$ 张券的价格为 $b_j$，参数为 $c_j$。  
购买一张券后，下一次购买（无论是纪念品还是另一张券）的原价 $x$ 会变为 $\max(x - c_j, 0)$，即减免 $\min(c_j, x)$。  

优惠券必须立即使用（强制作用于下一件购买的物品），效果不能叠加。每件物品（包括每张券）最多购买一次。

你可以按任意顺序购买所有纪念品和任意张券（可以一张不买），目标是最小化总花费。

---

设所有纪念品价格总和为 $S = \sum a_i$。 

如果我们购买了若干张券，并安排了购买顺序，总实际花费可以表示为：

> 总花费 = 所有购买物品的原价总和（纪念品 + 购买的券） - 所有券带来的减免总额。

由于纪念品必须全部买下，而券可买可不买，为了最小化总花费，我们应最大化“净节省”，即：

$$
\text{净节省} = \sum_{\text{购买的券}} \big( \text{该券造成的减免} - \text{该券的价格} \big)
$$

其中减免是指该券作用于下一件物品时减少的金额。

因此，每张券相当于一个“折扣机会”，但它需要先付出成本 $b_j$，然后可以对下一件物品产生最多 $c_j$ 的减免。如果这张券作用于价格 $p$ 的物品上，则净收益为：

$$
\min(c_j, p) - b_j
$$

我们希望能安排一些券，使得总净收益最大，且每张券最多使用一次，每个物品最多被折扣一次（因为券的效果不能叠加，且一张券只能折扣一个物品）。

---

注意到：

- 券的折扣能力只由参数 $c_j$ 决定，与它自身价格 $b_j$ 无关（除了影响净收益）。
- 为了最大化收益，参数大的券应该优先用于价格高的物品，因为 $\min(c, p)$ 随 $p$ 递增。
- 购买一张券后，这张券本身的价格 $b_j$ 也可以被后续的券折扣，从而降低实际购买该券的成本。因此，券之间可以形成**折扣链条**。

例如，如果我们购买券 A，再购买券 B，那么 B 的价格可以被 A 减免；如果之后再购买纪念品，则纪念品可被 B 减免。这样，一个券的净收益不仅取决于它折扣了谁，还取决于它是否被前面的券折扣过。

---

### 贪心策略

将券按参数 $c$ 从大到小排序。维护一个可被折扣的物品价格集合（初始为所有纪念品的价格）。  
我们依次考虑每张券（按 $c$ 从大到小）：

1. 从集合中取出当前最大的价格 $p$。
2. 计算使用这张券折扣该物品的净收益：
   $$
   \text{gain} = \min(c, p) - b
   $$
3. 如果 $\text{gain} > 0$，则说明买这张券并折扣 $p$ 是有益的，我们执行该操作：
   - 从集合中删除 $p$；
   - 将 $b$ 插入集合（因为这张券本身的价格 $b$ 可以作为后续券的折扣对象）；
   - 累加净收益 $\text{save} \gets \text{save} + \text{gain}$。
4. 如果 $\text{gain} \le 0$，则不买这张券，也不进行任何操作（继续考虑下一张，尽管其 $c$ 更小，但可能因为新插入的 $b$ 较大而仍有收益，所以不提前跳出）。

最终最小总花费为：

$$
\text{ans} = S - \text{save}
$$

总时间复杂度： $O((n+m)\log n)$，可以通过。

## code

```cpp
#include <bits/stdc++.h>
using namespace std;
#define ll long long
int t;
void solve() {
    int n, m;
    cin >> n >> m;
    vector<ll> a(n), b(m), c(m);
    ll sum = 0;
    for (auto& i: a) cin >> i, sum += i;
    for (auto& i: b) cin >> i;
    for (auto& i: c) cin >> i;
    vector<pair<ll, ll>> v;
    for (int i = 0; i < m; i ++ ) v.push_back({c[i], b[i]});
    sort(v.rbegin(), v.rend());
    multiset<ll> heads;
    for (ll x: a) heads.insert(x);
    ll save = 0;
    for (auto [cv, bv]: v) {
        if (heads.empty()) break;
        ll max_price = *heads.rbegin();
        ll gain = min(cv, max_price) - bv;
        if (gain > 0) {
            auto it = heads.find(max_price);
            heads.erase(it);
            heads.insert(bv);
            save += gain;
        }
    }
    cout << sum - save << '\n';
}
int main() {
    ios::sync_with_stdio(0);
    cin.tie(0);
    cin >> t;
    while (t -- ) solve();
    return 0;
}
```

-Goodbye-
