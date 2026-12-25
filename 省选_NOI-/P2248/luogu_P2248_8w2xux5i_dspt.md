显然动态规划，于是有算法 1：

记 $f_i$ 为将 $1\sim i$ 分成若干段后得到的**最小代价**，转移简单，但要先处理一下不能分为一段的数对。

记 $b_i$ 为**与 $i$ 不能分为一段的数的最大下标**，则对于 $p,q(p<q)$，$b_q=\max(b_q,p)$。

观察得到性质：若 $b_i<b_{i-1}$，则 $i-1,b_{i-1}$ 不能划为一段，$i,b_i$ 不能划为一段。但如果此时 $i$ 与 $b_i+1$ 划为一段，那么 $b_i-1$ 与 $i-1$ 也会被划分为同一段（因为 $b_i-1\leqslant b_{i-1}$），于是可以在处理完输入之后进行一个**前缀和**，使 $b_i=\max(b_i,b_{i-1})$。

考虑转移，枚举与 $i$ 在同一段的**段首 $j$ **即可，因为需要快速得到最大最小值，所以用 **RMQ** 预处理最值。状态转移方程：

$f_i=\min(f_{j-1}+s(\text{getmax}(j,i)-\text{getmin}(j,i)))+k(b_i<j\leqslant i)$

时间复杂度：$O(n^2\log n)$，空间复杂度：$O(n\log n)$，可以获得 $30$ 分。

---

算法 2：发现有 $m=0$ 和 $s=0$ 两档部分分，有很多做法。

结合算法 1 和数据点分治，可以获得 $70$ 分。

---

考虑对算法 1 进行优化，得到算法 3：

观察状态转移方程，考虑 $i\rightarrow i+1$ 的过程：发现 $f_j$ 是不会变的，对于每一个 $j$，$\text{getmin}$ 和 $\text{getmax}$ 则会改变。

什么时候改变呢？是在 $a_{i+1}<\text{getmin}(j,i)$ 或者 $a_{i+1}>\text{getmax}(j,i)$ 的时候。

并且可以发现，在 $i\rightarrow i+1$ 的时候，如果改变，只有**连续的右端点为 $i$ 的区间**发生改变。也就是说，改变会是这样的形式：

$\text{getmin}(j,i+1)=a_{i+1}(p\leqslant j\leqslant i+1),\text{getmin}(j,i+1)=\text{getmin}(j,i)(1\leqslant j<p)$ 或

$\text{getmax}(j,i+1)=a_{i+1}(p\leqslant j\leqslant i+1),\text{getmax}(j,i+1)=\text{getmax}(j,i)(1\leqslant j<p)$

其中 $p$ 是从左到右第一个 $\text{getmin}$ 或 $\text{getmax}$ 改变的位置，$p$ 显然满足 $a_{p-1}\leqslant a_{i+1}$ 或 $a_{p-1}\geqslant a_{i+1}$，这样 $p-1$ 所在的区间才能不改变。

因为要找到第一个 $a_{p-1}\leqslant a_{i+1}$ 或者 $a_{p-1}\geqslant a_{i+1}$，所以要维护一个单调的序列。这个序列要满足可以实现快速查找，并且可以使序列尾部的数弹出，想到**单调栈**。

对于 $\text{getmin}$ 维护一个**单调递增的单调栈**，对于 $\text{getmax}$ 维护一个**单调递减的的单调栈**。栈里每个节点维护一段区间 $[l,r]$ 和该区间上的最值，这里 $r$ 其实可以省略，维护 $\{l,v\}$ 即可。为了方便，就可以在单调递增的单调栈栈底放入 $\{0,0\}$，在单调递减的单调栈栈底放入 $\{\inf,0\}$。如果 $i\rightarrow i+1$ 时单调栈变得不单调了，那就在单调栈上弹出栈底，对**区间最值**进行**修改**。

对于**区间最值**的**区间修改**，这就要引出本题的第二个数据结构：如何操作已经写在上面的式子里了，要维护区间修改，可以用**线段树**。

到这里，梳理一下：用**单调栈**维护**区间最值的修改**，得知修改后，在**线段树**上进行操作，线段树结点上存**区间最值**。为了更方便，线段树上可以不存区间最值，直接存 $s(\text{getmax}-\text{getmin})$。区间 $[j,j]$ 存 $s(\text{getmax}(j,i)-\text{getmin}(j,i))$。

理清了修改操作，再来看查询操作，得知最值，怎么更快转移？此时转移方程变为：

$f_i=\min(f_{j-1}+\text{query}[j,j])+k(b_i<j\leqslant i)$

不如直接把 $f_{j-1}$ 放入线段树里，线段树区间 $[j,j]$ 存 $f_{j-1}+\text{query}[j,j]$。同时放入 $b_i$ 的限制，则 $f_i=\text{query}[b_i+1,j]+k$，线段树节点存**区间最小值**。

这里有特殊情况：$b_i=i-1$，则 $f_i$ 只能为 $f_{i-1}+k$。

修改操作：每个区间再单调栈中只会进出一次，查询对于每个 $i$ 只会进行一次。

时间复杂度：$O(n\log n)$，空间复杂度：$O(n)$，可以获得 $100$ 分。

---

代码：

```cpp
#include <stdio.h>
typedef const int ci; typedef long long ll; ci _(100001);
ll f[_], t[_ << 2], c[_ << 2];
int a[_], b[_], d0[_][2] = {-1}, d1[_][2] = {_}, L[_ << 2], R[_ << 2];
#define lc p << 1
#define rc p << 1 | 1
ll min(const ll i, const ll j) { return i < j ? i : j; }
void build(ci p, ci l, ci r)
{
    if ((L[p] = l) == (R[p] = r)) return;
    ci m(l + r >> 1); build(lc, l, m); build(rc, m + 1, r);
}
void spread(ci p)
{
    if (t[p])
	{
        c[lc] += t[p]; c[rc] += t[p]; t[lc] += t[p]; t[rc] += t[p]; t[p] = 0;
	}
}
void modify(ci p, ci l, ci r, const ll v)
{
    if (l <= L[p] & R[p] <= r) { c[p] += v; t[p] += v; return; } spread(p);
    if (l < L[rc]) modify(lc, l, r, v); if (r > R[lc]) modify(rc, l, r, v);
    c[p] = min(c[lc], c[rc]);
}
ll query(ci p, ci l, ci r)
{
    if (l <= L[p] & R[p] <= r) return c[p]; ll m(1e10); spread(p);
    if (l < L[rc]) m = min(m, query(lc, l, r)); if (r > R[lc]) m = min(m, query(rc, l, r));
    return m;
}
int main()
{
    int n, m, k, s, t0(0), t1(0); scanf("%d%d%d%d", &n, &m, &k, &s);
    for (int i(1); i <= n; ++i) scanf("%d", &a[i]); build(1, 1, n);
    while (m--)
    {
        int p, q; scanf("%d%d", &p, &q);
        if (p > q) p ^= q ^= p ^= q; if (p > b[q]) b[q] = p;
    }
    for (int i(1); i <= n; ++i) if (b[i - 1] > b[i]) b[i] = b[i - 1];
    for (int i(1), p(1); i <= n; ++i, p = i)
	{
        #define e0 d0[t0]
        #define e1 d1[t1]
        while (e0[0] > a[i]) modify(1, e0[1], p - 1, (ll)s * (e0[0] - a[i])), p = e0[1], --t0;
        if (e0[0] ^ a[i]) ++t0, e0[0] = a[i], e0[1] = p;
        p = i; f[i] = f[i - 1];
        while (e1[0] < a[i]) modify(1, e1[1], p - 1, (ll)s * (a[i] - e1[0])), p = e1[1], --t1;
        if (e1[0] ^ a[i]) ++t1, e1[0] = a[i], e1[1] = p;
        if (b[i] < i - 1) f[i] = min(f[i], query(1, b[i] + 1, i - 1));
        modify(1, i, i, f[i - 1]); f[i] += k;
    }
	return !printf("%lld\n", f[n]);
}
```
