相当优秀的拆分数复杂度算法，爱来自杨表。

考虑枚举杨表的形态即枚举杨图，这显然是拆分数级别的。

众所周知排列 $\pi$ 与杨表对 $(P_{\pi},Q_{\pi})$ 构成**双射**；其中 $P_{\pi}$ 是主表，记录每次插入的 $\pi_i$；$Q_{\pi}$ 是副表，记录每次插入的 $i$。两者形态相同。

众所周知杨表主表的第一行长度就是排列的 LIS 长度。

众所周知对于一个杨图，里面填上排列，使得其成为一个杨表的方案数是 $\dfrac{n!}{\prod_{x} \text{hook}(x)}$，即 $n!$ 除以每个格子的勾长。勾长定义为当前格子往下往右的格子个数（包含自己）。计其方案数为 $w$，则当前杨图可以对应 $w^2$ 个排列。

方案数乘上第一行的长度，求和，最后再除以 $n!$ 即可得到答案。跑的飞快。

```cpp
void dfs(int cur, int lst) {
	if (!cur) {
		int mul = fac[n];
		rep(i, 0, a.size() - 1) {
			rep(j, 1, a[i]) {
				int cnt = a[i] - j;
				rep(k, 0, i) cnt += j <= a[k];
				mul = mul * inv[cnt] % mod;
			}
		}
		(ans += mul * mul % mod * a.back() % mod) %= mod;
		return;
	}
	rep(i, lst, cur) {
		a.push_back(i);
		dfs(cur - i, i);
		a.pop_back();
	}
}
```
