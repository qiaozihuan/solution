这道题的题解里面竟然没有一个带 $\log$ 的。那么，就让我为各位呈现本题的最劣解，时间复杂度 $O(n\log n+\max a_i)$。

首先，不难发现答案下界为 $\frac{n(n+1)}{2}$，我们令 $ans$ 在初始时等于这个值。

对于一个特定的区间，我们用四个量描述它：区间左端点的值 $l$，区间右端点的值 $r$，以及中间不包含左右端点**被完整覆盖的** $1\sim a_i$ 段的 $a_i$ 最小值 $m$ 和数量 $t$。这里，我们假设 $l$ 和 $r$ 所在的 $a_i$ 均不小于 $m$。

则有以下结论：若 $l\le r\land l\le m$，则最小众数为 $l$，否则为 $1$。证明：$1$ 的出现次数一定不小于 $t+1$。若 $l>r$，则所有数的出现次数不大于 $t+1$；否则，若 $l\le m$，则 $l$ 的出现次数为 $t+2$，否则为 $t+1$。

由此，我们可以从低到高枚举 $m$ 所在的段，设其位置为 $i$。令 $l$ 为 $i$ 左侧第一个小于 $a_i$ 的位置，$r$ 为 $i$ 右侧第一个小于 $a_i$ 的位置。

我们令 $s_i=\sum_{j=1}^i a_i$。在该段内，包含区间 $a_i$ 中至少一个数的最小众数为 $v$ 的区间数量为 $(i-l)(s_{r-1}-s_{i-1}-v(r-i))$。不难发现该数可以使用二次差分数组维护。

将上述值拆分至二次差分数组后进行计算即可。在上述步骤中，若在找到 $l$ 和 $r$ 使用 `set` 会导致超时，必须手写树状数组进行实现。

计算答案时，最小众数为 $i$ 的区间对最终答案的贡献是 $i-1$。读者不难发现，结合开头的答案初始值，我们巧妙地略去了多余的答案为 $1$ 的区间计算。

时间复杂度 $O(n\log n+\max a_i)$。

```c++
#include <algorithm>
#include <iostream>
using namespace std;
const int N = 1e6 + 10, mod = 998244353, B = 20;
int n, a[N], id[N];
int sm[N], res, dv1[N], dv2[N], mx, tr[N], mn;
inline int adm(int x, int y)
{
	return (x + y >= mod ? x + y - mod : x + y);
}
inline void update(int x)
{
	while (x <= n)
		tr[x]++, x += (x & -x);
}
inline int query(int x)
{
	int res = 0;
	while (x)
		res += tr[x], x -= (x & -x);
	return res;
}
int bis(int v)
{
	int x = 0, r = 0;
	for (int i = B - 1; ~i; i--)
	{
		if (x + (1 << i) > n or r + tr[x + (1 << i)] >= v)
			continue;
		x += (1 << i);
		r += tr[x];
	}
	return x + 1;
}
int main()
{
	cin >> n;
	mn = N;
	for (int i = 1; i <= n; i++)
	{
		cin >> a[i];
		mx = max(mx, a[i]);
		sm[i] = adm(sm[i - 1], a[i]);
		id[i] = i;
	}
	if (mx > 1000000)
		return 1;
	res = 1ll * sm[n] * (sm[n] + 1) / 2 % mod;
	sort(id + 1, id + n + 1, [&](int x, int y) { return a[x] < a[y]; });
	for (int i = 1, ti, prv, nxt, sm2, lv; i <= n; i++)
	{
		ti = id[i];
		auto it = query(ti);
		nxt = bis(it + 1);
		prv = (mn > ti ? 0 : bis(it));
		mn = min(mn, ti);
		sm2 = adm(sm[nxt - 1], mod - sm[ti - 1]);
		lv = 1ll * (ti - prv) * (mod - nxt + ti) % mod;
		dv1[0] = adm(dv1[0], 1ll * (ti - prv) * sm2 % mod);
		dv1[a[ti]] =
			adm(dv1[a[ti]], mod - 1ll * (ti - prv) * adm(sm2, mod - 1ll * (a[ti] - 1) * (nxt - ti) % mod) % mod);
		dv2[1] = adm(dv2[1], lv);
		dv2[a[ti]] = adm(dv2[a[ti]], mod - lv);
		update(ti);
	}
	for (int i = 1; i < mx; i++)
	{
		dv2[i] = adm(dv2[i], dv2[i - 1]);
		dv1[i] = adm(dv1[i], dv1[i - 1]);
		dv1[i] = adm(dv1[i], dv2[i]);
		res = adm(res, 1ll * i * dv1[i] % mod);
	}
	cout << res << '\n';
}
```
