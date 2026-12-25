最后犯蠢了，所以看了 hs_black 老师的题解。

这种新式排序问题的核心在于找排序方法的性质。

首先离散化一下，参考 [Ynoi 2016] 掉进兔子洞。

一开始并没有什么思路，简单地画一画，在进行若干尝试后，只能得到一些错误的结论，而且都和题目的形式没有什么关系。

进行一些别的尝试，我们去关注怎样的 $x,x+1$ 之间会有分割点。要注意到，在 $x,x+1$ 这个分割点出现之前就有的分割点并不影响我们关注的 $x,x+1$，于是 **成为分割点的条件是相对独立的**。

那么看一看 $x$ 之后的这个分割点。它要求 $[1,x]$ 内的元素都在下标 $[1, x]$ 的范围内，于是对于下标 $>x$ 的，值域为 $[1, x]$ 的元素，它前面一定有比它大的，根据冒泡排序的过程，可以发现它们的下标每次减 $1$。于是 $x$ 之后出现分割点的时间 $tim_x$ 就是 $\max(1, mxp-x)$，其中 $mxp$ 是值域在 $[1, x]$ 内的元素的最大下标。这里和 $1$ 取 $\max$ 是因为我们不认为一开始就存在这个分割点。这是为了方便后面的计算。

然后考虑计算。我犯蠢的一个点是，上来就认为 $\mathrm{len}(A)$ 这个东西肯定没法转化，所以只能直接算。于是可以类似 NOIP 积木大赛 那个题的暴力做法，每次分治下去计算。比较蠢。

事实上这个贡献的形式可以转化为每个点被计算的次数。对于点 $x$，显然 $\max(tim_{x-1}, tim_x)$ 次后两边都是分割线，停止递归。于是 $x$ 的贡献就是这个。

时间复杂度 $\mathcal O(n\log n)$，瓶颈在一开始的排序离散化·。

```cpp
#include <bits/stdc++.h>
#define pb emplace_back
#define fir first
#define sec second

using i64 = long long;
using pii = std::pair<int, int>;

constexpr int maxn = 1e5 + 5;
int n, a[maxn], tim[maxn], ord[maxn], mxp;

void chkmax(int& x, int y) { if (y > x) x = y; return ; }

int main() {
	scanf("%d", &n);
	for (int i = 1; i <= n; ++i)
		scanf("%d", &a[i]);
	std::iota(ord + 1, ord + 1 + n, 1);
	std::sort(ord + 1, ord + 1 + n, [&](const int& lhs, const int& rhs) {
		return a[lhs] < a[rhs] || (a[lhs] == a[rhs] && lhs < rhs);
	});
	for (int i = 1; i <= n; ++i)
		a[ord[i]] = i;
	i64 ans = 0;
	for (int i = 1; i <= n; ++i) {
		chkmax(mxp, ord[i]); chkmax(tim[i] = mxp - i, 1);
		ans += std::max(tim[i], tim[i - 1]);
	}
	printf("%lld\n", ans);
	return 0;
}
```
