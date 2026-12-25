### 前置知识

动态规划 DP，前缀和。

### 题意简述

求一个大小为 $n$ 的区间序列 $\{[L_1, R_1], [L_2, R_2]..., [L_n, R_n]\}$ 的个数满足任意 $1 \le i \le n$，有 $1 \le L_i \le R_i \le m$，且任意两相邻区间交集不为空集。

### 正解

观察数据范围，不难想到设计一个状态数为 $O(nm)$ 的 DP 方程，于是设 $f_{i, j}$ 表示考虑前 $i$ 个区间，第 $i$ 个区间右端点为 $j$ 的方案数。

注意到实际意义：第 $i$ 个区间右端点为 $j$ 的方案数也就是第 $i$ 个区间左端点为 $m - j + 1$ 的方案数。

运用一点容斥的思想，状态转移方程就能写出来了。

$$
f_{i, j} = k \times \sum_{k = m - j + 1}^m f_{i - 1, k} - \sum_{k = 1}^{j - 1} (f_{i - 1, k} \times (j - k))
$$

每次对 $f$ 数组运用一些前缀和数组优化，同时对 $f$ 使用滚动数组技巧，做到时间复杂度 $O(nm)$，空间复杂度 $O(m)$，可以通过。

### Code

```cpp
#include <bits/stdc++.h>
using namespace std;
typedef long long ll;
int n, m, p, ans;
void init(int i, vector <int> &f, vector <int> &suf, vector <int> &sufn, vector <int> &pre) {
	for (int j = m; j >= 1; --j)
		suf[j] = (suf[j+1] + f[j]) % p;
	for (int j = 1; j <= m; ++j)
		pre[j] = (pre[j-1] + f[j]) % p;
	for (int j = m; j >= 1; --j)
		sufn[j] = (sufn[j+1] + (ll)f[j] * (m - j + 1) % p) % p;
	return ;
}
int main(void) {
	scanf("%d %d %d", &n, &m, &p);
	vector <int> f(m + 3);
	vector <int> suf(m + 3, 0), sufn(m + 3, 0), pre(m + 3, 0);
	for (int j = 1; j <= m; ++j)
		f[j] = j;
	init(1, f, suf, sufn, pre);
	for (int i = 2; i <= n; ++i) {
		for (int j = 1; j <= m; ++j)
			f[j] = ((ll)suf[m-j+1] * j % p - ((ll)sufn[1] - sufn[j] - (ll)pre[j-1] * (m - j + 1) % p) + (p << 1)) % p;
		init(i, f, suf, sufn, pre);
	}
	for (int j = 1; j <= m; ++j)
		ans = ((ll)ans + f[j]) % p;
	printf("%d", ans);
	return 0;
}
```
