先考虑一个子问题：所有 $y$ 个矩阵都横着摆放时填满 $x$ 个格子的答案，我们令其为 $f(x,y)$。

枚举上面的一行与下面的一行各用了多少个矩形，得到 $f(x,y)=\sum_{k = 1}^{y-1} C_{x-1}^{k-1}C_{x-1}^{y-k-1}=C_{2x-2}^{y-2}$。

我们再考虑将一个长为 $x$，矩阵数为 $y$ 的段分为 $k$ 个小段的方案数 $g(x,y,k)$。

根据定义，有 $g(x,y,k)=\prod_{p = 1}^{k}f(a_i,b_i)$，其中 $\sum a=x$，$\sum b=y$。将 $f$ 函数拆开，得到 $g(x,y,k)=\prod_{p = 1}^{k}C_{2a_i-2}^{b_i-2}$。
再次运用组合意义，得到 $g(x,y,k)=C_{2x-2k}^{y-2k} \times C_{x-1}^{k-1}$。

解释一下，上面的式子每一种划分方式，等同于先在 $2x-2k$ 个格子中摆放 $y-2k$ 个格子（注意 $a$ 函数与 $b$ 函数的和），再去计算把这么多的格子分成 $k$ 个非空段的方案数，即为 $g(x,y,k)$。

最后，我们进行最终答案的求解，我们先枚举有多少个矩形用作了竖着的 $1 \times 2$ 矩形，再枚举这些矩形总共组成了多少个连通块，要额外计算这些矩形如何分割成的这么多连通块。

最终的答案为 $\sum_{i=0}^{k}\sum_{j=1}^{i+1}g(n-i,k-i,j) \times C_{i+1}^j$。

还要特判没有连通块的情况，即在 $n=k$ 时要将答案加 $1$。

代码：
```cpp
#include <bits/stdc++.h>
using namespace std;
int n, m;
const int mod = 998244353;
int jie[40000007], inv[40000007];
long long ans;
inline int ksm(int p, int q) {
	int base = 1;
	while (q) {
		if (q & 1) base = 1ll * base * p % mod;
		q >>= 1;
		p = ( 1ll * p ) * p % mod;
	}
	return base;
}
inline int C(int p, int q) {
	if (p < 0 || q < 0 || p < q) return 0;
	return 1ll * jie[p] * inv[q] % mod * inv[p - q] % mod;
}
signed main() {
	ios::sync_with_stdio(0);
	cin.tie(0);
	cout.tie(0);
	jie[0] = 1;
	for (int i = 1; i <= 40000000; i++) {
		jie[i] = (1ll * jie[i - 1]) * i % mod;
	}
	inv[40000000] = ksm(jie[40000000], mod - 2);
	for (int i = 40000000 - 1; i >= 0; i--) {
		inv[i] = (1ll * inv[i + 1] ) * (i + 1) % mod;
	}
	cin >> n >> m;
	for (int i = 0; i <= m; i++) {
		for (int j = 1; j <= i + 1; j++) {
			ans += 1ll * C(2 * n - 2 * i - 2 * j, m - i - 2 * j) * C(n - i - 1, j - 1) % mod * C(i + 1, j);
			ans %= mod;
		}
	}
	ans = (ans + (n == m)) % mod;
	cout << ans;
}
```
