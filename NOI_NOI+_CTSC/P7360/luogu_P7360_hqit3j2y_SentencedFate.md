Min-Max 容斥是什么。我怎么什么都不懂。

设 $\mathbb{P}$ 是质数集合，$\alpha_p(n)$ 表示 $n$ 中质因子 $p$ 的次数。

为了避免过多的东西跑到指数上去看着难受，设 $\text{pow}(x, y)$ 表示 $x^y$。

推式子：

$$
\begin{align*}
& \prod_{i_1 = 1}^{n} \prod_{i_2 = 1}^{n} \cdots \prod_{i_K = 1}^{n} \operatorname*{lcm}_{j = 1}^{K} i_j \\
= & \prod_{p \in \mathbb{P}} \text{pow}\left(p, \sum_{i_1 = 1}^{n} \sum_{i_2 = 1}^{n} \cdots \sum_{i_K = 1}^{n} \max_{j = 1}^{K} \alpha_p(i_j)\right) \\
= & \prod_{p \in \mathbb{P}} \text{pow}\left(p, \sum_{k = 1}^{\log_p n} k \sum_{i_1 = 1}^{n} \sum_{i_2 = 1}^{n} \cdots \sum_{i_K = 1}^{n} \left[k = \max_{j = 1}^{K} \alpha_p(i_j)\right]\right) \\
= & \prod_{p \in \mathbb{P}} \prod_{k = 0}^{\log_p n} \text{pow}\left(p^k, \sum_{i_1 = 1}^{n} \sum_{i_2 = 1}^{n} \cdots \sum_{i_K = 1}^{n} \left[k = \max_{j = 1}^{K} \alpha_p(i_j)\right]\right)
\end{align*}
$$

现在问题转化到了：对于给定的 $p$ 和 $k$，问有多少个 $K$ 元组 $(i_1, i_2, \dots, i_K)$ 满足 $\displaystyle k = \max_{j = 1}^{K} \alpha_p(i_j)$。

先考虑：对于给定的 $p$ 和 $k$，问有多少个 $K$ 元组 $(i_1, i_2, \dots, i_K)$ 满足 $\displaystyle k > \max_{j = 1}^{K} \alpha_p(i_j)$。由于满足 $\alpha_p(x) \ge k$ 的 $x$ 在 $[1, n]$ 内共有 $\left\lfloor\dfrac{n}{p^k}\right\rfloor$ 个，所以满足 $\alpha_p(x) < k$ 的 $x$ 在 $[1, n]$ 内共有 $n - \left\lfloor\dfrac{n}{p^k}\right\rfloor$ 个，那么满足 $\displaystyle k > \max_{j = 1}^{K} \alpha_p(i_j)$ 的 $K$ 元组 $(i_1, i_2, \dots, i_K)$ 就有 $\left(n - \left\lfloor\dfrac{n}{p^k}\right\rfloor\right)^K$ 种，差分一下就可以得到满足 $\displaystyle k = \max_{j = 1}^{K} \alpha_p(i_j)$ 的 $K$ 元组 $(i_1, i_2, \dots, i_K)$ 的个数。

如果每组询问直接枚举 $p$ 和 $k$，复杂度是 $O\left(T\dfrac{n}{\ln n} \log n \log V\right) = O(Tn \log V)$ 的，显然过不去。

注意到，$\left(n - \left\lfloor\dfrac{n}{p^k}\right\rfloor\right)^K$ 这个式子，有除号，有下取整，再注意到数据范围，$T$ 是 $10^3$，单次询问 $n$ 是 $10^6$，这不是典中典中典整除分块状物，所以可以 $O(T \sqrt n \log V)$ 解决了。

一个比较有趣的事实是，笔者做过的整除分块和莫反后整除分块题，$T$ 全是 $10^3$，$n$ 全是 $10^6$ 或 $10^7$。

---

写代码的时候发现不对劲了。如果直接整除分块的话，差分这个东西怎么处理呢。对于 $\dfrac{n}{p^k}$ 相等的，$\dfrac{n}{p^{k + 1}}$ 不见得相等啊。

然后发现是我饭堂了。对于 $\le \sqrt n$ 的质数暴力处理，这样对于 $> \sqrt n$ 的质数，$p$ 的次数最大就只能是 $1$ 了。

```cpp
#include <cstdio>
#include <vector>
namespace FastIn
{
	const int S = 4e6 + 7;
	char *p1, *p2, buf[S];
	#define gc() (p1 == p2 && (p2 = (p1 = buf) + fread(buf, 1, S, stdin), p1 == p2) ? EOF : *p1++)
	inline void read(int &x)
	{
		x = 0;
		char c = gc();
		while (c < '0' || c > '9')
			c = gc();
		for (; c >= '0' && c <= '9'; c = gc())
			x = (x << 3) + (x << 1) + (c & 15);
	}
	inline void readstr(char *s)
	{
		int l = 0; char c = gc();
		while (c < '0' || c > '9')
			c = gc();
		for (; c >= '0' && c <= '9'; c = gc())
			s[++l] = c;
		s[++l] = 0;
	}
}
using FastIn::read;
using FastIn::readstr;
const int MAXN = 1e6 + 7, mod = 998244353, phimod = 998244352, phiphimod = 402653184;
inline int qpow(int a, int b, const int &p)
{
	int res = 1;
	for (; b; a = (long long)(a) * a % p, b >>= 1)
		(b & 1) && (res = (long long)(res) * a % p);
	return res;
}
int T, n = 1000000, ans, mnp[MAXN], c[MAXN], invc[MAXN];
long long K;
char strK[107];
std::vector<int> p;
inline void sieve()
{
	for (int i = 2, ij; i <= n; ++i)
	{
		!mnp[i] && (p.push_back(mnp[i] = i), true);
		for (const int &j : p)
			if ((ij = i * j) > n)
				break;
			else if (j == mnp[i])
			{
				mnp[ij] = j;
				break;
			}
			else
				mnp[ij] = j;
	}
}
inline void prework()
{
	sieve(), c[0] = invc[0] = 1;
	for (int i = 1; i <= n; ++i)
		c[i] = mnp[i] == i ? mnp[i] : 1, c[i] = (long long)(c[i - 1]) * c[i] % mod;
	invc[n] = qpow(c[n], mod - 2, mod);
	for (int i = n - 1; i; --i)
		invc[i] = (long long)(invc[i + 1]) * (mnp[i + 1] == i + 1 ? mnp[i + 1] : 1) % mod;
}
inline void solve()
{
	read(n), readstr(strK), K = 0, ans = 1;
	for (int i = 1; strK[i]; ++i)
		K = (K << 3) + (K << 1)  + (strK[i] & 15), K >= phiphimod && (K = K % phiphimod + phiphimod);
	int pi = 0;
	for (const int &pr : p)
	{
		if (pr * pr > n)
			break;
		++pi; int k = 1, exps = 0, lst = 0, cur = 0;
		for (int prk = pr; prk <= n; ++k, prk *= pr, lst = cur)
			cur = qpow(n - n / prk, K, phimod),
			exps = (exps + (long long)(cur - lst) * (k - 1)) % phimod + phimod,
			exps >= phimod && (exps -= phimod);
		lst = cur, cur = qpow(n, K, phimod),
		exps = (exps + (long long)(cur - lst) * (k - 1)) % phimod + phimod,
		exps >= phimod && (exps -= phimod),
		ans = (long long)(ans) * qpow(pr, exps, mod) % mod;
	}
	int nK = qpow(n, K, phimod);
	for (int l = p[pi], r = p[pi]; l <= n && r <= n; l = r + 1)
		r = (n / (n / l)),
		ans = (long long)(ans) * qpow(
			(long long)(c[r]) * invc[l - 1] % mod,
			(nK + phimod - qpow(n - n / l, K, phimod)) % phimod,
			mod
		) % mod;
	printf("%d\n", ans);
}
int main()
{
	for (prework(), read(T); T; --T)
		solve();
	return 0;
}
// 指针偏过半百的回目，定命滑向残篇的序章
// 51
```
