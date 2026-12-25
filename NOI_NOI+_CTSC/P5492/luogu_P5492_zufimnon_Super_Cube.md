# Solution

观察到 $n$ 的范围很小，又是一个方案统计，考虑状压 dp。

设 $dp_i$ 为已被选入独立集的点集为 $i$ 时的正确率，$v_i$ 表示点 $i$ 在图中距离不超过一的点集。

顺推方便一点。假设找到了一个点 $j$ 想要把它加入到当前的独立集 $i$ 中，需要满足的条件是 $\forall k \in i,j\not\in v_k$，因为如果 $j$ 与独立集中的点相邻或者本身就在这个独立集里面肯定不能加入进去。

记录一下这样能加入的点，假设一共有 $c$ 个。对于所有的能加入的点 $j$，都有 $dp_{i\cup\{j\}}\leftarrow dp_{i\cup\{j\}}+\dfrac{dp_i}{c}$。原因：因为是随机加入，每个点都是 $\dfrac{1}{c}$ 的等概率。

最后设最大独立集的大小为 $s$，那么总正确概率即为 $\displaystyle\sum_{|i|=s}dp_i$。

时间复杂度：$O(2^n\cdot n)$。

# Code

```cpp
#include <bits/stdc++.h>
const int mod = 998244353;
inline int qpow(int x, int y) {
	static int res;
	res = 1;
	while (y) {
		if (y & 1)
			res = 1ll * res * x % mod;
		y >>= 1;
		x = 1ll * x * x % mod;
	}
	return res;
}
int dp[1048576];
int v[20];
int n, m, res, ans;
int main() {
	scanf("%d%d", &n, &m);
	for (int i = 0; i < n; ++i) v[i] |= 1 << i;
	for (int x, y; m--;) scanf("%d%d", &x, &y), --x, --y, v[x] |= 1 << y, v[y] |= 1 << x;
	dp[0] = 1;
	for (int i = 0, cnt; i < (1 << n); ++i) {
		if (!dp[i])
			continue;
		res = std::max(res, __builtin_popcount(i));//最大独立集的大小
		cnt = 0;
		for (int j = 0; j < n; ++j)
			if (!(i & v[j]))
				++cnt;
		cnt = qpow(cnt, mod - 2);//逆元
		for (int j = 0; j < n; ++j)
			if (!(i & v[j]))
				dp[i | (1 << j)] = (dp[i | (1 << j)] + 1ll * dp[i] * cnt % mod) % mod;
	}
	for (int i = 0; i < (1 << n); ++i)
		if (__builtin_popcount(i) == res)
			ans = (ans + dp[i]) % mod;
	printf("%d", ans);
	return 0;
}
```
