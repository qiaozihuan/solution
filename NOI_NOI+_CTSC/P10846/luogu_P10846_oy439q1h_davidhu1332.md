这里提供一个容易想到，且不用什么启发式合并的做法。

以下称“首选编程语言”为“颜色”。

首先考虑暴力。对于每个节点考虑枚举孩子的所有可能深度。

设当前考虑节点 $u$。

记 $a_x=a_u$ 的 $x$ 中，在 $u$ 子树内的节点的集合为 $D(u)$。记所有 $a_x=y$ 的 $x$ 组成的集合为 $T(y)$。记 $D(u)$ 中深度为 $c$ 的节点集合为 $d(u,c)$。记以 $u$ 为根的子树中，深度为 $c$ 的节点个数为 $s(u,c)$。

则 $u$ 的答案显然为 $\sum\limits_{c}\min(|T(a_u)|,|s(u,c)|)$，增量为 $\sum\limits_{c}\min(|T(a_u)|,|s(u,c)|)-|d(u,c)|$。

其中 $T(x)$ 可以预处理，而 $s(u,c)$ 和 $d(u,c)$ 可以通过预处理 DFN 序，然后在 DFN 序上二分解决。

暴力事件复杂度最坏 $O(n^2)$（一条链）。

然后我们针对一条链的情况进行优化。

剪枝一：注意到如果一个点 $u$ 存在一个祖先 $f$，使得 $a_u=a_f$，那么显然 $u$ 一定不比 $f$ 优，可以忽略不计。这样可以改善颜色数量较少时的链的情况。

剪枝二：我们发现剩余情况大多数因为访问了**不存在** $a_x=a_u$ 的深度导致遍历多了，于是可以限制只访问存在 $a_x=a_u$ 的深度，并且深度大于等于 $d_u$，小于等于 $\max d_u$。其中 $d_u$ 表示 $u$ 的深度，$\max d_u$ 表示以 $u$ 为根的子树的最大深度。

然后我们来尝试交一下……然后就发现[过了](https://www.luogu.com.cn/record/276360527)！

可以证明，时间复杂度为 $O(n\sqrt{n}\log{n})$。

:::info[时间复杂度的证明]{open}
考虑按照根号分治的方法分析复杂度。

对于所有颜色数量 $>\sqrt{n}$ 的点（不超过 $\sqrt{n}$ 个），由于有剪枝二，所以每个节点遍历的深度都不超过子树大小。而由于有剪枝一，所以每个可能更新的节点的子树是**互不相交**的，于是遍历深度个数不超过 $n$。所以总的时间复杂度为 $O(n\sqrt{n}\log{n})$。

对于所有颜色数量 $\leq\sqrt{n}$ 的点，由于有剪枝二，所以每个节点的所遍历的深度数量 $\leq\sqrt{n}$，于是总的时间深度遍历数量 $\leq n\sqrt{n}$，所以总的时间复杂度为 $O(n\sqrt{n}\log{n})$。

综上，时间复杂度为 $O(n\sqrt{n}\log{n})$，实际运行远比复杂度优。
:::

代码：

```cpp
#include <bits/stdc++.h>

using i64 = long long;
using VL = std::vector<i64>;
using VVL = std::vector<VL>;
auto& IG = std::ignore;
const i64 MAXN = 1e5 + 10;
i64 n, k, ar[MAXN], far[MAXN], dfn[MAXN], idx, dept[MAXN], siz[MAXN], maxd[MAXN];
std::map<i64, VL> pr[MAXN];
// dr[c][i] 表示颜色 c 的第 i 种可能深度
// vr[c][i] 表示深度恰好为 dr[c][i] 且颜色为 c 的节点的集合
VVL vr[MAXN];
VL dr[MAXN], cr[MAXN];
VL gr[MAXN];
// cnt[c] 表示当前节点 u 的祖先中颜色 c 的出现次数
i64 cnt[MAXN];
i64 maxn, res;

void dfs1(i64 u) {
    maxd[u] = dept[u];
    dfn[u] = ++idx;
    siz[u] = 1;
    for (i64 v : gr[u]) {
        dept[v] = dept[u] + 1;
        dfs1(v);
        siz[u] += siz[v];
        maxd[u] = std::max(maxd[u], maxd[v]);
    }
}

void update(i64 u) { // 对节点 u 更新答案
    i64 c = ar[u], dfnst = dfn[u], dfned = dfn[u] + siz[u] - 1;
    // stid 表示颜色 c 的可能深度数组中的开始位置，edid 表示结束位置
    i64 stid = std::lower_bound(dr[c].begin(), dr[c].end(), dept[u] + 1) - dr[c].begin();
    i64 edid = std::upper_bound(dr[c].begin(), dr[c].end(), maxd[u]) - dr[c].begin();
    // mx 表示参与项目的最大员工数，add 表示交换次数
    i64 mx = 1, add = 0;
    for (i64 i = stid; i < edid; ++i) {
        // cur 表示 |d(u, c)|，del 表示 min(|T(a[u])|, |s(u, c)|)
        i64 cur = std::upper_bound(vr[c][i].begin(), vr[c][i].end(), dfned) - 
                std::lower_bound(vr[c][i].begin(), vr[c][i].end(), dfnst);
        i64 del = std::min<i64>(vr[c][i].size(), // T(a[u])
                std::upper_bound(cr[dr[c][i]].begin(), cr[dr[c][i]].end(), dfned) - 
                std::lower_bound(cr[dr[c][i]].begin(), cr[dr[c][i]].end(), dfnst)); // |s(u, c)|
        add += del - cur;
        mx += del;
    }
    if (mx > maxn) {
        maxn = mx;
        res = add;
    }
    else if (mx == maxn) {
        res = std::min(res, add);
    }
}

void dfs2(i64 u) {
    if (!cnt[ar[u]]) { // 只更新不存在祖先 f 使得 a[f] = a[u] 的节点 u
        update(u);
    }
    ++cnt[ar[u]];
    for (i64 v : gr[u]) {
        dfs2(v);
    }
    --cnt[ar[u]];
}

void solve(void) {
    std::cin >> n >> k;
    for (i64 i = 1; i <= n; ++i) {
        std::cin >> ar[i];
        ++ar[i];
    }
    for (i64 i = 2; i <= n; ++i) {
        std::cin >> far[i];
        ++far[i];
        gr[far[i]].emplace_back(i);
    }
    dept[1] = 1;
    dfs1(1);
    // 预处理
    for (i64 i = 1; i <= n; ++i) {
        pr[ar[i]][dept[i]].emplace_back(dfn[i]);
        cr[dept[i]].emplace_back(dfn[i]);
    }
    // 将 map 放到数组中，加速
    for (i64 i = 1; i <= k; ++i) {
        for (auto it = pr[i].begin(); it != pr[i].end(); ++it) {
            dr[i].emplace_back(it->first);
            vr[i].emplace_back(it->second.begin(), it->second.end());
        }
    }
    // 将 DFN 排序，方便二分
    for (i64 i = 1; i <= k; ++i) {
        for (i64 j = 0; j < (i64) vr[i].size(); ++j) {
            std::sort(vr[i][j].begin(), vr[i][j].end());
        }
    }
    for (i64 i = 1; i <= n; ++i) {
        std::sort(cr[i].begin(), cr[i].end());
    }
    dfs2(1);
    std::cout << maxn << ' ' << res << '\n';
}

int main() {
    std::ios::sync_with_stdio(0);
    std::cin.tie(0);
    std::cout.tie(0);

    solve();

    return 0;
}
```
