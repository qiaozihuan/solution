**题目大意：** 给定长度为 $n$ 的序列 $a$，求 $a$ 中有多少个区间存在绝对众数。

------------

其实这题转个方向并不算难。

$n^2$ 随便做都行，枚举区间做个摩尔投票就行了。

但是我们发现这样完全没有优化空间。

考虑另一种做法，枚举数 $x$ 为绝对众数。那么将与 $x$ 相等的值设为 $1$，否则设成 $-1$。求出此时的前缀和 $s$，那么就是求 $i < j \wedge s_j - s_i > 0$。

枚举值然后用个树状数组维护即可，时间复杂度 $\Theta(n^2 \log n)$，鉴定为不如暴力。

但是这样我们就有优化的空间了。

因为你发现，很多数出现次数其实很少，那么这种情况下序列中为 $-1$ 的值就会很多。准确来说，枚举所有绝对众数情况下的序列，为 $1$ 的数恰好有 $n$ 个。

如果我们把连续的 $-1$ 缩到一起了，如果能快速计算它们的贡献就对了。

为什么呢？因为 $k$ 个 $1$ 最多把 $k + 1$ 段 $-1$ 隔开，那么所有 $-1$ 段的数量，加上为 $1$ 的位置的数量和是 $\Theta(n)$ 级别的。

通过求 $\text{nxt}(i)$ 为 $i$ 之后第一个和 $a_i$ 相等的位置，我们可以轻松的弄出当前序列的所有 $1$ 位置，以及 $1$ 之间的 $-1$ 段。

这样我们处理的序列就类似于这样：

$$
[1,\,(-1,\,2),\,1,\,1,\,1,\,(-1,\,6),\,1,\,(-1,\,3)]
$$

其中 $(-1,\,x)$ 代表有连续 $x$ 个 $-1$。

你会发现，对这些连续的 $-1$ 求前缀和后，连续的 $-1$ 段对应的前缀和是公差为 $-1$ 的等差数列。

显然这些 $-1$ 段内部是不会产生贡献的，因为公差是 $-1$，它们严格递减。

不妨考虑扫描线，$p_v$ 为 $s_i = v$ 的 $i$ 个数，令 $q_i \leftarrow \sum_{j=1}^{i}p_i$，则位置 $i$ 的贡献为 $q_{s_i - 1}$。令 $g_i \leftarrow \sum_{j = 1}^{i}q_j$。由于 $-1$ 段内的公差为 $1$。设整个 $-1$ 段的 $s_i$ 值在区间 $[vl,\,vr]$ 内，则贡献为 $g_{vr - 1} - g_{vl - 1}$。

也就是区间加一数，求二阶前缀和。

可以用线段树维护，但比较麻烦。

考虑树状数组差分后，变为单点加一数，求三阶前缀和。

$$g_m = \sum_{i = 1}^{m}\sum_{j=1}^{i}\sum_{k=1}^{j} a_k = \dfrac{(m+2)(m+1)}{2}\sum_{i=1}^{m}a_i - \dfrac{2m + 3}{2}\sum_{i=1}^{m}a_i \times i + \dfrac12 \sum_{i=1}^{m}a_i \times i^2$$

树状数组维护即可，时间复杂度 $\Theta(n \log n)$。

月亮好闪，拜谢月亮。

```cpp
#include <bits/stdc++.h>
using namespace std;
typedef long long int ll;
using pii = pair<int, int>;
const int maxn = 1e6 + 10;
const ll mod = 998244353LL;
const ll inf = 1145141919810LL;
ll c[3][maxn]; int n, ty, b[maxn], d[maxn], nxt[maxn];
inline ll query(int x) {
	if (x <= 0) return 0LL; ll ans = 0; ll e = x;
	while (x) ans += c[0][x] * (e + 2) * (e + 1) - c[1][x] * (2LL * e + 3) + c[2][x], x -= x & -x;
	return ans >> 1;
}
pii s[maxn]; int t = 0;
inline void add(int x, ll w) {
	ll e = x;
	while (x <= (n << 1 | 1)) c[0][x] += w, c[1][x] += w * e, c[2][x] += w * e * e, x += x & -x;
}
int main() {
	scanf("%d%d", &n, &ty); 
	for (int i = 1; i <= n; i++) {
		int x;
		scanf("%d", &x);
		if (b[x]) nxt[b[x]] = i; b[x] = i;
		if (!d[x]) d[x] = i;
	}
	for (int i = 1; i <= n; i++) if (!nxt[i]) nxt[i] = n + 1; ll ans = 0;
	for (int o = 0; o < n; o++) {
		int w = d[o];
		if (!w) continue; int p = 0, cnt = 0;
		for (int i = w; i; i = nxt[i]) {
			int vl = cnt * 2 - i + n + 2, vr = cnt * 2 - p + n + 1;
			ans += query(vr - 1) - query(vl - 2);
			add(vl, 1); add(vr + 1, -1);
			s[++t] = { vl, -1 }; s[++t] = { vr + 1, 1 }; ++cnt, p = i;
		}
		while (t) add(s[t].first, s[t].second), --t;
	}
	printf("%lld\n", ans);
	return 0;
}
```
