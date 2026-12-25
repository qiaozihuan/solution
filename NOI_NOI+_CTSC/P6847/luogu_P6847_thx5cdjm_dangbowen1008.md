credits: [ZMQ_Ink65536](https://www.luogu.com.cn/user/1125291) 讲的一种与其他题解角度不同的做法，此处仅作记录。$\color{red}反悔贪心$。

----

考虑按照时间从早到晚采摘。在相同时刻成熟的果子，从深到浅进行采摘，因为越深对其他采摘的影响就越小。

假如我们想通过砍断与 $u$ 相连的边，在时刻 $d_u$ 采摘点 $u$ 上的果子。可如果存在一个祖先 $f$，他可以在之前被采摘（也就是 $d_f \le d_u$），且的确被采摘过，那说明 $u$ 为根的子树早在成熟前就被砍断过了，无法采摘。这时我们就要**反悔**我们之前采摘 $f$ 的决策，来采摘 $u$ 上的果子。

如果给定的树是一条链，我们就可以很标准地进行反悔：对于 $u$ 祖先中之前已被采摘的那个点 $f$，如果 $w_u>w_f$（因为**需要保证反悔之后会更好**），就去反悔 $f$，将答案加上 $w_u-w_f$ 作为净收益。

不过如果给定的是一棵一般树的话，我们就无法立刻判断采摘 $u$ 处的果子是否会使得大局变得更好了。如果之前就被采摘的祖先 $f$ 的价值很大（例如 $w_f = 3$），而当前子节点 $u$ 的价值较小（例如 $w_u = 2$），单靠 $u$ 自己去替换 $f$ 是亏本的；可如果因此直接丢弃 $u$，万一之后 $f$ 的另一个分支上又冒出一个与 $u$ 同时或更晚成熟的果子 $v$（$d_v \ge d_u,w_v = 2$），本来采摘 $u$ 和 $v$ （$2 + 2 > 3$）可以反悔掉 $f$，却因为 $u$ 被提前丢弃而错失最优解。

为了在树上多分枝的情况下判断反悔能否变得更好，我们对每个节点维护一个值 $\text{val}$。

如果未来的某个果子想要反悔掉祖先 $f$，它必然会同时反悔掉 $f$ 到根路径上的所有更浅的祖先。于是我们将 $\text{val}_f$ 定义为：在**已经摆平**了 $f$ 的所有祖先的前提下，**单单为了额外反悔 $f$ 这一个点，在 $f$ 的子树内部还需要再凑出多少价值才能回本**。如果 $f$ 处没有果子，定义 $\text{val}_f=0$。

在这个定义下，选择 $u$，也就是反悔 $u$ 的所有祖先所需的总代价，就恰好是路径上所有祖先的 $\sum \text{val}_f$。

当我们在 $d_u$ 时刻尝试采摘节点 $u$（价值 $w_u$）时：

首先，如果未来 $u$ 的后代想要反悔掉 $u$，需要额外付出 $w_u$ 的代价，因此先令 $\text{val}_u = w_u$。$u$ 作为 $f$ 的后代，未来 $f$ 的其他后代产生的收益如果想要超越 $f$，所需凑够的价值就可以降低。于是我们维护一个抵消额度 $r = w_u$，尝试用 $r$ **沿着 $u$ 到根的路径往上，逐个去抵消**被采摘的祖先的 $\text{val}_f$。

- 若 $\text{val}_f \le r$，说明 $u$ 只要付出 $\text{val}_f$ 的额度，就足够反悔 $f$，并稳赚不赔了。令 $r \leftarrow r - \text{val}_f, \text{val}_f \leftarrow 0$，拿着剩余的额度继续向更浅的祖先跳。
- 若 $\text{val}_f > r$，说明额度在 $f$ 这里被耗尽，令 $\text{val}_f \leftarrow \text{val}_f - r,r \leftarrow 0$，抵消结束。

为什么要自底向上去抵消？感性理解一下，越深的祖先 $f$ 管辖的子树越小，在 $f$ 子树内能和 $u$ 一起帮 $f$ 凑够 $\text{val}_f$ 的其他果子就越少，因此优先帮深层祖先减负总是更优的。

经过这一过程：

- 如果途中 $r$ 耗尽（即 $w_u \le\sum \text{val}_f$），说明采摘 $u$ 的收益还不足以弥补反悔这些祖先的损失，没有产生任何净收益。但 $w_u$ 已经**抵消了一部分**祖先的 $\text{val}_f$，降低了未来其他兄弟分支一起反悔该祖先的门槛。
- 如果到达根后 $r$ 仍有剩余（$w_u>\sum \text{val}_f$），说明 $w_u$ 自己就把所有祖先的 $\text{val}_f$ 减到 $0$ 了（回本了），还产生了净收益 $w_u-\sum \text{val}_f=r$。将 $r$ 累加到答案即可（同时不难发现，每次操作后整棵树所有节点的 $\sum \text{val}$ 恰好也净增了 $r$）。

这个过程是容易使用数据结构维护的。我们先用树链剖分将树上路径拆分成 $O(\log n)$ 条重链：

1. 用线段树维护重链上的区间 $\text{val}$ 之和。

   向上跳重链时，若当前重链的区间和 $\le r$，直接用懒标记将该区间全部置 $0$，并令 $r$ 减去区间和；若区间和 $> r$，则在线段树上从右往左（即从深到浅）二分找到恰好耗尽 $r$ 的祖先 $f$，将其下方的段置 $0$、单点扣除 $\text{val}_f$ 后结束跳链。得益于上述的等价性，我们无需额外维护答案，直接输出最终线段树根节点的总和即可。这也是 [ZMQ_Ink65536](https://www.luogu.com.cn/user/1125291) 采用的做法。

2. 逻辑优化一：

   注意到每个节点的 $\text{val}$ 只会在采摘时从 $0$ 变为正数**至多一次**；而在抵消过程中，除了最后一步耗尽 $r$ 的那个祖先外，其余被访问到的非零祖先都会被清零。均摊地，我们就不用线段树二分和懒标记了，如果右、左儿子区间和 $>0$ 就递归下去，暴力清空叶子节点即可。

3. 逻辑优化二：

   注意到上面的优化一本质相当于：在重链上从右往左跳过所有 $\text{val} = 0$ 的点，并定位下一个 $\text{val} > 0$ 的祖先。这个是啥？~~并查集！~~

   好吧其实并查集做不了，因为 $\text{val}$ 还可能会变成正数，不只是清零。但我们可以用 `std::set` 去维护所有 $>0$ 的祖先的 `dfn` 序，然后还是暴力修改，不断用 `upper_bound` 找到最深的、在集合内的祖先。

三个做法的时间复杂度都是 $O(n \log^2 n)$。

:::success[Code]
使用了 AI 优化代码风格。
```cpp
#include <iostream>
#include <vector>
#include <set>
#include <algorithm>
using namespace std;

using ll = long long;
constexpr int N = 1e5 + 5;

int n, m, k, fa[N], dep[N], siz[N], hson[N], top[N], dfn[N], id[N], tot;
vector<int> son[N];
ll val[N], ans;

struct Fruit {
    int u, d, w;
    bool operator<(const Fruit &o) const {
        return d != o.d ? d < o.d : dep[u] > dep[o.u];
    }
} a[N];

void dfs1(int u) {
    siz[u] = 1;
    for (int v : son[u]) {
        dep[v] = dep[u] + 1;
        dfs1(v);
        siz[u] += siz[v];
        if (siz[v] > siz[hson[u]]) hson[u] = v;
    }
}

void dfs2(int u, int t) {
    top[u] = t, id[dfn[u] = ++tot] = u;
    if (hson[u]) dfs2(hson[u], t);
    for (int v : son[u]) if (v != hson[u]) dfs2(v, v);
}

int main() {
    ios::sync_with_stdio(false), cin.tie(nullptr);
    cin >> n >> m >> k;
    for (int i = 2; i <= n; i++) cin >> fa[i], son[fa[i]].push_back(i);
    for (int i = 1; i <= m; i++) cin >> a[i].u >> a[i].d >> a[i].w;
    
    dfs1(1), dfs2(1, 1);
    sort(a + 1, a + 1 + m);

    set<int> s;
    for (int i = 1; i <= m; i++) {
        auto [u, d, w] = a[i];
        ll r = w;
        for (int x = fa[u]; x && r; x = fa[top[x]]) {
            while (r) {
                auto it = s.upper_bound(dfn[x]);
                if (it == s.begin() || *(--it) < dfn[top[x]]) break;
                int f = id[*it];
                ll del = min(r, val[f]);
                r -= del;
                if (!(val[f] -= del)) s.erase(it);
            }
        }
        val[u] = w, s.insert(dfn[u]), ans += r;
    }
    cout << ans << '\n';
}
```
:::
