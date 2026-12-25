### [P10813 【MX-S2-T4】换](https://www.luogu.com.cn/problem/P10813)
### Solution
首先有个 trick：对于排序可行性问题，可以将问题转化。设一个阈值 $B$，令 $b_i=[a_i \ge B]$，则若 $b$ 数组按规则排序后不成立，则 $a$ 也一定不成立。若
$B$ 取任意数时 $b$ 一定成立，则 $a$ 一定成立。$\\$
所以本题就将值域压缩为了 $0/1$ 序列。对 $a$ 离散化，则将原值域压成 $\mathcal O(n)$，令 $f_{S,i}$ 表示令 $B=i$ 时 $b$ 序列为 $S$（此时 $i$ 就是 $a$ 不同数字个数），且当阈值小于等于 $i$ 时 $b$ 按规则排序都成立的方案数。则有转移：
$$f_{S,i} = \begin{cases} 0 & \text{S not vaild} \\ \sum \limits _ {T \subseteq S}f_{T,i-1} & \text{otherwise}\end{cases}$$
注意这里由于 $B$ 变化且 $a$ 离散化后一定会改变 $b$，所以 $T\not=S$。$\\$
对于计算答案，枚举离散化后 $a$ 的值域，即 $i$。则有 $\binom{V}{i}$ 中方案。答案即为： 
$$\sum \limits _ {i = 1} ^ n \binom{V}{i}f_{2^n-1,i}$$ 
判断是否合法预处理，然后就有了 $\mathcal O(n3^n)$ 的暴力枚举子集 DP。优化就套个高维前缀和上去即可做到 $\mathcal O(n^22^n)$。于是就做完了。
```cpp
int main() {
	scanf("%d%d%d", &n, &V, &m);
	for (int i = 1; i <= m; i ++ ) scanf("%d%d", &p[i], &q[i]), p[i] -- , q[i] -- ;	
	auto chk = [&](int S) {
		for (int i = 1; i <= m; i ++ ) {
			int x = S >> p[i] & 1, y = S >> q[i] & 1;
			if (x > y) {
				S -= (1 << p[i]) * x; S -= (1 << q[i]) * y;
				S += (1 << p[i]) * y; S += (1 << q[i]) * x;
			}
		} 
		for (int i = 0; i < n - 1; i ++ ) if ((S >> (i + 1) & 1) < (S >> i & 1)) return 0;
		return 1; 
	}; for (int i = 0; i < 1 << n; i ++ ) st[i] = chk(i);
	f[0][0] = 1;
	for (int i = 1; i <= n; i ++ ) {
		for (int j = 0; j < (1 << n); j ++ ) f[i][j] = f[i - 1][j];
		for (int k = 0; k < n; k ++ ) for (int j = 0; j < (1 << n); j ++ ) 
			if (!(j >> k & 1)) (f[i][j | (1 << k)] += f[i][j]) %= mod;
		for (int j = 0; j < (1 << n); j ++ ) if (!st[j]) f[i][j] = 0; else f[i][j] = (f[i][j] - f[i - 1][j] + mod) % mod;
	}
	auto inv = [&](int x) {
		int y = mod - 2, res = 1;
		while (y) {
			if (y & 1) res = (LL)res * x % mod;
			y >>= 1; x = (LL)x * x % mod;
		} return res;
	}; int res = 0;
	for (int i = 1; i <= n; i ++ ) {
		int binom = 1; for (int j = V; j >= V - i + 1; j -- ) binom = (LL)binom * j % mod;
		for (int j = 1; j <= i; j ++ ) binom = (LL)binom * inv(j) % mod;
		res = (res + (LL)binom * f[i][(1 << n) - 1] % mod) % mod;
	} printf("%d\n", res); return 0;
}
```
