## 题目描述

Soso 有一个 $n$ 阶排列 $p$。Soso 将对这个排列做 $k$ 次 `std::next_permutation`，每做一次 `std::next_permutation` 就将当前排列累加到另外一个数组 $s$ 中。做完 $k$ 次操作后，Soso 想求出 $s$ 数组的具体数值。$n\leq 2\times 10^5, k\leq 10^{12}$。

## solution

### subtask 0

有各种奇怪的算法，如状压 dp 和各种枚举，根据算法正确性和时间复杂度丢失不同数量的分数。保证存在至少一种正确且与下文内容无关的算法。

### subtask 1

暴力模拟。

### subtask 2

欲将遍历所有 $n$ 阶排列并求累加和。因为 $p_i=j$ 的排列有 $(n-1)!$ 个，所以 $s_i=\sum_jj(n-1)!=n(n+1)/2\times (n-1)!$。

### subtask 3

**【这部分的式子推错了，正确的式子请参考代码和[官方题解（V 题）](https://www.luogu.com.cn/article/qcppummp)。】**

假如我们能求出字典序 $\leq p$ 的排列的累加和，这样以后只需要用所有排列的累加和减去之即可得到答案。

对于前者，考虑计算了 $=p$ 的排列以后，考虑一个排列 $q<p$。枚举 $q$ 是从 $p_i$ 开始 $q_i<p_i$ 的，前面的都相等。这样以后，对于 $j<i$ 的部分，贡献是 $s_j\gets p_j(n-i)!$。$j=i$ 的部分，贡献是 $s_i\gets \sum_{x\in p[i+1:n], x<p_i}x(n-i)!$。$j>i$ 的部分，贡献是 $s_i\gets \sum_{x\in p[i+1:n], x<p_i}(\sum_{j=i, p_j\neq x}^n)(n-i)!$。总之确定了 $q_i$ 以后，$q[i+1:n]$ 的部分就自由了，这样以后应用 subtask 2 的做法。

这里注意，因为答案不超过 $nk$ 即 $2\times 10^{18}$，同时过程中只有加减法与乘法，所以使用 `unsigned long long` 存储答案。因为答案不超过 `unsigned long long` 存储范围，所以最终输出的答案总与真实答案相符。

### subtask 4

假如 $n!\leq k$，那么将 $k$ 减去 $n!$，并将答案整体加上 subtask 2 的结论，这样以后转化为 subtask 3。若 $n$ 较大，不支持 $O(n^2)$ 的算法，那么可以将 subtask 3 中的计算式子转为被动形式，即钦定 $q[1...k-1]=p[1...k-1], q_k<p_k$，在 $s_i$ 处同时计算 $k<i, k=i, k>i$ 的答案并累加。可以使用线段树维护一些东西帮助快速计算。

### subtask 5

如果可以求出 Soso 最终得到的排列 $p$，那么我们应用 subtask 3 即可求出答案。考虑对排列 $p$ 求出其康托展开，一般来说，$<p$ 的排列数量为：
$$
\sum_{i=1}^ns_i(n-i)!
$$
其中 $s_i=\sum_{j>i}[p_j<p_i]$ 表示后面比 $p_i$ 小的数字个数。因为这个式子枚举了所有 $q<p$ 的 $p, q$ 第一位不同的地方，并直接计数钦定 $q$ 这一位小于 $p$，从而后面随意排列，乘上一个阶乘。

我们将 $s$ 数组拿出来，称作一个排列 $p$ 的**变进制数**表示。这是因为 $s$ 可以看做是一个高精度整数，最低位是 $s_n$，最高位是 $s_1$。然后**比较两个 $s$ 数组的结果，就等价于比较两个排列 $p$ 的结果**。因为 $s$ 保持 $s_i\leq n-i$ 即 $s_i<n-i+1$ 的性质，类似于进制的性质，这个进制不是固定的，所以叫变进制数。

变进制数表示的优势在于它支持加法，我们可以通过变进制数加法求的 Soso 最终得到的排列。考虑求出初始排列的 $p$ 的变进制数表示，然后给末位加上 $k$。接着从低位向高位考虑，如果 $s_i\geq n-i+1$，那么使 $s_i$ 减去 $n-i+1$，使 $s_{i-1}$ 加上 $1$。反复进行这个过程，不难发现这样就能求出最终排列的变进制数表示，因为我们确实以加法的形式跳过了 $k$ 个排列，做了 $k$ 次 `next_permutation`。

如果做完加法后发现 $s_0>0$，说明 $k\geq n!$，应用 subtask 4 的转换技巧去掉 $s_0$ 的影响。

然后考虑如何将变进制数转为排列。根据其定义，$s_i=\sum_{j>i}[p_j<p_i]$，我们维护一个集合 $S$ 初始 $=\{1, 2, \cdots, n\}$ 表示目前还剩下的数字个数。从高位向低位考虑，每次拿出 $S$ 中第 $s_i$ 小（最小是第 $0$ 小）的数字，声称它是 $p_i$，然后删除 $p_i$。这样以后因为 $s_i<n-i+1$，所以总能找到对应的 $p_i$。

从而，我们就得到了最终的排列。然后应用 subtask 3。

当然这个 subtask 以及下一个 subtask 不需要你对初始的 $p$ 干什么，你只需要将 $k-1$ 转为变进制数。

### subtask 6

使用线段树优化变进制数转排列（即逆康托展开）的过程。然后应用 subtask 4。

### subtask 7

最终算法的流程是：

1. 求出 $\leq p$ 的排列的累加和（应用 subtask 3）
2. 求出 $p$ 做 $k$ 次 `next_permutation` 后的排列 $q$（应用康托展开与 subtask 5）
3. 求出 $\leq q$ 的排列的累加和（应用 subtask 3）
4. 将第三步与第一步的结果相减，得到答案。

暴力的实现是 $O(n^2)$ 的。

### subtask 8

使用线段树优化以上过程（应用 subtask 4 与 6），得到 $O(n\log n)$ 的解法。

由于 $k$ 较小，排列的前 $n-16$ 位只会变化一次，所以可以对前 $n-16$ 位特殊处理，对后 $16$ 位使用 subtask 7 的算法。复杂度 $O(n+\operatorname{polylog}(k))$。

## 参考资料

<https://www.luogu.com.cn/article/vb1m6qp0>

## std

```cpp
#include <algorithm>
#include <cassert>
#include <cstdio>
#include <cstring>
#include <functional>
#include <vector>
using namespace std;
#ifdef LOCAL
#define debug(...) fprintf(stderr, ##__VA_ARGS__)
#else
#define debug(...) void(0)
#endif
typedef long long LL;
typedef unsigned long long ull;
template <int N>
struct segtree {
  ull ans[N << 2];
  void build(function<int(int)> f, int p, int l, int r) {
    if (l == r) return ans[p] = f(l), void();
    int mid = (l + r) >> 1;
    build(f, p << 1, l, mid);
    build(f, p << 1 | 1, mid + 1, r);
    maintain(p);
  }
  void maintain(int p) { ans[p] = ans[p << 1] + ans[p << 1 | 1]; }
  void setValue(int x, ull k, int p, int l, int r) {
    if (l == r) return ans[p] = k, void();
    int mid = (l + r) >> 1;
    if (x <= mid)
      setValue(x, k, p << 1, l, mid);
    else
      setValue(x, k, p << 1 | 1, mid + 1, r);
    maintain(p);
  }
  int getKth(ull k, int p, int l, int r) {
    if (l == r) return l;
    int mid = (l + r) >> 1;
    if (k <= ans[p << 1])
      return getKth(k, p << 1, l, mid);
    else
      return getKth(k - ans[p << 1], p << 1 | 1, mid + 1, r);
  }
  ull getRank(int x, int p, int l, int r) {
    if (l == r) return 0;
    int mid = (l + r) >> 1;
    if (x <= mid)
      return getRank(x, p << 1, l, mid);
    else
      return getRank(x, p << 1 | 1, mid + 1, r) + ans[p << 1];
  }
};
int n, p[200010];
ull ans[200010], fac[200010], s[200010], k;
segtree<200010> t, t2;
void calc(int k) {
  ull sum = 1;
  for (int i = n; i >= 1; i--) {
    // q[i] == p[i]
    ans[i] += sum * p[i] * k;
    debug("ans[%d] += %llu * %d * %d\n", i, sum, p[i], k);
    sum += fac[n - i] * s[i];
  }
  t.build([](int) -> int { return 1; }, 1, 1, n);
  t2.build([](int x) -> int { return x; }, 1, 1, n);
  sum = 0;
  for (int i = 1; i <= n; i++) {
    // q[i] < p[i]
    t.setValue(p[i], 0, 1, 1, n);
    t2.setValue(p[i], 0, 1, 1, n);
    ans[i] += sum * k;
    ull pre = t2.getRank(p[i], 1, 1, n);
    int pnum = t.getRank(p[i], 1, 1, n);
    ans[i] += pre * fac[n - i] * k;
    debug("i = %d, sum = %llu, pre = %llu, pnum = %d\n", i, sum, pre, pnum);
    debug("ans[%d] += (%llu + %llu * %llu) * %d\n", i, sum, pre, fac[n - i], k);
    if (i < n) {
      sum += (t2.ans[1] - pre + p[i]) * fac[n - i - 1] * pnum;
      sum += pre * fac[n - i - 1] * (pnum - 1);
    }
  }
}
int main() {
  scanf("%*d%d%llu", &n, &k);
  for (int i = fac[0] = 1; i <= n; i++) fac[i] = fac[i - 1] * i;
  for (int i = 1; i <= n; i++) scanf("%d", &p[i]);
  t.build([](int) -> int { return 0; }, 1, 1, n);
  for (int i = n; i >= 1; i--) {
    s[i] = t.getRank(p[i], 1, 1, n);
    t.setValue(p[i], 1, 1, 1, n);
  }
  calc(-1);
  s[n] += k;
  for (int i = n; i >= 1; i--) {
    if (s[i] <= n - i) break;
    int num = n - i + 1;
    s[i - 1] += s[i] / num;
    s[i] %= num;
  }
  for (int i = 1; i <= n; i++) {
    ans[i] += 1ull * n * (n + 1) / 2 * fac[n - 1] * s[0];
  }
  t.build([](int) -> int { return 1; }, 1, 1, n);
  for (int i = 1; i <= n; i++) {
    int x = t.getKth(s[i] + 1, 1, 1, n);
    p[i] = x;
    debug("%d, ", x);
    t.setValue(x, 0, 1, 1, n);
  }
  debug("\n");
  calc(1);
  for (int i = 1; i <= n; i++) printf("%llu\n", ans[i]);
  return 0;
}
```
