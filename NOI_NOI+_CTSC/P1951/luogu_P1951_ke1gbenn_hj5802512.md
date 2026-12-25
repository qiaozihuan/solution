~~前情提要：此题解过于硬核，特别适合博士后观看。~~

正片开始。

大致题意是：

给定模数 $N$，求模 $N$ 意义下行列式为 $1$ 的 $2\times 2$ 矩阵数量：
$$
\#\{(a,b,c,d)\in(\mathbb Z/N\mathbb Z)^4: ad-bc\equiv 1\pmod N\}。
$$
答案对 $998244353$ 取模。

---

这题其实和数学题有点像，下面讲这题应该怎么推导，对于没学到这些知识的人可能有些难以理解。

记 $$SL_2(\mathbb Z/N\mathbb Z)=\{A\in M_2(\mathbb Z/N\mathbb Z):\det A=1\}。$$

中国剩余定理：若 $$N=\prod_{i=1}^k p_i^{e_i},$$ 则 $$SL_2(\mathbb Z/N\mathbb Z)\cong \prod_{i=1}^k SL_2(\mathbb Z/p_i^{e_i}\mathbb Z)。$$

因此 $$|SL_2(\mathbb Z/N\mathbb Z)|=\prod_{i=1}^k |SL_2(\mathbb Z/p_i^{e_i}\mathbb Z)|。$$

对于素数幂 $p^e$，标准结论为 $$|SL_2(\mathbb Z/p^e\mathbb Z)|=p^{3e-2}(p^2-1)。$$

于是 $$|SL_2(\mathbb Z/N\mathbb Z)|=\prod_{p^e\parallel N} p^{3e-2}(p^2-1)=N^3\prod_{p\mid N}\left(1-\frac1{p^2}\right)。$$


所以答案为 $$\boxed{N^3\prod_{p\mid N}\frac{p^2-1}{p^2}\pmod{998244353}}。$$

其中 $p$ 取遍 $N$ 的所有不同素因子。

还有一些特判：

- $N=1$ 时，模 $1$ 意义下只有零矩阵，行列式为 $0\equiv 1\pmod 1$，答案为 $1$。
- 若 $N$ 含有素因子 $998244353$，则答案模 $998244353$ 为 $0$，因为 $N^3$ 含有该因子。

---
下面讲解算法。

1. 对每组 $N$ 进行质因数分解。由于 $N\le 10^{18}$，使用 Miller–Rabin 判素 + Pollard–Rho 分解。
2. 得到所有不同素因子 $p$。
3. 若 $N=1$，输出 $1$。
4. 若存在 $p=998244353$，输出 $0$。
5. 否则计算
   $$
   ans=N^3\prod_{p\mid N}\left(1-\frac1{p^2}\right)\pmod{998244353}。
   $$
其中逆元用费马小定理计算。

时间复杂度约为每组 $\mathcal{O}(N^{1/4})$，根据时间限制可以通过，代码至此完成咯。

---

代码来了：

~~总感觉无人会看这篇题解呢。~~

```cpp
#include<bits/stdc++.h>
#define IOS ios_base::sync_with_stdio(false), cin.tie(NULL), cout.tie(NULL)
#define ll long long
#define rp(i, n) for (int i = 1; i <= (n); ++i)
using namespace std;
using u64 = unsigned long long;
using u128 = __uint128_t;

const u64 md = 998244353ULL;

u64 rstate = 88172645463325252ULL;
u64 rnd() {
	rstate ^= rstate << 13;
	rstate ^= rstate >> 7;
	rstate ^= rstate << 17;
	return rstate;
}

u64 base(int i) {
	if (i == 0) return 2ULL;
	if (i == 1) return 3ULL;
	if (i == 2) return 5ULL;
	if (i == 3) return 7ULL;
	if (i == 4) return 11ULL;
	if (i == 5) return 13ULL;
	if (i == 6) return 17ULL;
	if (i == 7) return 19ULL;
	if (i == 8) return 23ULL;
	if (i == 9) return 29ULL;
	if (i == 10) return 31ULL;
	return 37ULL;
}

u64 pw(u64 a, u64 e, u64 m) {
	u64 r = 1 % m;
	while (e) {
		if (e & 1) r = (u128)r * a % m;
		a = (u128)a * a % m;
		e >>= 1;
	}
	return r;
}

u64 gc(u64 a, u64 b) {
	while (b) {
		u64 t = a % b;
		a = b;
		b = t;
	}
	return a;
}

bool ip(u64 n) {
	if (n < 2) return false;
	for (int i = 0; i < 12; ++i) {
		u64 p = base(i);
		if (n % p == 0) return n == p;
	}
	u64 d = n - 1;
	int s = 0;
	while ((d & 1) == 0) {
		d >>= 1;
		++s;
	}
	for (int i = 0; i < 12; ++i) {
		u64 a = base(i);
		if (a % n == 0) continue;
		u64 x = pw(a, d, n);
		if (x == 1 || x == n - 1) continue;
		bool cp = true;
		for (int r = 1; r < s; ++r) {
			x = (u128)x * x % n;
			if (x == n - 1) {
				cp = false;
				break;
			}
		}
		if (cp) return false;
	}
	return true;
}

u64 pr(u64 n) {
	if (n % 2 == 0) return 2;
	if (n % 3 == 0) return 3;
	while (true) {
		u64 c = rnd() % (n - 1) + 1;
		u64 y = rnd() % (n - 1) + 1;
		u64 m = 128;
		u64 g = 1, r = 1, q = 1, x = 0, ys = 0;
		while (g == 1) {
			x = y;
			for (u64 i = 0; i < r; ++i) {
				y = ((u128)y * y % n + c) % n;
			}
			for (u64 k = 0; k < r && g == 1; k += m) {
				ys = y;
				u64 li = min(m, r - k);
				for (u64 i = 0; i < li; ++i) {
					y = ((u128)y * y % n + c) % n;
					u64 df = (x > y ? x - y : y - x);
					q = (u128)q * df % n;
				}
				g = gc(q, n);
			}
			r <<= 1;
		}
		if (g == n) {
			do {
				ys = ((u128)ys * ys % n + c) % n;
				u64 df = (x > ys ? x - ys : ys - x);
				g = gc(df, n);
			} while (g == 1);
		}
		if (g != n) return g;
	}
}

void fz(u64 n, vector<u64>& f) {
	if (n == 1) return;
	if (ip(n)) {
		f.push_back(n);
		return;
	}
	u64 d = pr(n);
	fz(d, f);
	fz(n / d, f);
}

signed main() {
	IOS;
	int T;
	cin >> T;
	while (T--) {
		u64 n;
		cin >> n;
		if (n == 1) {
			cout << 1 << '\n';
			continue;
		}
		vector<u64> f;
		fz(n, f);
		sort(f.begin(), f.end());
		f.erase(unique(f.begin(), f.end()), f.end());
		bool h = false;
		for (int i = 0; i < (int)f.size(); ++i) {
			if (f[i] == md) {
				h = true;
				break;
			}
		}
		if (h) {
			cout << 0 << '\n';
			continue;
		}
		u64 a = pw(n % md, 3, md);
		for (int i = 0; i < (int)f.size(); ++i) {
			u64 pm = f[i] % md;
			u64 p2 = (u128)pm * pm % md;
			u64 iv = pw(p2, md - 2, md);
			u64 tm = (1 + md - iv) % md;
			a = (u128)a * tm % md;
		}
		cout << a << '\n';
	}
	return 0;
}
```
