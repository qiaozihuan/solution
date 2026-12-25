[推销博客](https://www.segcat.moe/OI/solution/csp-s-2026/t3-p17833-migrate/)

upd 2026/11/02: 完善表述，同时增加了代码

考场上因为在此题浪费（不知道自己在做什么然后发呆）了过长时间（1.5h+）导致 T4 有思路调不出来了（悲）。

感觉此题难度在蓝，没有紫。

以下思路为口胡，证明从简。

考虑题目中 $(u,v)$ 恰好有两条路径时其有什么性质。可以发现这两条路径一定恰好有一个位置不同。

> 如果有两个不同位置，例如 $a\to b\to\cdots\to c\to d$ 和 $a\to b'\to\cdots\to c'\to d$，那么 $a\to b'\to\cdots\to c\to d$ 和 $a\to b\to\cdots\to c'\to d$ 也是合法方案。

考虑这两个不同的位置有什么性质，发现它们一定是相邻的。

> 如果两个位置不相邻，例如 $a<b<b'<c$ 这几个点有合法路径 $a\to b\to c$ 和 $a\to b'\to c$ 且 $b$ 和 $b'$ 中间还有一个 $e$，那么 $a\to e\to c$ 也是合法路径。

由此，合法的点对 $(u,v)$ 之间的路径一定包含 $a<b<b+1<c$，$a\to b\to c$ 与 $a\to b+1\to c$ 这样的子结构。$a$ 左侧的部分从 $u$ 开始到 $a$ 一定每一步都向右跳最大值，$c$ 右侧的部分从 $v$ 开始到 $c$ 一定每一步都向左跳最小值。

考虑枚举 $b$ 来统计答案，下记 $pe_i$ 表示 $i$ 向前能跳到的最远点，$ne_i$ 表示 $i$ 向右能跳到的最远点，$cpe_i$ 表示 $pe_j=i$ 的 $j$ 的数量，$cne_i$ 表示 $ne_j=i$ 的 $j$ 的数量。

显然 $b$ 首先应该满足 $1<b<b+1<n\land ne_b>b+1\land pe_{b+1}<b$。

接下来需要确定合法的 $(u,v)$ 对数。可以发现 $u$ 和 $v$ 之间仅通过 $b,b+1$ 产生联系，所以 $u$ 和 $v$ 的合法性是独立的，只需要分别求出 $u$ 和 $v$ 的合法个数再乘起来就行了。

考虑 $a$ 和 $c$ 的取值。$a$ 只可能是位于 $[pe_{b+1},b)$ 且 $ne_a=b+1$ 的数；$c$ 只可能是位于 $(b,ne_b]$ 且 $pe_c=b$ 的数。可以发现除了 $u=a$ 的情况外 $a$ 一定等于 $pe_{b+1}$，同理除了 $v=c$ 的情况外 $c$ 一定等于 $ne_b$。

$u=a$ 的情况数即为 $cne_{i+1}$，接下来考虑 $a=pe_{b+1}\land u<a$ 的 $u$ 的个数。

这些 $u$ 通过若干次**尽力**（每次跳最远）跳跃后到达 $a$，并且**只能**通过 $a$ 到达 $b$ 和 $b+1$。如果 $pe_b<pe_{b+1}$，那么 $u$ 可以沿 $u\to pe_b\to b$ 的路径跳，这形成了一条新的路径，因此存在合法的 $u$ 需要 $pe_b=pe_{b+1}=a$。

如果存在合法 $u$，考察 $u\longrightarrow a$ 的路径 $u\to p_1\to p_2\to\cdots\to p_k=a$，可以发现对于任意 $i\in[1,k)$，一定满足 $ne_{p_i}=p_{i+1}\land pe_{p_{i+1}}=pe_{p_i}$。否则一定存在一条新的路径，证明可以讨论哪一个式子不满足得到，此处略去。

注意 $u$ 和 $p_1$ 只需要满足 $ne_u=p_1$ 而不需要满足 $pe_{p_1}=u$，因为 $u$ 不可能到达 $pe_{p_1}$，其对路径没有影响。

于是就可以从 $a$ 开始向左跳找到所有的 $w=p_1$，直到 $ne_{pe_w}\not=w$ 才停止，这一部分 $u$ 的个数就是 $cne_w$ 之和。

$v$ 的个数寻找完全相同，同样分为 $v=c$ 和 $v>c$ 两种情况即可，此处不再赘述。

此时时间复杂度是 $\mathcal O(n^2)$ 的，但是只需要令 $f_i$ 和 $g_i$ 分别表示 $w=i$ 向左开始扩展能扩展到的点的个数（合法 $w$ 的 $cne_w$ 之和），和从 $i$ 开始向右扩展能扩展到的点的个数（同理），就可以把回答一个 $(b,b+1)$ 做到 $\mathcal O(1)$。$f$ 和 $g$ 是 $\mathcal O(n)$ 扫一遍容易求到的。

这样这道题就做完了。求 $pe,ne$ 可以用双指针做到 $\mathcal O(n)$，这样总时间复杂度是 $\mathcal O(n)$ 的。

别看上面分析了那么长，代码实际上非常简短（来自考后复原）：

```cpp
#include <cassert>
#include <cstdint>
#include <iostream>

using namespace std;

#define il inline
#define cstex constexpr
#define endl '\n'
#define frer(filename) assert(freopen(filename, "r", stdin))
#define frew(filename) assert(freopen(filename, "w", stdout))

using ll = int64_t;

cstex int N = 2e6, XN = N + 10;
int kase, T, n; ll d, a[XN]; int pe[XN], ne[XN], cpe[XN], cne[XN]; ll f[XN], g[XN], ans;

int main() {
    // frer("migrate.in"), frew("migrate.out");
    ios::sync_with_stdio(false), cin.tie(nullptr);
    for (cin >> kase >> T; T --> 0; ) {
        cin >> n >> d, ans = 0;
        for (int i = 1; i <= n; i++) cin >> a[i], cpe[i] = cne[i] = 0;
        // 双指针预处理 pe 和 ne
        for (int i = 1, j = 1; i <= n; i++) { while (j < n && a[j + 1] - a[i] <= d) j++; ne[i] = j; }
        for (int i = 1, j = 1; i <= n; i++) { while (a[i] - a[j] > d) j++; pe[i] = j; }
        // 计算 cpe 和 cne
        for (int i = 1; i <= n; i++) ++cpe[pe[i]], ++cne[ne[i]];
        // 递推计算 f 和 g
        for (int i = 1; i <= n; i++) f[i] = pe[i] < i && ne[pe[i]] == i ? f[pe[i]] + cne[i] : cne[i];
        for (int i = n; i >= 1; i--) g[i] = ne[i] > i && pe[ne[i]] == i ? g[ne[i]] + cpe[i] : cpe[i];
        for (int i = 2; i + 1 < n; i++) if (ne[i] > i + 1 && pe[i + 1] < i) {
            // 这里的 i 代表分析中的 b，u 代表 a，v 代表 c
            int u = pe[i + 1], v = ne[i], cl, cr;
            // 这里就是上面分析出来的两个条件合起来，如果存在第二种情况的 u/v 就加上 f[a]/g[c]
            if (ne[u] == i + 1 && pe[i] == u) cl = f[u] + cne[i + 1]; else cl = cne[i + 1];
            if (pe[v] == i && ne[i + 1] == v) cr = g[v] + cpe[i]; else cr = cpe[i];
            ans += ll(cl) * cr; // 乘法原理计数
        }
        cout << ans << endl;
    }
    return 0;
}
```
