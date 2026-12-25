本文摘自[浅谈形式幂级数&多项式（1）](https://cloudspots.github.io/hexo/2026/07/26/formal-power-series-1/)，作者是我。进行了微小的改动。

> 那个页面的 $\KaTeX$ 渲染应该有一定量的问题，正在研究怎么修（其实对于有些东西的问题更大，根本无法正常渲染）。

---

## 牛顿迭代

后面很多东西都依赖于这个牛顿迭代，所以我们先说明一下。

给定 $G$（的系数序列，下同），我们想要求一个 $f$，满足 $G(f(x))\equiv 0\pmod{x^n}$。

这里方程的解应当是 $f$，而不是 $x$。

我们考虑倍增。如果我们已经求出了一个 $f_0$，满足 $G(f_0(x))\equiv x\pmod{x^{\lceil\frac{n}{2}\rceil}}$。

我们对 $G$（关于 $f$）在 $f_0$ 处泰勒展开（实际上就是换种方法求出了系数序列，所以我们没必要讨论收敛性），得到：

$$ G(f)=\sum_{i\ge 0} \dfrac{\frac{\mathrm d^iG}{\mathrm df^i}(f_0)}{i!}(f-f_0)^i $$

你可能会注意到这里有求值，但是其实只是进行了复合而已，得到了一个关于 $x$ 的系数序列（而不是关于 $f$）。

显然，上式在模 $x^n$ 意义下也成立。

显然 $f_0\equiv f\pmod{x^{\lceil\frac{n}{2}\rceil}}$，所以 $f-f_0\equiv 0\pmod{x^{\lceil\frac{n}{2}\rceil}}$。进一步地，我们有 $(f-f_0)^2\equiv 0\pmod{x^n}$。

这不就做完了吗，$i\ge 2$ 的项在模 $x^n$ 意义下都是无意义的。

$$ G(f)\equiv G(f_0)+(f-f_0)\dfrac{\mathrm dG}{\mathrm df}(f_0)\pmod{x^n}$$

形式幂级数求导是极其简单的，于是你可以直接求出 $f$。

每一轮时间复杂度 $O(n\log n)$，所以总时间复杂度 $T(n)=T\left(\dfrac{n}{2}\right)+O(n\log n)=O(n\log n)$。

只有一个问题就是如何求出 $G(f(x))\equiv 0\pmod x$ 的解，这个需要具体情况具体分析，但一般都不难。

## 求逆

求 $g$ 的乘法逆。

可以牛顿迭代，所以我们考虑倍增。

首先如果 $[x^0]f(x)=0$，显然是无解的。

那么假设我们求出了模 $x^{n}$ 的解 $f_0$，试图求模 $x^{2n}$ 的解。

我们考虑 $f-f_0\equiv 0\pmod{x^n}$，两边平方 $f^2-2ff_0+f_0^2\equiv 0\pmod{x^{2n}}$。

出现了奇怪的情况，但是我们考虑两边同乘 $g$，消掉一个 $f$，得到 $f-2f_0+gf_0^2\equiv 0\pmod{x^{2n}}$。

直接做就行。OI-wiki 上的公式是 $f\equiv f_0(2-gf_0)\pmod{x^{2n}}$，本质相同。

时间复杂度 $T(n)=T\left(\dfrac{n}{2}\right)+O(n\log n)=O(n\log n)$。

那么在非取整意义下的除法可以由 $\dfrac{F}{G}=FG^{-1}$ 来定义，时间复杂度 $O(n\log n)$。

:::info[常数优化]

注意到 $f_0(2-gf_0)$ 次数为 $4n$。

那么我们只需要将 $g$ 和 $f_0$ 分别扩展到 $4n$ 项，然后 NTT，再逐位运算即可。最后 INTT 回来，然后截断到 $\bmod x^{2n}$。

$2$ 是常数，所以在 NTT 的多点求值意义下无论是多少都是 $2$，所以 $\operatorname{NTT}(2)$ 必然每一项都是 $2$。

[$807\mathrm{ms}$](https://www.luogu.com.cn/record/288809549)$\to$[$543\mathrm{ms}$](https://www.luogu.com.cn/record/288811511)。

:::

## $\ln$

这个倒是简单，你注意到 $\ln(f(x))=\displaystyle\int \dfrac{f'(x)}{f(x)}\mathrm dx$……差个常数项。我们考虑 $\ln$ 是 $\exp$ 的反函数，而 $\exp$ 出来的结果必然满足常数项为 $1$（若原多项式常数项不为 $0$，则根据泰勒展开 $\exp$ 不存在；否则 $\exp$ 的常数项为 $1$），所以 $\ln$ 的常数项必然为 $0$。

$O(n\log n)$。

## $\exp$

$\exp$ 比 $\ln$ 困难，怎么回事呢。

依旧求 $\exp(g(x))$。

构造 $G(f(x))=\ln(f(x))-g(x)$ 牛顿迭代即可。时间复杂度 $O(n\log n)$，常数较大。

:::info[sub&code]

[sub](https://www.luogu.com.cn/record/289008985)，跑得很慢，不知为何。

```cpp
#include <cstdio>
#include <vector>
#include <cassert>
#include <algorithm>

using namespace std;

unsigned long long qpow(unsigned long long x, unsigned long long y)
{
	unsigned long long ans = 1;
	do
	{
		if(y & 1) ans = ans * x % 998244353;
		x = x * x % 998244353;
	} while(y >>= 1);
	return ans;
}

class poly
{
public:
	vector<unsigned long long> val;
	poly(size_t k) : val(k) {}
	poly(const vector<unsigned long long> &r) : val(r) {}
	poly(const poly &r) : val(r.val) {}
	void dif()
	{
		int n = val.size();
		for(int i=(n>>1);i>=1;i>>=1)
		{
			unsigned long long omega = qpow(3, 998244352 / (i << 1));
			for(int j=0;j<n;j+=(i<<1))
			{
				unsigned long long mul = 1;
				for(int k=0;k<i;k++)
				{
					unsigned long long alpha = val[j+k], beta = val[i+j+k];
					val[j+k] = (alpha + beta) % 998244353;
					val[i+j+k] = (alpha - beta + 998244353) % 998244353 * mul % 998244353;
					mul = mul * omega % 998244353;
				}
			}
		}
	}
	void dit(bool INTT)
	{
		int n = val.size();
		for(int i=1;i<n;i<<=1)
		{
			unsigned long long omega = qpow(332748118, 998244352 / (i << 1));
			for(int j=0;j<n;j+=(i<<1))
			{
				unsigned long long mul = 1;
				for(int k=0;k<i;k++)
				{
					unsigned long long alpha = val[j+k], beta = val[i+j+k] * mul % 998244353;
					val[j+k] = (alpha + beta) % 998244353;
					val[i+j+k] = (alpha - beta + 998244353) % 998244353;
					mul = mul * omega % 998244353;
				}
			}
		}
		if(INTT)
		{
			unsigned long long px = qpow(n, 998244351);
			for(auto &x : val) x = x * px % 998244353;
		}
	}
	unsigned long long &operator[](size_t pos) { return val[pos]; }
	unsigned long long operator[](size_t pos) const { return val[pos]; }
	friend poly operator+(const poly &x, const poly &y)
	{
		assert(x.val.size() == y.val.size());
		poly res(vector<unsigned long long>(x.val.size(), 0));
		for(int i=0;i<x.val.size();i++) res[i] = (x[i] + y[i]) % 998244353;
		return res;
	}
	friend poly operator-(const poly &x, const poly &y)
	{
		assert(x.val.size() == y.val.size());
		poly res(x.val.size());
		for(int i=0;i<x.val.size();i++) res[i] = (x[i] - y[i] + 998244353) % 998244353;
		return res;
	}
	friend poly dot(const poly &x, const poly &y)
	{
		assert(x.val.size() == y.val.size());
		int n = x.val.size();
		assert(n == 1 << __lg(n));
		poly nx(n);
		for(int i=0;i<n;i++) nx[i] = x[i] * y[i] % 998244353;
		return nx;
	}
	void resize(size_t x) { assert(x == (1 << __lg(x))); val.resize(x); }
	poly trunc(size_t x) const { assert(x <= val.size()); vector<unsigned long long> res; for(int i=0;i<x;i++) res.push_back(val[i]); return res; }
	poly expand(size_t x) const { assert(x >= val.size()); vector<unsigned long long> res = val; for(int i=val.size();i<x;i++) res.push_back(0); return res; }
	friend poly operator*(const poly &x, const poly &y)
	{
		assert(x.val.size() == y.val.size());
		int n = x.val.size();
		assert(n == 1 << __lg(n));
		poly nx(2 * n), ny(2 * n);
		for(int i=0;i<n;i++) nx[i] = x[i];
		for(int i=0;i<n;i++) ny[i] = y[i];
		nx.dif();
		ny.dif();
		nx = dot(nx, ny);
		nx.dit(true);
		return nx;
	}
	poly inv() const
	{
		if(val.size() == 1) return {vector<unsigned long long>{qpow(val[0], 998244351)}};
		int n = val.size();
		poly f1 = trunc(n / 2);
		poly f1x = f1.inv(); f1x.resize(2 * n);
		f1x.dif();
		auto g = expand(2 * n);
		g.dif();
		auto res = dot(g, f1x);
		poly v2 = {vector<unsigned long long>(2 * n, 2)};
		res = dot(f1x, (v2 - res));
		res.dit(true); res.resize(n);
		return res;
	}
	poly der() const
	{
		int n = val.size();
		poly res(n);
		for(int i=1;i<n;i++)
		{
			res[i-1] = val[i] * i % 998244353;
		}
		return res;
	}
	poly integ() const
	{
		int n = val.size();
		poly res(n);
		for(int i=0;i<n-1;i++)
		{
			res[i+1] = val[i] * qpow(i+1, 998244351) % 998244353;
		}
		return res;
	}
	poly ln() const
	{
		auto res = der() * inv(); res.resize(val.size());
		res = res.integ();
		res[0] = 0;
		return res;
	}
	poly exp() const
	{
		assert(val[0] == 0);
		if(val.size() == 1) return {vector<unsigned long long>{1}};
		int n = val.size();
		auto g = trunc(n / 2).exp(); g.resize(n);
		auto v = g.ln();
		for(int i=0;i<n;i++)
		{
			v[i] = ((i == 0 ? 998244354 : 998244353) - v[i] + val[i]) % 998244353;
		}
		auto res = g * v; res.resize(n);
		return res;
	}
};

int main()
{
	int n;
	scanf("%d", &n);
	int lp = __lg(n + 1), p = (1 << lp) == n ? 1 << lp : (1 << ++lp);
	poly F(p);
	for(int i=0;i<n;i++)
	{
		scanf("%llu", &F.val[i]);
	}
	poly G = F.exp();
	for(int i=0;i<n;i++)
	{
		printf("%llu ", G.val[i]);
	}
	return 0;
}
```

:::
