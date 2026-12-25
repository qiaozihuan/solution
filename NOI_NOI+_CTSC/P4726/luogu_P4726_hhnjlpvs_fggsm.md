## 1. 题意与分析

给出 $n-1$ 次多项式 $A(x)$，求一个 $\bmod{\:x^n}$ 下的多项式 $B(x)$，满足 $B(x) \equiv \text e^{A(x)}$。系数对 $998244353$ 取模。

首先，$e^{A(x)}$ 肯定是不好求的，那就用对数把它拉下来吧，接着给它搞成一个方程，变成：

$$ \ln B(x) - A(x) = 0 $$

接下来解出这个就行了。

## 2. 牛顿迭代法
想必大部分人都知道牛顿迭代法基本形式：

$$ x_{k+1} = x_k - \frac{f(x_k)}{f'(x_k)} $$

这个 $k$ 越大，得出的解就越精确。

现在，让我们把 $x$ 换成 $B(x)$：

$$ B_{k+1} = B_k - \frac{f(B_k)}{f'(B_k)} \\ \text{where} \ f(B) = \ln B - A$$

这看起来有点奇怪，$f(B)$ 是一个传入参数是函数的函数，我们要怎么对它求导呢？

有些人可能会想到泛函，不过这里其实不需要这么复杂，由于 $B$ 是一个多项式函数，我们可以运用一个叫做**形式导数**的东西，它的定义如下：

$$ f'(x) = \sum_{k=1}^{n}a_kkx^{k-1} \\ \text{where}\ f(x)=\sum_{k=0}^{n}a_kx^k$$

似乎这就是幂函数的求导，不过，它允许我们将函数参数中的多项式函数看作一个值，所以，让我们计算一下 $f'(B)$：

$$ f'(B) = (\ln B - A)' = \frac{1}{B}$$

请注意：这里是对 $B$ 求导，把 $A$ 看成常数。

代回去：

$$ B_{k+1} = B_k - \frac{f(B_k)}{f'(B_k)} \\ = B_k - \frac{\ln B_k - A}{\frac{1}{B_k}} = B_k - B_k(\ln B_k - A)$$

整理得到：

$$ B_{k+1} = B_k \times (1 + A - \ln B_k) $$

因为保证 $a_0 = 0$，所以 $B(0)=e^{A(0)}=1$，因此 $B$ 的常数项为 $1$。

我们可以设 $B_k$ 长度为 $m$，因为牛顿迭代的二次收敛性，如果我们迭代到 $B_{k+1}$，那么前 $2m$ 项是可以保证正确的，可以直接截断到前 $2m$ 项。

一共迭代 $\mathcal O(\log n)$ 次，每个迭代计算都是 $\mathcal O(n \log n)$，所以最终复杂度就是 $\mathcal O(n \log n)$ 了。

## 3. 代码实现
```
#include <bits/stdc++.h>
#define ll long long
#define usn unsigned
#define MOD 998244353
using namespace std;

const int G = 3;

int n;
vector<int> a;

// 快速幂，没啥可说 
int qpow(int a, int b) {
	int res = 1;
	while (b) {
		if (b & 1) res = 1LL * res * a % MOD;
		a = 1LL * a * a % MOD;
		b >>= 1;
	}
	return res;
}

void ntt(vector<int> &a, bool inv) {
	int n = a.size();
	for (int i = 1, j = 0; i < n; i++) {
		int bit = n >> 1;
		for (; j & bit; bit >>= 1) j ^= bit;
		j ^= bit;
		if (i < j) swap(a[i], a[j]);
	}
	for (int len = 2; len <= n; len <<= 1) {
		int wlen = qpow(G, (MOD - 1) / len);
		if (inv) wlen = qpow(wlen, MOD - 2);
		for (int i = 0; i < n; i += len) {
			int w = 1;
			for (int j = 0; j < len / 2; j++) {
				int u = a[i + j], v = 1LL * a[i + j + len / 2] * w % MOD;
				a[i + j] = (u + v) % MOD;
				a[i + j + len / 2] = (u - v + MOD) % MOD;
				w = 1LL * w * wlen % MOD;
			}
		}
	}
	if (inv) {
		int inv_n = qpow(n, MOD - 2);
		for (int i = 0; i < n; i++)
			a[i] = 1LL * a[i] * inv_n % MOD;
	}
}

// 多项式乘法 
vector<int> mulPo(vector<int> a, vector<int> b) {
	int n = a.size(), m = b.size();
	int sz = 1;
	while (sz < n + m - 1) sz <<= 1;
	a.resize(sz);
	b.resize(sz);
	// ntt 
	ntt(a, false);
	ntt(b, false);
	for (int i = 0; i < sz; i++)
		a[i] = 1LL * a[i] * b[i] % MOD;
	// 逆ntt 
	ntt(a, true);
	a.resize(n + m - 1);
	return a;
}


// 求逆，当然也是牛顿迭代法 
vector<int> invPo(const vector<int> &a, int n) {
	vector<int> res;
	res.push_back(qpow(a[0], MOD - 2));
	int m = 1;
	while (m < n) {
		m <<= 1; // m*=2
		vector<int> tmp;
		for (int i = 0; i < min((int)a.size(), m); i++)
			tmp.push_back(a[i]);
		vector<int> f = res;
		f.resize(m);
		tmp = mulPo(tmp, f);
		for (int i = 0; i < (int)tmp.size(); i++)
			tmp[i] = (MOD - tmp[i]) % MOD;
		tmp[0] = (tmp[0] + 2) % MOD;
		res = mulPo(res, tmp);
		res.resize(m);
	}
	res.resize(n);
	return res;
}

// 多项式求导 
vector<int> derivPo(vector<int> a) {
	if (a.empty()) return {};
	vector<int> res(a.size() - 1);
	for (int i = 1; i < (int)a.size(); i++)
		res[i - 1] = 1LL * a[i] * i % MOD;
	return res;
}


// 多项式积分，没啥好说的 
vector<int> integPo(vector<int> a) {
	vector<int> res(a.size() + 1);
	res[0] = 0;
	for (int i = 0; i < (int)a.size(); i++)
		res[i + 1] = 1LL * a[i] * qpow(i + 1, MOD - 2) % MOD;
	return res;
}

// 多项式ln 
vector<int> lnPo(const vector<int> &a, int n) {
	vector<int> da = derivPo(a);  // B'(x)
	vector<int> inva = invPo(a, n);  // 1/B(x) 
	vector<int> res = mulPo(da, inva); // B'(x)/B(x)
	res = integPo(res); // 积回去变成ln B 
	res.resize(n);
	return res;
}

// 主要计算 
// 计算 B_k+1 = B_k * (1 + A - ln B_k)
vector<int> expPo(const vector<int> &a, int n) {
	vector<int> res; // 实际上是 B
	res.push_back(1);
	int m = 1;
	while (m < n) {
		m <<= 1; // m *= 2
		vector<int> tmp = lnPo(res, m); // ln B
		for (int i = 0; i < min(m, (int)a.size()); i++)
			tmp[i] = (a[i] - tmp[i] + MOD) % MOD; // A - ln B
		tmp[0] = (tmp[0] + 1) % MOD; // 加个 1 
		res = mulPo(res, tmp); // 乘个B 
		res.resize(m);   // 截断到前2m项（上面*2了） 
	}
	res.resize(n);
	return res;
}

int main() {
	ios::sync_with_stdio(false);
	cin.tie(0);
	cin >> n;
	a.resize(n);
	for (int i = 0; i < n; i++)
		cin >> a[i];
	vector<int> res = expPo(a, n);
	for (int i = 0; i < n; i++) {
		cout << res[i] << " ";
	}
	return 0;
}

```

主要难点在多项式计算的实现。~~所以这题其实不是那么难。~~
