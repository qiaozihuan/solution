## 分析

考虑对一种获得奖品的方案的合法性判定。

可以这么构造：

1. 如果当前值剩下一种奖品 $x$。
   1. 存在 $y > x$，且初始时 $cnt_y = cnt_x - 1$。合法。
   2. 不存在。不合法。
2. 如果当前剩下大于一种奖品。将最小的那个奖品 $x$ 和后面一个与它获得数量相同的 $y$ 放一起，使得 $x$ 数量加 $1$。之后让所有还有剩下的奖品都和 $x$ 放一起一次，使得所有剩下的奖品数量增加 $1$。

发现这样的话，我们其实只需要在意出现次数最大的那个奖品 $x$。如果有多个一定合法。

1. $cnt_x$ 比 $\max\limits_{y\ne x}^{} cnt_y + 1$ 大。一定不合法。
2. $x$ 后面没有次大值。一定不合法。

反之一定合法。

那么问题变成：求 $cnt$ 的方案数，使得：

1. $\sum\limits_{i=1}^{n}cnt_i = k$。
2. $cnt_i \le m$。
3. 如果只有 $1$ 个最大值，最大值后面一定有一个等于它减 $1$。

用总的减去不合法的。

1. 最大值比次大值大至少 $2$。枚举最大值为 $x$。那么问题变成 $n-1$ 个数，$cnt_i \le x - 2$。答案就是 $n \sum\limits_{i=0}^{\min(n-1,\frac{k-x}{(x-1)})}(-1)^i\binom{n-1}{i}\binom{(k-x)-i(x-1)+(n-1)-1}{n-1-1}$。这个是调和级数的，时间复杂度 $O(n\log n)$。
2. 最大值比次大值多 $1$ 但最大值后面不存在次大值。强制钦定最后一个次大值是最大值，也就是给它额外加 $1$。那么总的方案数为 $\sum\limits_{i=0}^{\min(n,\frac{k-1}{m})}(-1)^i\binom{n}{i}\binom{(k-1)-im+n-1}{n-1}$。然后还需要减去只有一个次大值的情况，枚举次大值的值 $x$。方案数为 $n\sum\limits_{i=0}^{\min(n-1,\frac{k-x-1}{x})}(-1)^i\binom{n-1}{i}\binom{(k-x-1)-ix+(n-1)-1}{n-1-1}$。

记 $G(n,k,x) = \sum\limits_{i=0}^{\min(n,\frac{k}{x+1})}(-1)^i \binom{n}{i}\binom{k-i(x+1)+n-1}{n-1}$，那么答案就是：
$$
G(n,k,m) - \sum\limits_{x=2}^{m}nG(n-1,k-x,x-2) - \\
(G(n,k-1,m-1) - \sum\limits_{x = 0}^{m-1}nG(n-1,k-x-1,x-1))\\
 = G(n,k,m) - G(n,k-1,m-1)
$$
时间复杂度 $O(n)$。

## 代码

```cpp
const int N = 4e6 + 10, p = 998244353;
int n, k, m;
int fac[N], inv[N];

il int C(int n, int m){
	if(n < m || m < 0) return 0;
	return fac[n] * inv[m] % p * inv[n - m] % p;
}
il int G(int n, int k, int m){
	int res = 0, w = -1;
	U(i, 0, min(n, k / (m + 1))){
		w *= -1;
		res = (res + w * C(n, i) % p * C(k - i * (m + 1) + n - 1, n - 1) % p) % p;
		res = (res + p) % p;
	}
	return res;
}

il void solve(){
	n = rd, k = rd, m = rd;
	fac[0] = 1;
	UU(i, 1, N) fac[i] = fac[i - 1] * i % p;
	UU(i, 0, N) inv[i] = qmi(fac[i], p - 2, p);
	cout << (G(n, k, m) - G(n, k - 1, m - 1) + p) % p << "\n";
	return ;
}
```
