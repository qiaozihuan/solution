回顾一颗最大值笛卡尔树的性质：

- 一颗子树内的下标是连续的。

- 父节点的权值大于儿子节点。

建出这样的笛卡尔树。我们发现对于一对 $(i, j)$，该区间内的最大值点取在同时包含 $i, j$ 的最小子树的根节点上，即 $\text{lca}(i, j)$。因此条件转换为 $a_ia_j \le a_{\text{lca}(i, j)}$。

考虑枚举 $x = \text{lca}(i, j)$，我们有如下情况：

- $x = \text{lca}(x, x)$，即 ${a_x}^2 \le a_x \Rightarrow a_x \le 1$，故 $a_x = 1$。

- $x = \text{lca}(x, y), y \in \text{subtree}(x)$，即 $a_xa_y \le a_x \Rightarrow a_y \le 1$，故 $a_y = 1$。

- $x = \text{lca}(y, z)$，$y, z$ 分别在 $x$ 的左、右子树。

前两种情况我们可以合并统计，记录一颗子树内 $1$ 的数量并累加。

对于第三种情况，假设我们在 $x$ 的左子树内枚举 $y$，那么需要统计右子树内满足 $\le \lfloor \frac{a_x}{y}\rfloor$ 的 $z$ 数量。回顾一下，我们需要支持：

- 插入 $(a_i, i)$。

- 查询 $\le x$ 的元素数量。

那我们可以使用 `__gnu_pbds` 内置的平衡树去维护它。

但是这样的时间复杂度最坏是 $O(n^2\log n)$ 的，所以我们考虑启发式合并，维护 $to_x$ 表示以 $x$ 为根的子树被合并到了哪个元素个数较多的平衡树中。然后把较小的子树合并到大的子树中。最后别忘了把当前枚举的 $x$ 也合并进去。

总的时间复杂度 $O(n \log^2 n)$，代码挺好写。

```cpp
/*
 * author: LostKeyToReach
 * created time: 2026-03-02 22:45:46
 */
#include <bits/stdc++.h>
#include <ext/pb_ds/assoc_container.hpp>
#include <ext/pb_ds/tree_policy.hpp>
#define int long long
#define vi std::vector<int>
#define eb emplace_back
using ll = long long;
using pii = std::pair<int, int>;
#define all(x) (x).begin(),(x).end()
#define sz(x) ((int)(x).size())
#define chkmax(x, y) x = std::max(x, y)
#define chkmin(x, y) x = std::min(x, y)
int fio = (std::cin.tie(0)->sync_with_stdio(0), 0);
constexpr int N = 5e5 + 5;
int n, a[N], lc[N], rc[N], fa[N], ans, one[N], to[N];
using namespace __gnu_pbds;
using T = tree<pii, null_type, std::less<pii>, rb_tree_tag, tree_order_statistics_node_update>;
T tr[N], tmp;
// ai * aj <= max a_{i..j}
// ai * aj <= a_{lca(i, j)}
void dfs(int x) {
    if (!x) return ;
    dfs(lc[x]), dfs(rc[x]);
    one[x] = one[lc[x]] + one[rc[x]] + (a[x] == 1);
    ans += one[x];
    int y = to[lc[x]], z = to[rc[x]];
    to[x] = x;
    if (y && sz(tr[y]) > sz(tr[to[x]])) to[x] = y;
    if (z && sz(tr[z]) > sz(tr[to[x]])) to[x] = z;
    if (lc[x] && rc[x]) {
        if (sz(tr[y]) < sz(tr[z])) std::swap(y, z);
        to[x] = y;
        for (auto& [v, id] : tr[z])
            ans += tr[y].order_of_key({a[x] / v + 1, -1});
        for (auto& v : tr[z]) tr[y].insert(v);
        tr[z].swap(tmp = T());
    }
    if (to[x] != x) {
        for (auto& v : tr[x]) tr[to[x]].insert(v);
        tr[x].swap(tmp = T());
    }
    tr[to[x]].insert({a[x], x});
}
int32_t main() {
    std::cin >> n;
    for (int i = 1; i <= n; ++i)
        std::cin >> a[i];
    std::stack<int> s;
    for (int i = 1; i <= n; ++i) {
        int lst = 0;
        while (!s.empty() && a[s.top()] < a[i])
            lst = s.top(), s.pop();
        if (!s.empty()) rc[fa[i] = s.top()] = i;
        if (lst) lc[fa[lst] = i] = lst;
        s.emplace(i);
    }
    int rt = -1;
    for (int i = 1; i <= n; ++i) if (!fa[i])
        rt = i;
    dfs(rt), std::cout << ans << "\n";
}
```
