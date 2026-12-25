> 给定若干次区间的插入与删除操作，对于所有值域内未被覆盖极长段 $i$，令 $len_i$ 为其长度；每次操作后询问 $\sum \frac {len_i\cdot (len_i-1)}2+len_i$。

来一点新奇的思路。假如你和我一样，很不幸地不知道维护最小值这个 trick，怎么解决这道题？

容易想到线段树维护节点内贡献和左侧、右侧极长未覆盖长度。加入区间是简单的：对于线段树上被完全覆盖的节点，更新其贡献为 $0$。依次 `pushup` 即可。

删除区间，对于被这段区间完全覆盖的节点，发现如果整体被覆盖次数减少 $1$，有可能出现新的、未被覆盖的点，如果暴力 check 左右儿子是否出现了这样的点并更新，复杂度就不太美观了。

故而对于一个节点，**将『完全覆盖它的区间』和『部分覆盖它的区间』分开考虑**，在维护该节点所有实时信息（记为 $s$）的同时，**维护另一份只考虑了『部分覆盖它地区间』的信息（记为 $s'$）**：

- 如果一个『部分覆盖它的区间』被删除：

  - 如果存在『完全覆盖它的区间』：$s$ 不变；向下修改儿子的 $s$，$s'$ 需要从儿子的 $s$ 更新。
- 如果一个『完全覆盖它的区间』被删除：

  - 如果还存在其他『完全覆盖它的区间』：$s,s'$ 都不变。
  - 如果不存在其他『完全覆盖它的区间』：用 $s'$ 更新 $s$。

这样就能 $O(q\log V)$ 解决上述问题。本方法较维护最小值的优势在于——似乎没有。想了许多种情况，它们大抵是等价的——且本方法更难写（哭）。

```cpp
#include <bits/stdc++.h>
const int maxn = 654205;
struct {
    int cnt;
    long long u, s;
    int l, r, lu, ru, ls, rs;
} t[maxn << 2];
#define lt (p << 1)
#define rt (lt | 1)
#define len(p) (t[p].r - t[p].l + 1)
void pushup(int p) {
    t[p].s = t[lt].u + t[rt].u + (long long)t[lt].ru * t[rt].lu;
    if (t[lt].lu == len(lt))
        t[p].ls = len(lt) + t[rt].lu;
    else
        t[p].ls = t[lt].lu;
    if (t[rt].ru == len(rt))
        t[p].rs = t[lt].ru + len(rt);
    else
        t[p].rs = t[rt].ru;
    if (!t[p].cnt)
        t[p].u = t[p].s, t[p].lu = t[p].ls, t[p].ru = t[p].rs;
    return;
}
void bld(int p, int l, int r) {
    t[p].l = l, t[p].r = r;
    if (l == r) {
        t[p].u = t[p].s = 1ll;
        t[p].lu = t[p].ru = t[p].ls = t[p].rs = 1;
        return;
    }
    int mid = (l + r) >> 1;
    bld(lt, l, mid), bld(rt, mid + 1, r);
    pushup(p);
    return;
}
void add(int p, int l, int r) {
    if (l <= t[p].l && t[p].r <= r) {
        ++t[p].cnt, t[p].u = 0ll, t[p].lu = t[p].ru = 0;
        return;
    }
    int mid = (t[p].l + t[p].r) >> 1;
    if (l <= mid)
        add(lt, l, r);
    if (r > mid)
        add(rt, l, r);
    pushup(p);
    return;
}
void rem(int p, int l, int r) {
    if (l <= t[p].l && t[p].r <= r) {
        if (!--t[p].cnt)
            t[p].u = t[p].s, t[p].lu = t[p].ls, t[p].ru = t[p].rs;
        return;
    }
    int mid = (t[p].l + t[p].r) >> 1;
    if (l <= mid)
        rem(lt, l, r);
    if (r > mid)
        rem(rt, l, r);
    pushup(p);
    return;
}
int main() {
    std::ios::sync_with_stdio(false);
    std::cin.tie(nullptr), std::cout.tie(nullptr);
    int n, q;
    std::cin >> n >> q;
    std::vector<int> a(n + 1);
    for (int i = 1; i <= n; ++i)
        std::cin >> a[i];
    int u = (n + 1) / 2;
    const int N = a[u];
    bld(1, 1, N);
    for (int i = 1; i < u; ++i)
        if (a[i] != a[n - i + 1])
            add(1, std::min(a[i], a[n - i + 1]) + 1, std::max(a[i], a[n - i + 1]));
    std::cout << t[1].u << '\n';
    for (int i, v; q--; ) {
        std::cin >> i >> v;
        if (a[i] != a[n - i + 1])
            rem(1, std::min(a[i], a[n - i + 1]) + 1, std::max(a[i], a[n - i + 1]));
        a[i] = v;
        if (a[i] != a[n - i + 1])
            add(1, std::min(a[i], a[n - i + 1]) + 1, std::max(a[i], a[n - i + 1]));
        std::cout << t[1].u << '\n';
    }
    return 0;
}
```
