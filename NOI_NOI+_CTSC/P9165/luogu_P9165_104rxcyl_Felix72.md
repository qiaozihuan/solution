基本的想法是对于每个数复制若干遍，在新数组里找到每个数对应位置的众数输出。

这样显然无法通过，究其原因，每个数的正确性是独立的，只要有一个数的对应位置被全部修改，那么这个数就被永远丢失，无法找回。而如果用其他方法对每个数单独加密，那么一个数最多对应 $7$ 个位置，也同样是没有前途的。

因此，我们大概能猜到正解是对这个数组做某种形式的“哈希”，在解码时倒推回去。这种对所有元素一起加密的方式能避免上面的问题。

一个哈希值显然不能倒推出整个数组。感性理解，要想知道整个数组，我们至少需要 $100$ 个哈希值（因为不能有信息被丢失），这与多项式插值有类似的特点。因此，我们把原数组看作一个多项式，设加密数组长度为 $len \leq 750$，并设置常数 $k$，传输 $\frac{len}{k}$ 个点值，每个点值重复 $k$ 遍。解密时用有效的点值直接展开拉格朗日插值的公式，这个系数就是我们要的原数组。

实测 $k = 4, len = 748$ 时可以通过。

```cpp
#include<bits/stdc++.h>
using namespace std;

const int mod = 998244353;
inline void exgcd(long long a, long long b, long long &x, long long &y)
{
	if(b == 0) {x = 1, y = 0; return ;}
	exgcd(b, a % b, y, x); y -= a / b * x;
}
inline long long Inv(long long num)
{
	num = (num % mod + mod) % mod;
	long long x, y; exgcd(num, mod, x, y);
	x = (x % mod + mod) % mod; return x;
}
int k = 4, len = 748;

vector < int > Encode(vector < int > vec)
{
//	cerr << "! "; for(int i = 0; i < 100; ++i) cerr << vec[i] << " "; cerr << '\n';
	vector < int > res;
	for(int i = 1; i * k <= len; ++i)
	{
		long long x = 1, sum = 0;
		for(int j = 0; j <= 99; ++j)
		{
			sum = (sum + x * vec[j]) % mod;
			x = x * i % mod;
		}
		for(int j = 1; j <= k; ++j) res.push_back(sum);
	}
	return res;
}

const int N = 110;
long long x[N], y[N], ext[N];
long long f[N], g[N], h[N], dp[N]; int pn;
vector < int > Decode(vector < int > vec)
{
	pn = 0;
	vector < int > res;
	for(int i = 0; i < len; i += k)
	{
		int num = -1;
		for(int p1 = i; p1 <= i + k - 1; ++p1)
			for(int p2 = p1 + 1; p2 <= i + k - 1; ++p2)
				if(vec[p1] == vec[p2])
					num = vec[p1];
		if(num != -1 && pn <= 102)
		{
			++pn;
			x[pn] = i / k + 1, y[pn] = num;
		}
	}
	memset(f, 0, sizeof(f)); f[0] = 1;
	memset(dp, 0, sizeof(dp));
	for(int i = 1; i <= pn; ++i)
	{
		for(int j = pn; j >= 1; --j)
			f[j] = (f[j - 1] + f[j] * (mod - x[i])) % mod;
		f[0] = f[0] * (mod - x[i]) % mod;
	}
	for(int i = 1; i <= pn; ++i)
	{
		ext[i] = 1;
		for(int j = 1; j <= pn; ++j)
			if(j != i)
				ext[i] = ext[i] * (x[i] - x[j] + mod) % mod;
		ext[i] = y[i] * Inv(ext[i]) % mod;
		for(int j = 0; j <= pn; ++j) g[j] = f[j];
		for(int j = pn - 1; j >= 0; --j)
			g[j] = (g[j] + g[j + 1] * x[i] % mod + mod) % mod;
		for(int j = 0; j <= pn - 1; ++j)
			dp[j] = (dp[j] + ext[i] * g[j + 1]) % mod;
	}
//	cerr << "! "; for(int i = 0; i < 100; ++i) cerr << dp[i] << " "; cerr << '\n';
	for(int i = 0; i < 100; ++i) res.push_back(dp[i]);
	return res;
}
```
