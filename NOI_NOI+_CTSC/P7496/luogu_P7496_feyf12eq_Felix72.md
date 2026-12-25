主观难度评价（参考 LCA 的题目难度向度，$[1, 7]$ 代表从红到黑）：

$$
\textcolor{FF6347}{难度：6} \\
\textcolor{FF8C00}{冷度：-} \\
\textcolor{F8D000}{科技度：6} \\
\textcolor{32CD32}{特异度：-} \\
\textcolor{20B2AA}{刻意度：5} \\
\textcolor{1E90FF}{硬度：6} \\
\textcolor{EE82EE}{码度：-}
$$

---

主要说一下思路，式子的推导本身是不难的。

前置知识：基本的数论式子推导能力；欧拉反演。

记值域为 $m$。

方差等于 $\frac{1}{n}\sum_{i = 1}^{n} a_i^2 - \frac{1}{n^2}(\sum_{i = 1}^{n}a_i)^2$。记前一项为 $A$，后一项为 $B$。

对于 $A$，我们用容斥原理（这里指整体减空白的一步容斥，并非子集容斥）计算出对于 $x \in [1, m]$，有多少 $(i, j)$ 满足 $\gcd(a_i, b_j) = x$，则 $A$ 可以根据这些值直接计算。注意乘上排列的贡献 $(n - 1)!$。

对于 $B$，考虑二次幂的组合意义，即选出两个元素的方案。这里需要注意，若我们选出了两个相同的 $a_i$，则排列的贡献是 $(n - 1)!$；若选出不同的 $(a_i, a_j)$，这个贡献是 $(n - 2)!$。

这个贡献不一样啊，我们肯定要分开计算。不妨容斥计算，考虑计算

$$
B_0 = \frac{1}{n^2}\sum_{x \in a}\sum_{y \in b} \gcd(x, y) \sum_{v \in a}\sum_{w \in b} \gcd(v, w)
\\
B_1 = \frac{1}{n^2}\sum_{x \in a}\sum_{y \in b} \gcd(x, y) \sum_{z \in b} \gcd(x ,z)
\\
B_2 = \frac{1}{n^2}\sum_{x \in b}\sum_{y \in a} \gcd(x, y) \sum_{z \in a} \gcd(x ,z)
\\
B_3 = \frac{1}{n^2}\sum_{x \in a}\sum_{y \in b}\gcd(x, y)^2
$$

其中 $a, b$ 是两个数组，可以视作 $\text{multiset}$。

那么贡献为 $(n - 1)!$ 的部分是 $B_3$，$(n - 2)!$ 的部分是 $B_0 - B_1 - B_2 + B_3$。

用欧拉反演代入 $(x, y)$，即 $(x, y) = \sum_{d} [d|x][d|y]\varphi(d)$，交换求和顺序后可以做到 $O(m\ln m)$ 预处理，$O(m \ln m)$ 计算 $B_0, B_1, B_2, B_3$。

式子的计算见代码。

```cpp
/* 省选：2026.3.7 */
/* Hatsune Miku x Kasane Teto */
#include <bits/stdc++.h>
#define lowbit(x) ((x) & (-(x)))
using namespace std;

const int N = 1000010, mod = 1e9 + 7;
inline void Plus(int &now, int add) {now += add; while(now >= mod) now -= mod;}
inline void Plus(long long &now, long long add) {now += add; while(now >= mod) now -= mod;}
inline long long qpow(long long a, long long b)
{
	long long ans = 1;
	while(b)
	{
		if(b & 1) ans = ans * a % mod;
		b >>= 1, a = a * a % mod;
	}
	return ans;
}
long long fac[N], inv[N];
inline long long C(int n, int m) {return fac[n] * inv[m] % mod * inv[n - m] % mod;}
int pri[N], pn, mu[N]; long long phi[N]; bitset < N > vis;
inline int Gcd(int x, int y) {return ((y == 0) ? x : Gcd(y, x % y));}
inline void init_math()
{
	int v = 1000000;
	
	// 预处理阶乘和对应逆元 
	fac[0] = inv[0] = 1;
	for(int i = 1; i <= v; ++i) fac[i] = fac[i - 1] * i % mod;
	inv[v] = qpow(fac[v], mod - 2);
	for(int i = v - 1; i >= 1; --i) inv[i] = inv[i + 1] * (i + 1) % mod;
	
	// 筛出 phi 函数和 mu 函数 
	mu[1] = phi[1] = 1;
	for(int i = 2; i <= v; ++i)
	{
		if(!vis[i])
		{
			// 是质数 
			pri[++pn] = i;
			mu[i] = -1;
			phi[i] = i - 1;
		}
		for(int j = 1; j <= pn && pri[j] * i <= v; ++j)
		{
			vis[i * pri[j]] = true; // 不是质数 
			mu[i * pri[j]] = mu[i] * (mod - 1) % mod;
			phi[i * pri[j]] = phi[i] * (pri[j] - 1);
			if(i % pri[j] == 0)
			{
				mu[i * pri[j]] = 0;
				phi[i * pri[j]] = phi[i] * pri[j];
				break;
			}
		}
	}
}
int n, m, s[2][N];

namespace Sol_A
{
	int buc[2][N]; long long f[N];
	inline int calc()
	{
		long long sum = 0;
		for(int op = 0; op <= 1; ++op)
		{
			// buc[0 / 1][i] 表示有多少个数字是 i 的倍数 
			for(int i = 1; i <= n; ++i) ++buc[op][s[op][i]];
			for(int i = 1; i <= m; ++i)
				for(int j = 2 * i; j <= m; j += i)
					buc[op][i] += buc[op][j];
		}
		for(int i = m; i >= 1; --i)
		{
			f[i] = 1ll * buc[0][i] * buc[1][i] % mod;
			for(int j = 2 * i; j <= m; j += i)
				f[i] = (f[i] - f[j] + mod) % mod;
		}
		for(int i = 1; i <= m; ++i)
			Plus(sum, 1ll * i * i % mod * f[i] % mod);
		sum = sum * fac[n - 1] % mod;
		
		sum = sum * qpow(n, mod - 2) % mod;
		return sum;
	}
}

namespace Sol_B
{
	int buc[2][N]; long long f[2][N];
	inline int calc(long long A)
	{
		long long sum = 0;
		for(int op = 0; op <= 1; ++op)
		{
			// buc[0 / 1][i] 表示有多少个数字是 i 的倍数 
			for(int i = 1; i <= n; ++i) ++buc[op][s[op][i]];
			for(int i = 1; i <= m; ++i)
				for(int j = 2 * i; j <= m; j += i)
					buc[op][i] += buc[op][j];
		}
		
		long long B[4] = {0, 0, 0, A * n % mod * inv[n - 1] % mod};
		for(int i = 1; i <= m; ++i)
			Plus(B[0], phi[i] * buc[0][i] % mod * buc[1][i] % mod);
		B[0] = B[0] * B[0] % mod;
		
		for(int op = 0; op <= 1; ++op)
		{
			for(int i = 1; i <= m; ++i)
				f[op][i] = phi[i] * buc[op][i] % mod;
			for(int i = m; i >= 1; --i)
				for(int j = 2 * i; j <= m; j += i)
					Plus(f[op][j], f[op][i]);
		}
		
		for(int i = 1; i <= n; ++i)
			Plus(B[1], f[1][s[0][i]] * f[1][s[0][i]] % mod);
		
		for(int i = 1; i <= n; ++i)
			Plus(B[2], f[0][s[1][i]] * f[0][s[1][i]] % mod);
		
		long long C[2] = {0, 0};
		C[0] = (B[0] - B[1] - B[2] + B[3] + mod * 2) % mod * fac[n - 2] % mod;
		C[1] = B[3] * fac[n - 1] % mod;
		sum = (C[0] + C[1]) % mod;
		
		sum = sum * qpow(n, mod - 2) % mod * qpow(n, mod - 2) % mod;
		return sum;
	}
}

int main()
{
//	freopen("text.in", "r", stdin);
//	freopen("prog.out", "w", stdout);
	ios::sync_with_stdio(false);
	cin.tie(0), cout.tie(0);
	init_math();
	cin >> n;
	for(int i = 0; i <= 1; ++i)
		for(int j = 1; j <= n; ++j)
			cin >> s[i][j], m = max(m, s[i][j]);
	int A = Sol_A::calc(), B = Sol_B::calc(A);
	cout << (A - B + mod) % mod << '\n';
	return 0;
}
```
