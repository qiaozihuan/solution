题目给了一堆复杂的东西，先化简一下。

先给出结论：$E(l,r)=\varphi(P(l,r))$。

::::info[Proof]{open}
比较简略，以下除法全部写作倒数形式。

不妨设

$$g(n)=\sum_{d\mid n}\mu^2(d)\varphi^{-1}(d)$$

它是个积性函数，对于质数幂可得 $g(p^k)=p(p-1)^{-1}$，并有

$$n\varphi^{-1}(n)=\prod_{p\mid n}p(p-1)^{-1}=g(n)$$

所以 

$$\Psi(x, y)=\gcd(x,y)\varphi^{-1}(\gcd(x,y))$$

根据经典定理

$$\varphi(xy)=\varphi(x)\varphi(y)\gcd(x,y)\varphi^{-1}(\gcd(x,y))$$

代入 $E(l,r)$ 可得：

$$E(l,r)=\varphi(P(l,r))$$

::::

根据费马小定理，现在我们要计算 $\varphi(P(l,r))\bmod (10^9+6)$，设 $S$ 为 $s_l\sim s_r$ 中质因子集合，有

$$\varphi(P(l,r))=P(l,r)\prod_{p\in S}p(p-1)^{-1}$$

$M=10^9+6$ 不是质数，不能直接求逆元。但 $M=2\times (5\times 10^8+3)$，两者都是质数，可以分别维护然后 CRT 合并，我们写 $x=a2^p=b(5\times 10^8+3)^q$，就容易实现乘除操作。

考虑回答询问，每个质因子 $p$ 的 $p(p-1)^{-1}$ 只用算一次，显然一个数分解出的 $p$ 很少，把每种 $p$ 看作颜色然后类似 P1972，扫描线 + BIT 维护即可，复杂度单 $\log$。

需要预先分解每个 $s_i$，由于值域大无脑 rho 即可，要先筛去小质数，不然常数比较大。

::::info[code]
```cpp
#include <bits/stdc++.h>
using namespace std;

using i64 = long long;
using ui64 = unsigned long long;
using i128 = __int128;
using ui128 = unsigned __int128;
using f4 = float;
using f8 = double;
using f16 = long double;

template<class T>
bool chmax(T &a, const T &b){
	if(a < b){ a = b; return true; }
	return false;
}

template<class T>
bool chmin(T &a, const T &b){
	if(a > b){ a = b; return true; }
	return false;
}

constexpr int P = 1000000007, Q = 500000003;

namespace math {
	int mul(int a, int b, int p) { return 1LL * a * b % p; }
	int qpow(int a, int b, int p) {
		int res = 1;
		while (b) {
			if (b & 1) res = mul(res, a, p);
			b >>= 1;
			a = mul(a, a, p);
		}
		return res;
	}
	
	// Miller-rabin
	constexpr int tester[] = {2, 7, 61}, T = 3;
	bool rabin(int n) {
		if ((1 ^ (n & 1)) || (n < 3)) return n == 2;
		if (n % 3 == 0) return n == 3;
		int u = n - 1, t = 0;
		while (1 ^ (u & 1)) u >>= 1, t++;
		for (int i = 0; i < T; i++) {
			int a = qpow(tester[i], u, n);
			if (a <= 1) continue;
			for (int j = 1; j <= t; j++) {
				if (a == n - 1) break;
				a = mul(a, a, n);
				if (j == t) return false;
			}
		}
		return true;
	}

	// Pollard-Rho
	constexpr int mask = 127;
	mt19937 rng(0);
	int next(int x, int c, int n) { return (mul(x, x, n) + c) % n; }
	
	int rho(int n) {
		if (n == 4) return 2;
		int s = 0, t = 0, c = rng() % n;
		if (c == n - 2 || c == 0) c++;
		for (int k = 1;; k <<= 1) {
			int cnt = 1;
			s = t;
			for (int j = 1; j <= k; j++) {
				t = next(t, c, n);
				if (s == t) {
					int x = __gcd(cnt, n);
					if (x == 1) return n;
					else return x;
				}
				
				if (mul(cnt, t + n - s, n) == 0) {
					int x = __gcd(cnt, n);
					if (x == 1) return n;
					else return x;
				}
				
				cnt = mul(cnt, t + n - s, n);
				if (!(j & mask)) {
					int x = __gcd(cnt, n);
					if (x != 1) return x;
				}
			}
		}
		return 1;
	}
	
	// n <= 10^9
	const int small[] = {2, 3, 5, 7, 11, 13, 17, 19, 23};
	vector<pair<int, int>> fact(int n) {
		vector<pair<int, int>> res;
		for (auto p : small) {
			while (n % p == 0) {
				if (res.empty() || res.back().first != p) res.emplace_back(p, 0);
				res.back().second++;
				n /= p;
			}
		}
		
		function<void(int)> solve = [&](int x) {
			if (x == 1) return;
			
			if (rabin(x)) {
				if (res.empty() || res.back().first != x) res.emplace_back(x, 0);
				res.back().second++;
				return;
			}
			
			int d = x;
			while (d == x) d = rho(x);
			solve(d), solve(x / d);
		};
		solve(n); return res;
	}
	
	// x mod (P - 1)
	struct Modular {
		int val = 1, z1 = 0, z2 = 0;
		Modular() {} 
		Modular(int x) {
			z2 = __builtin_ctz(x);
			if (x % Q == 0) z1 = 1, x /= Q;
			val = x % Q;
		}
		
		Modular operator*(Modular x) {
			Modular res;
			res.val = 1LL * val * x.val % Q;
			res.z1 = z1 + x.z1, res.z2 = z2 + x.z2;
			return res;
		}
		
		Modular pow(int e) {
			Modular res;
			res.val = qpow(val, e, Q);
			res.z1 = z1 * e, res.z2 = z2 * e;
			return res;
		}
		
		Modular inv() {
			Modular res;
			res.val = qpow(val, Q - 2, Q);
			res.z1 = -z1, res.z2 = -z2;
			return res;
		}
		
		int raw() {
			int res = ((z1 ? 0 : val) + 1LL * Q * ((z2 ? 0 : 1) - (z1 ? 0 : val))) % (P - 1);
			if (res < 0) res += P - 1;
			return res;
		}
	};
}
using math::Modular;

struct BIT {
	int n; vector<Modular> c;
	BIT(int n) : n(n), c(n + 1) {}
	void upd(int x, Modular v) {
		for (x++; x <= n; x += x & -x) c[x] = c[x] * v;
	}
	Modular qry(int x) {
		Modular ans;
		for (x++; x; x -= x & -x) ans = ans * c[x];
		return ans;
	}
	
	Modular qry(int l, int r) {
		return qry(r) * qry(l - 1).inv();
	}
};

signed main() {
	ios::sync_with_stdio(0);
	cin.tie(0), cout.tie(0);
	
	int n, q;
	cin >> n >> q;
	
	vector<vector<pair<int, int>>> fac(n);
	for (int i = 0, x; i < n; i++) {
		cin >> x, fac[i] = math::fact(x);
	}
	
	vector<vector<array<int, 3>>> qry(n);
	for (int i = 0, l, r, k; i < q; i++) {
		cin >> l >> r >> k;
		l--, r--;
		qry[r].push_back({l, k, i});
	}
	
	BIT bit(n);
	map<int, int> last;
	auto add = [&](int i) {
		for (auto [p, e] : fac[i]) {
			Modular X(p), Y(p - 1);
			if (last.count(p)) bit.upd(last[p], X * Y.inv());
			bit.upd(i, X.pow(e - 1) * Y), last[p] = i;
		}
	};
	
	vector<int> ans(q);
	for (int r = 0; r < n; r++) {
		add(r);
		for (auto [l, k, id] : qry[r]) {
			ans[id] = math::qpow(k, bit.qry(l, r).raw(), P);
		}
	}
	
	for (int i = 0; i < q; i++) cout << ans[i] << '\n';
	return 0;
}
```
::::
