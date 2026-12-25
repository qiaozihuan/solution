dp is 2 hd 4 me /dk

------------

设 $sum_i = \displaystyle\sum_{j = 1}^i b_j$，则当 $sum_n \not\equiv 1 \pmod 2$ 时无解。

首先有一个直观的想法：

- 设 $cnt_{i, j}$ 表示 $(i, j)$ 被操作的次数。
- 一种 $cnt$ 组合的方案数为 $\dfrac{\dfrac{sum_n}{2}!}{\displaystyle\prod_{i = 1}^{n - 1} \prod_{j = i + 1}^n cnt_{i, j}!}$。

遂尝试对分母分之一的和 dp。

一个同样十分直观的想法是设 $dp_{i, j}$ 表示讨论到 $i$，满足 $p \leq i, q > i$ 的操作 $(p, q)$ 有 $j$ 个的分母分之一的和，但问题在于转移时我们难以表出前面的 $cnt_{p, i}$ 的信息。

不妨换一个思路：**在转移时钦定操作序列的顺序**。

从这个角度出发，不难想到设 $dp_{i, j, k}$ 表示讨论到 $i$，$p < q \leq i$ 和 $p \leq i, q > i$ 的操作数量分别为 $j, k$ 的方案数。

转移时，考虑枚举补全了前面的多少个操作，由此我们还可以知道这里还会给后面新增多少个待补全的操作。不难用组合数表示，此处略去。

但注意到 $2j + k = sum_i$，于是我们只需要保留 $j$ 这一维。

时间复杂度为 $O(sum_n^2)$，但常数较小，可以通过。

代码：
```cpp
#include <stdio.h>

const int mod = 998244353;
int fac[15007], inv_fac[15007], b[5007], sum[15007], dp[5007][15007];

inline int quick_pow(int x, int p){
	int ans = 1;
	while (p){
		if (p & 1) ans = 1ll * ans * x % mod;
		x = 1ll * x * x % mod;
		p >>= 1;
	}
	return ans;
}

inline void init(int n){
	fac[0] = 1;
	for (register int i = 1; i <= n; i++){
		fac[i] = 1ll * fac[i - 1] * i % mod;
	}
	inv_fac[n] = quick_pow(fac[n], mod - 2);
	for (register int i = n - 1; i >= 0; i--){
		inv_fac[i] = 1ll * inv_fac[i + 1] * (i + 1) % mod;
	}
}

inline int min(int a, int b){
	return a < b ? a : b;
}

inline int comb(int n, int m){
	if (n < 0 || m < 0 || n < m) return 0;
	return 1ll * fac[n] * inv_fac[m] % mod * inv_fac[n - m] % mod;
}

inline void add(int &x, int y){
	if ((x += y) >= mod) x -= mod;
}

int main(){
	int n;
	scanf("%d", &n);
	for (register int i = 1; i <= n; i++){
		scanf("%d", &b[i]);
		sum[i] = sum[i - 1] + b[i];
	}
	if (sum[n] % 2 == 1){
		printf("0");
		return 0;
	}
	int full = sum[n] / 2;
	init(full);
	dp[0][0] = 1;
	for (register int i = 0; i < n; i++){
		int up1 = sum[i] / 2;
		for (register int j = 0; j <= up1; j++){
			if (dp[i][j] != 0){
				int k = sum[i] - j * 2, up2 = min(b[i + 1], k);
				for (register int l = 0; l <= up2; l++){
					int x = b[i + 1] - l;
					add(dp[i + 1][j + l], 1ll * dp[i][j] * comb(k, l) % mod * comb(j + k + x, x) % mod);
				}
			}
		}
	}
	printf("%d", dp[n][full]);
	return 0;
}
```
