这篇题解，不过是离开“世界”前的“回光返照”罢了。

---

本题中，我们修改 $\operatorname{MEX}$（Minimum EXclude）的定义为最小的未出现的**正整数**。

题面显然可以完整转写为数学语言，如下：

$$
\sum_{i=1}^n\sum_{j=i+1}^n[\exist i\le k<j,\operatorname{MEX}(a_i,a_{i+1},\dots,a_k)\neq\operatorname{MEX}(a_{k+1},a_{k+2},\dots,a_j)]
$$

然而这个命题并不好刻画，考虑计算其反命题成立的区间数量：

$$
\sum_{i=1}^n\sum_{j=i+1}^n[\forall i\le k<j,\operatorname{MEX}(a_i,a_{i+1},\dots,a_k)=\operatorname{MEX}(a_{k+1},a_{k+2},\dots,a_j)]
$$

随后，我们可以证明，该命题成立当且仅当以下条件中的恰好一条被满足：

1. $a_i=a_j=1\land 2\notin\set{a_{i+1},a_{i+2},\dots,a_{j-1}}$
2. $1\notin\set{a_{i},a_{i+1},\dots,a_{j}}$

第二条显然成立，因为此时任取该序列的一个区间，$\operatorname{MEX}$ 值都为 $1$；第一条同理，此时任取分界点，两侧的 $\operatorname{MEX}$ 值均为 $2$。

若区间内存在 $1$，且并不满足区间两侧均为 $1$，则一定可以将非 $1$ 的一侧单独分开，使得其 $\operatorname{MEX}$ 为 $1$ 而另一侧不为 $1$；若两侧均为 $1$ 但在区间中存在 $2$，则一定可以将两侧的其中一个 $1$ 单独分开，使得其 $\operatorname{MEX}$ 为 $2$ 而另一侧为 $3$ 或更大。

该算法可以方便地合并区间信息，因此使用线段树完成本题实现。时间复杂度 $O(n+q\log n)$。

```c++
// #define Redshift_Debug
#ifdef Redshift_Debug
#define debug(...) fprintf(stderr, __VA_ARGS__)
#include <chrono>
#else
#define debug(...)
#endif
#include <iostream>

using namespace std;
const int N = 1e6 + 10;
using ll = long long;
inline ll sqs(int x)
{
	return 1ll * x * (x - 1) / 2;
}
struct st
{
	int lft1, rgt1;
	ll sm;
	bool ful;
	st operator+(const st &x) const
	{
		if (ful and x.ful)
		{
			return st{lft1 + x.lft1, rgt1 + x.rgt1, sqs(lft1 + x.lft1), true};
		}
		if (ful)
		{
			return st{rgt1 + x.lft1, x.rgt1, x.sm - sqs(x.lft1) + sqs(rgt1 + x.lft1), false};
		}
		if (x.ful)
		{
			return st{lft1, rgt1 + x.lft1, sm - sqs(rgt1) + sqs(rgt1 + x.lft1), false};
		}
		return st{lft1, x.rgt1, sm + x.sm - sqs(rgt1) - sqs(x.lft1) + sqs(rgt1 + x.lft1), false};
	}
} tr[N << 2], tr2[N << 2];
int n, q, a[N];
void build(int x = 1, int l = 1, int r = n)
{
	if (l == r)
	{
		tr[x] = st{a[l] == 1, a[r] == 1, 0, a[l] != 2};
		tr2[x] = st{a[l] != 1, a[r] != 1, 0, a[l] != 1};
		return;
	}
	int mid = (l + r) >> 1;
	build(x << 1, l, mid);
	build(x << 1 | 1, mid + 1, r);
	tr[x] = tr[x << 1] + tr[x << 1 | 1];
	tr2[x] = tr2[x << 1] + tr2[x << 1 | 1];
}
void update(int tar, int x = 1, int l = 1, int r = n)
{
	if (l == r)
	{
		tr[x] = st{a[l] == 1, a[r] == 1, 0, a[l] != 2};
		tr2[x] = st{a[l] != 1, a[r] != 1, 0, a[l] != 1};
		return;
	}
	int mid = (l + r) >> 1;
	if (tar <= mid)
		update(tar, x << 1, l, mid);
	else
		update(tar, x << 1 | 1, mid + 1, r);
	tr[x] = tr[x << 1] + tr[x << 1 | 1];
	tr2[x] = tr2[x << 1] + tr2[x << 1 | 1];
}
void run()
{
	cin.tie(0);
	cout.tie(0);
	ios::sync_with_stdio(0);
	cin >> n >> q;
	for (int i = 1; i <= n; i++)
		cin >> a[i];
	build();
	for (int i = 1, ps, v; i <= q; i++)
	{
		cin >> ps >> v;
		a[ps] = v;
		update(ps);
		cout << sqs(n) - tr[1].sm - tr2[1].sm << '\n';
	}
}
int main()
{
	freopen("building.in", "r", stdin);
	freopen("building.out", "w", stdout);
#ifdef Redshift_Debug
	auto st = chrono::high_resolution_clock::now();
#endif
	run();
#ifdef Redshift_Debug
	auto ed = chrono::high_resolution_clock::now();
	fprintf(stderr, "%.9lf\n", (ed - st).count() / 1e9);
#endif
}
```
