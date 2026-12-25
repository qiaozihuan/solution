弱 DP 选手瑟瑟发抖题。考察了大胆猜测、谨慎证明的能力。

先考虑确定了哪些手写哪些用 AI 之后怎么做。

显然的，把用 AI 的排在前面，用手写的放最后，因为这样手写任务的 $B_i$ 不会对 AI 任务造成影响。

AI 任务按 $B_i$ 从小到大排列，因为这样能让更大的 $B_i$ 贡献的次数更少。

然后发现，可能需要 DP 来处理选哪些 AI 哪些手写的方案。

朴素的，设 $f_i$ 表示选择了 $i$ 个任务用 AI，能够做到的最小代价。为了转移方便，我们可以按照 $B_i$ 从大到小考虑每个任务。

新查看一个任务 $(B_i,A_i)$ 的时候，我们尝试更新所有的 $f_j$。由于 $B_i$ 是降序考虑的，所以当前任务如果选择成为 AI 任务的话，肯定是插入到 AI 任务的第一个，转移即为 $f_j=\min(f_j,f_{j-1}+j\times B_i-A_i)$。

这样转移是类似背包的，复杂度 $O(n^2)$，不能接受。

这个优化还是挺难的。

考虑每次都有哪些 $f_j$ 会被更新。

发现更新条件为 $f_{j}>f_{j-1}+j\times B_i-A_i$，移项得 $f_{j}-f_{j-1}-j\times B_i>-A_i$。

观察到 $B_i$ 是递减的，我们大胆猜测，$f_j-f_{j-1}-j\times B_i$ 是递增的！

这听起来就很瞎猜，但是其实可以证一下。

要证：

$$f_j-f_{j-1}-j\times B_i-(f_{j-1}-f_{j-2}-(j-1)\times B_i) \geq 0$$

即证：

$$f_j-f_{j-1}-(f_{j-1}-f_{j-2}) \geq B_i$$

令 $c_j = f_j-f_{j-1}$，即证 $c_j-c_{j-1}\geq B_i$。然后，你发现卡住了。

为什么卡住呢？那是因为，$f_j$，或者说 $c_j$ 是依赖前面的轮次的，所以我们需要类似归纳地证明。

考虑当 $i \leq 1$ 的时候，$f$ 只有一项，天然满足了结论。

之后对于第 $i$ 轮来说，假设上一轮是满足 $c_j-c_{j-1} \geq B_{i-1}$ 的（注意 $B_{i-1}\geq B_i$），那么一定存在某个分界点 $p$，使得 $j\geq p$ 时，$f_j$ 都被更新。那么：

分界点 $p$ 满足，$c_p \geq p\times B_i-A_i$。

$j<p$：保持原来的 $f_j$。

$j > p$：$f_{j-1}+j\times B_i-A_i\to f_j$，那么就有：

$f_j-f_{j-1}=f_{j-1}+j\times B_i-A_i-f_{j-2}-(j-1)B_i+A_i=f_{j-1}-f_{j-2}+B_i$。

在 $j=p$ 处，由于 $f_{p-1}$ 未被改变，所以 $f_p-f_{p-1}=f_{p-1}+p\times B_i-A_i=p\times B_i-A_i$。

将 $f_{j}-f_{j-1}$ 用 $c_j$ 表示。原来的 $c_1,c_2,\ldots,c_{i-1}$ 就变为了 $c_1,c_2,\ldots,p\times B_i-A_i,c_{p}+B_i,c_{p+1}+B_i,\ldots,c_{i-1}+B_i$，一共 $i$ 项。

- 对于 $p$ 前面的一些项，$c_j-c_{j-1}=B_{i-1}\geq B_i$，满足限制。

- 对于 $p\times B_i - A_i$ 两侧：

  由于 $p$ 是第一个满足 $c_p \geq p \times B_i-A_i$ 的位置，所以 $c_{p-1} \leq (p-1) \times B_i-A_i$。

  那么 $p\times B_i-A_i-c_{p-1}\geq p\times B_i-A_i-[(p-1)\times B_i-A_i]=B_i$。满足限制

  同样的，因为 $c_p\geq p\times B_i-A_i$，所以 $c_p+B_i-(p\times B_i-A_i)=c_p-p\times B_i+A_i+B_i > B_i$。

- 对于后面的项，$c_j+B-(c_{j-1}+B)=c_j-c_{j-1}$，由于上一轮满足 $c_j-c_{j-1}\geq B_{i-1},B_{i-1}\geq B_{i}$，所以 $c_j-c_{j-1}\geq B_i$。

那么所有地方都满足限制，归纳证明得证。

这样我们就知道了，每次用 $(B_i,A_i)$ 更新，相当于对差分数组 c 在某个位置插入一个值，然后把这个值的后缀都加上一个值。这个可以用平衡树维护。

这样就做完啦～

可能文中有一些的地方的大于、大于等于、小于、小于等于不是很严谨。但是其实是没关系的，因为 $\min$ 在等于的时候也可以更新。

代码中用 FHQ Treap 实现。

简单说一下是怎么实现的，用隐式 FHQ 维护序列，然后用懒标记实现对后缀的修改。至于答案的统计，在树上二分，求 $\sum_{i=1}^{x}c_i$，也就是 $f_x$ 的最小值即可。

::::success[代码]
```cpp
#include <bits/stdc++.h>
#define For(i, j, k) for (int i = j; i <= k; ++ i)
#define Rof(i, j, k) for (int i = j; i >= k; -- i)
#define eb emplace_back
using namespace std;
using ll = long long;
using db = double;
using vi = vector<int>;
const int N = 2e5 + 10;
mt19937 rnd(122409);
struct Seq_FHQ {
    int tot = 0, rt = 0;
    int ls[N], rs[N], siz[N], pri[N];
    ll val[N], tag[N], sum[N];
    int newnode(ll v) {
        tot ++ ;
        ls[tot] = rs[tot] = 0, siz[tot] = 1;
        val[tot] = sum[tot] = v;
        tag[tot] = 0;
        pri[tot] = rnd();
        return tot;
    }
    void push_up(int u) {
        siz[u] = siz[ls[u]] + siz[rs[u]] + 1;
        sum[u] = sum[ls[u]] + val[u] + sum[rs[u]];
    }
    void add_tag(int u, ll d) {
        if (!u) return;
        val[u] += d, tag[u] += d, sum[u] += d * siz[u];
    }
    void push_down(int u) {
        if (u && tag[u]) {
            add_tag(ls[u], tag[u]);
            add_tag(rs[u], tag[u]);
            tag[u] = 0;
        }
    }
    void split(int u, int k, int &a, int &b) {
        a = b = 0;
        if (!u) return;
        push_down(u);
        if (siz[ls[u]] >= k) b = u, split(ls[u], k, a, ls[u]), push_up(b);
        else a = u, split(rs[u], k - siz[ls[u]] - 1, rs[u], b), push_up(a);
    }
    int merge(int a, int b) {
        if (!a || !b) return a + b;
        if (pri[a] < pri[b]) {
            push_down(a);
            rs[a] = merge(rs[a], b);
            push_up(a);
            return a;
        }
        push_down(b);
        ls[b] = merge(a, ls[b]);
        push_up(b);
        return b;
    }
    int getlim(int u, int tar, ll x, ll y) {
        if (!u) return 0;
        push_down(u);
        int lf = siz[ls[u]], j = tar + lf + 1;
        if (val[u] > j * y - x) return getlim(ls[u], tar, x, y);
        return lf + 1 + getlim(rs[u], j, x, y);
    }
    ll getsum(int u) {
        if (!u) return 0;
        push_down(u);
        if (val[u] >= 0) return getsum(ls[u]);
        return sum[ls[u]] + val[u] + getsum(rs[u]);
    }
} tr;
int n, a[N], b[N], id[N];
int main() {
    ios::sync_with_stdio(0);
    cin.tie(0), cout.tie(0);
    cin >> n;
    ll ans = 0;
    For (i, 1, n) cin >> a[i], ans += a[i];
    For (i, 1, n) cin >> b[i];
    For (i, 1, n) id[i] = i;
    sort(id + 1, id + 1 + n, [](int x, int y){ return b[x] > b[y]; });
    For (i, 1, n) {
        int x = id[i];
        int p = tr.getlim(tr.rt, 0, a[x], b[x]);
        int L, R;
        tr.split(tr.rt, p, L, R);
        tr.add_tag(R, b[x]);
        tr.rt = tr.merge(tr.merge(L, tr.newnode((ll)(p + 1) * b[x] - a[x])), R);
    }
    cout << ans + tr.getsum(tr.rt) << '\n';
    return 0;
}
```
::::
