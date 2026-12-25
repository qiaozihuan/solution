本题解为 [Purslane](https://www.luogu.com.cn/user/120947) 大佬的详细版题解。

感谢他的耐心讲解。

---

首先，先把题目转化为一个序列上的问题。

可以发现，题目等价于求一个数列 $a=\{a_1,a_2,...,a_{2n-1},a_{2n}\}$。且 $a_{2i-1},a_{2i}\neq i$，$a_{2i-1}\neq a_{2i}$。每个数字都恰好出现 $2$ 次。其中 $a_{2i-1},a_{2i}$ 分别为连向第 $i$ 条边的那 $2$ 条边。

方便起见，我们不妨认为这个 $a_{2i-1},a_{2i}$ 是**有序的**。最后答案再除以 $2^n$ 即可（因为你考虑最后没有任何相邻两个数字相等，所以可以直接除）。

然后，我们考虑容斥。假设有 $a$ 个 $i$ 满足 $a_{2i-1}=a_{2i}$，$b$ 个满足 $a_{2i-1}=i$ 或者 $a_{2i}=i$。假设其中有 $same$ 个上面两个条件都满足。

需要一些错排的计数。

先考虑 $f_{i,j}$ 表示 $i$ 个数字（编号为 $1 \sim i$），选出来 $j$ 个数字，且其构成错排的方案数。

还有 $g_{i,j}$ 表示 $i$ 个数字，前 $j$ 个数字有必须是错位的限制。

考虑 $f$ 转移：

边界情况 $j=0$ 时显然有 $f_{i,0}=1$

考虑 $j>0$：

1. 若第 $i$ 个位置选的数字 $>j$，那么肯定是成立的。即 $f_{i-1,j-1}\times(i-j) \to f_{i,j}$

2. 若第 $i$ 个位置填的 $\leq j$，那么考虑第 $1$ 个数字拿的数字 $k$。若第 $k$ 个数字填了 $1$，可以转化成 $f_{i-2,j-2}$。否则相当于是干掉了 $1$，但是 $x$ 又有了新的限制：不能填 $1$（因为填 $1$ 的方案在上面算过了）。所以可以转化到 $f_{i-1,j-1}$。

综合上述情况，我们可以得到 

$$f_{i,j}=(i-j)\times f_{i-1,j-1}+(j-1)\times (f_{i-1,j-1}+f_{i-2,j-2})$$

至于 $g_{i,j}$ 的转移，会发现其和 $f_{i,j}$ 一致。只不过，边界情况 $g_{i,0}=i!$。

然后考虑答案。先考虑组合数系数和容斥系数（这个容易得出）。

$same$ 个数字不用管，因为他们是固定的。

然后再考虑 $a-same$ 这些数的方案。会发现除了 $b$ 个数字不能放（因为要求了 $a_{2i-1}=a_{2i}$）。方案数就是 $f_{n-b,a-same}$。

再考虑 $b-same$ 这些数字的方案数。另余下了 $cnt$ 对数字（其中 $cnt=n-a-b+c$），那么有 $g_{2cnt+b-c,b-c}$ 这么多的方案。另外，你需要钦定到底是 $a_{2i}=i$ 还是 $a_{2i-1}=i$，所以乘上 $2^{b-c}$，最后因为数字们是成对出现，你只需要再除以 $2^{cnt}$ 即可。

最后，不要忘记除以开头提到的 $2^n$。

$\text{Code}:$

```cpp
#include <bits/stdc++.h>
using namespace std;
long long INDEX__;
long long wqx;
void cmax(long long &a, long long b)
{
	if (a < b)
		a = b;
}
void cmin(long long &a, long long b)
{
	if (a > b)
		a = b;
}
double Time() { return 1. * clock() / CLOCKS_PER_SEC; }
void Add(long long &a, long long b) { (a += b) >= wqx && (a -= wqx); }
void Del(long long &a, long long b)
{
	(a -= b) < 0 && (a += wqx);
}
long long p2w(long long a) { return a * a; }
long long qp(long long a, long long b = wqx - 2)
{
	long long s = 1;
	a %= wqx;
	for (; b; b >>= 1, (a *= a) %= wqx)
		if (b & 1)
			(s *= a) %= wqx;
	return s;
}
const long long N = 505, INF = 1e9 + 5;
long long f[N][N], g[N << 1][N], n, pw[N], ifc[N], C[N][N], fac[N << 1];
long long *p[1005];
void init()
{
	C[0][0] = 1;
	fac[0] = 1;
	for (int32_t i = 1; i <= (n << 1); ++i)
		fac[i] = fac[i - 1] * i % wqx;
	for (int32_t i = 1; i <= (n); ++i)
	{
		C[i][0] = 1;
		for (int32_t j = 1; j <= (i); ++j)
			C[i][j] = C[i - 1][j] + C[i - 1][j - 1], (((C[i][j]) >= wqx) && ((C[i][j]) -= wqx));
	}
	pw[0] = ifc[0] = 1;
	for (int32_t i = 1; i <= (n); ++i)
		pw[i] = pw[i - 1] * 2 % wqx, ifc[i] = ifc[i - 1] * ((wqx + 1) / 2) % wqx;
}
void calc(long long *f[], long long hp, long long n)
{
	for (int32_t i = 0; i <= (n); ++i)
	{
		for (int32_t j = 0; j <= (i); ++j)
		{
			if (j == 0)
			{
				if (hp)
					f[i][0] = fac[i];
				else
					f[i][0] = 1;
				continue;
			}
			f[i][j] = f[i - 1][j - 1] * (i - j) % wqx;
			if (j > 1)
				Add(f[i][j], (j - 1) * (f[i - 2][j - 2] + f[i - 1][j - 1]) % wqx);
		}
	}
}
long long solve()
{
	cin >> n >> wqx;
	init();
	for (int32_t i = 0; i <= (n); ++i)
		p[i] = f[i];
	calc(p, 0, n);
	for (int32_t i = 0; i <= (n + n); ++i)
		p[i] = g[i];
	calc(p, 1, n << 1);
	long long ans = 0;
	for (int32_t same = 0; same <= (n); ++same)
		for (int32_t a = (same); a <= (n); ++a)
			for (int32_t b = (same); b <= (n + same - a); ++b)
			{
				long long lol = C[n][same] * C[n - same][b - same] % wqx * C[n - b][a - same] % wqx;
				if ((a + b - same) & 1)
					lol = wqx - lol;
				long long cnt = 2 * (n - (a + b - same));
				lol = lol * f[n - b][a - same] % wqx * g[cnt + b - same][b - same] % wqx * pw[b - same] % wqx;
				lol = lol * ifc[cnt / 2] % wqx;
				Add(ans, lol);
			}
	(ans *= ifc[n]) %= wqx;
	cout << ans << "\n";
	return 0;
}
main()
{
	ios::sync_with_stdio(false);
	cin.tie(0);
	cout.tie(0);
	long long T = 1;
	while (T--)
		++INDEX__, solve();
	return 0;
}
```
