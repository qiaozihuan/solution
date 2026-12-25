两类斯特林数的列其实理解起来都不是很难，虽然我也不知道这是怎么想到的。

有标号的大部分东西都是和 EGF 有关的。

考虑置换环数量 $=1$ 的排列有多少个，有一个现成的结论是 $(n-1)!$，证明：给所有数写在一个环上，然后转动这个环有 $n$ 种方法，用那个群论里面的【忘了】即可。

给长度为 $n$ 的环的数量写成 EGF，定义 $[x^i]C=\frac{(i-1)!}{i!}=\frac1i$。

如果我们在长度为 $n$ 的序列中放 $k$ 个置换环，我们可以依次选取每个环的状态（包括大小和具体的环的样子），然后根据组合数排列在一个大小为 $n$ 的排列中。这样就是 $C^k$，然而这错了。因为有 $k$ 个环，所以每一个环可以来源于任意这 $k$ 个 $C$ 中的一个，因此有 $k!$ 种来源，答案就是 $\frac{C^k}{k!}$。

多项式快速幂比较难写，但是我会普通快速幂，双 $\log$ 跑得飞快。

等我写完多项式快速幂再把代码改成单 $\log$。

:::success[代码]
```cpp
#ifndef ERICWAN_MOD_POLYNOMIAL_HPP
#define ERICWAN_MOD_POLYNOMIAL_HPP
#include <vector>
#include <iostream>
#include <type_traits>
#include <iterator>
#include <algorithm>
namespace polynomial {
	using value_type = unsigned int;
	using calc_type = unsigned long long;
	using index_type = unsigned int;
	using log_type = unsigned int;
	using std::swap;
	using std::vector;
	using std::ostream;
	constexpr value_type calc_phi(value_type x) {
		value_type ans = x;
		for (value_type i = 2; i * i <= x; i++) {
			if (x % i == 0) {
				ans = ans / i * (i - 1);
				do {
					x /= i;
				} while (x % i == 0);
			}
		}
		if (x > 1) {
			ans = ans / x * (x - 1);
		}
		return ans;
	}
	constexpr value_type quickpower(value_type x, value_type p, value_type mod) {
		value_type ans = 1;
		while (p) {
			if (p & 1) {
				ans = calc_type(ans) * x % mod;
			}
			x = calc_type(x) * x % mod;
			p >>= 1;
		}
		return ans;
	}
	constexpr value_type constexpr_gcd(value_type a, value_type b) {
		while (b) {
			const value_type temp = b;
			b = a % b;
			a = temp;
		}
		return a;
	}
	constexpr bool have_primitive_root(value_type x) {
		if (!(x & 1)) {
			x >>= 1;
		}
		for (value_type i = 2; i * i <= x; i++) {
			if (x % i == 0) {
				do {
					x /= i;
				} while (x % i == 0);
				if (x == 1) {
					return true;
				} else {
					return false;
				}
			}
		}
		return true;
	}
	constexpr value_type primitive_root(value_type mod, value_type phi) {
		if (!have_primitive_root(mod)) {
			return 0;
		}
		value_type dcnt = 0, d[10]{}, t = phi;
		for (log_type i = 0; i < sizeof(d) / sizeof(value_type); i++) {
			d[i] = 0;
		}
		for (value_type i = 2; i * i <= t; i++) {
			if (t % i == 0) {
				d[dcnt++] = i;
				do {
					t /= i;
				} while (t % i == 0);
			}
		}
		if (t > 1) {
			d[dcnt++] = t;
		}
		for (value_type g = 1; g < mod; g++) {
			if (constexpr_gcd(g, mod) != 1) {
				continue;
			}
			bool flag = true;
			for (value_type i = 0; i < dcnt; i++) {
				if (quickpower(g, phi / d[i], mod) == 1u) {
					flag = false;
					break;
				}
			}
			if (flag) {
				return g;
			}
		}
		return 0;
	}
	template<typename T>
	void bit_reverse(index_type n, T *A) {
		vector<index_type> rev(n, index_type(0));
		for (index_type i = 1; i < n; i++) {
			rev[i] = rev[i >> 1] >> 1;
			if (i & 1) {
				rev[i] |= n >> 1;
			}
		}
		for (index_type i = 0; i < n; i++) {
			if (i < rev[i]) {
				swap(A[i], A[rev[i]]);
			}
		}
		return;
	}
	template<typename T, typename Tx, typename Ty>
	T exgcd(T a, T b, Tx &x, Ty &y) {
		if (b == 0) {
			x = 1;
			y = 0;
			return a;
		}
		T ans = exgcd(b, a % b, x, y);
		Tx X = y;
		y = x - (a / b) * y;
		x = X;
		return ans;
	}
	template<typename T>
	T CRT(T a1, T b1, T a2, T b2) {
		T q, r;
		exgcd(b1, b2, q, r);
		q = (q % b2 + b2) % b2;
		r = (r % b1 + b1) % b1;
		T mod = b1 * b2;
		q %= mod;
		r %= mod;
		return (a2 * q % mod * b1 % mod + a1 * r % mod * b2 % mod) % mod;
	}
	log_type get_k(index_type n) {
		log_type l = 0, r = 28;
		while (l < r) {
			if ((index_type(1) << ((l + r) >> 1)) >= n) {
				r = (l + r) >> 1;
			} else {
				l = ((l + r) >> 1) + 1;
			}
		}
		return l;
	}
	struct xorshift {
		unsigned long long seed;
		const unsigned long long &operator()() {
			return seed ^= (seed ^= (seed ^= seed << 5) >> 11) << 54;
		}
	} rnd{1145141919810ll};
	namespace quadratic_residue_detail {
		value_type w, mod;
		struct mod_complex {
			value_type r, i;
			mod_complex operator*(const mod_complex &b) const {
				return {value_type(((calc_type)r * b.r + (calc_type)i * b.i % mod * w) % mod),
						value_type(((calc_type)r * b.i + (calc_type)i * b.r) % mod)};
			}
		};
		mod_complex quickpower(mod_complex a, value_type b) {
			mod_complex c{1, 0};
			while (b) {
				if (b & 1) {
					c = c * a;
				}
				a = a * a;
				b >>= 1;
			}
			return c;
		}
	}
	value_type quadratic_residue(value_type a, value_type p) {
		// true if p is odd prime and a is a quadratic_residue
		quadratic_residue_detail::mod = p;
		unsigned t = rnd() % p;
		while (1) {
			quadratic_residue_detail::w = (calc_type(t) * t + p - a) % p;
			if (quickpower(quadratic_residue_detail::w, (p - 1) / 2, p) == p - 1) {
				break;
			}
			t = rnd();
		}
		value_type x = quadratic_residue_detail::quickpower({t, 1}, (p + 1) / 2).r;
		return p < x * 2 ? p - x : x;
	}
	template<typename Ta, typename Tb, typename Tc>
	void triple_NTT(index_type n, index_type m, Ta a, Tb b, Tc c);
	template<value_type mod = 998244353,
			 value_type phi = calc_phi(mod),
			 value_type g = primitive_root(mod, phi),
			 value_type max_k = __builtin_ctz(mod - 1),
			 typename = std::enable_if_t<(mod >= 2 && mod <= 2147483647 && have_primitive_root(mod))> >
	struct mod_polynomial {
		static constexpr value_type MOD = mod;
		static constexpr value_type PHI = phi;
		static constexpr value_type G = g;
		static constexpr value_type MAX_K = max_k;
		vector<value_type> data;
		mod_polynomial(size_t n = 0, value_type val = 0) : data(n, val) {}
		mod_polynomial(std::initializer_list<value_type> f) : data(f) {
			if (data.empty()) {
				data.push_back(value_type(0));
			}
		}
		mod_polynomial(const vector<value_type> &f) : data(f) {}
		mod_polynomial(vector<value_type> &&f) : data(std::move(f)) {}
		mod_polynomial(const mod_polynomial &other) : data(other.data) {}
		mod_polynomial(mod_polynomial &&other) : data(std::move(other.data)) {}
		mod_polynomial &operator=(const mod_polynomial &other) {
			if (this != &other) {
				data = other.data;
			}
			return *this;
		}
		mod_polynomial &operator=(mod_polynomial &&other) {
			if (this != &other) {
				data = std::move(other.data);
			}
			return *this;
		}
		index_type size() const {
			return data.size();
		}
		index_type degree() const {
			return data.size() - 1;
		}
		void clear() {
			data = vector<value_type>{value_type(0)};
		}
		void resize(index_type x) {
			if (x == 0) {
				clear();
			} else {
				data.resize(x, 0ll);
			}
			data.shrink_to_fit();
		}
		bool operator==(const mod_polynomial &other) const {
			return data == other.data;
		}
		bool operator!=(const mod_polynomial &other) const {
			return data != other.data;
		}
		void shrink_back_zero() {
			while (data.size() > 1 && !data.back()) {
				data.pop_back();
			}
			data.shrink_to_fit();
		}
		value_type &operator[](index_type x) {
			return data[x];
		}
		const value_type &operator[](index_type x) const {
			return data[x];
		}
		mod_polynomial &operator+=(const mod_polynomial &other) {
			if (size() < other.size()) {
				resize(other.size());
			}
			for (index_type i = 0; i < other.size(); ++i) {
				data[i] += other[i];
				if (data[i] >= mod) {
					data[i] -= mod;
				}
			}
			return *this;
		}
		mod_polynomial operator+(const mod_polynomial &b) const {
			mod_polynomial a = *this;
			a += b;
			return a;
		}
		mod_polynomial &operator-=(const mod_polynomial &other) {
			if (size() < other.size()) {
				resize(other.size());
			}
			for (index_type i = 0; i < other.size(); ++i) {
				if (data[i] < other[i]) {
					data[i] += mod - other[i];
				} else {
					data[i] -= other[i];
				}
			}
			return *this;
		}
		mod_polynomial operator-(const mod_polynomial &b) const {
			mod_polynomial a = *this;
			a -= b;
			return a;
		}
		void expand() {
			index_type n = data.size() - 1;
			n |= n >> 16;
			n |= n >> 8;
			n |= n >> 4;
			n |= n >> 2;
			n |= n >> 1;
			++n;
			resize(n);
		}
		void NTT(value_type o = G, bool need_expand = true) {
			if (need_expand) {
				expand();
			}
			index_type n = data.size();
			if (n > (index_type(1) << max_k)) {
				std::cerr << "NTT with n too big" << std::endl;
				exit(1);
			}
			o = quickpower(o, phi / n, mod);
			bit_reverse(n, data.data());
			for (index_type k = 1; k < n; k <<= 1) {
				vector<value_type> os(k, value_type(0));
				os[0] = value_type(1);
				value_type now_o = quickpower(o, (n / k) >> 1, mod);
				for (index_type i = 1; i < k; i++) {
					os[i] = os[i - 1] * calc_type(now_o) % mod;
				}
				value_type F_o;
				for (index_type i = 0; i < n; i += (k << 1)) {
					for (index_type j = i; ~j & k; j++) {
						F_o = calc_type(os[j - i]) * data[j + k] % mod;
						data[j + k] = mod + data[j] - F_o;
						if (data[j + k] >= mod) {
							data[j + k] -= mod;
						}
						data[j] += F_o;
						if (data[j] >= mod) {
							data[j] -= mod;
						}
					}
				}
			}
		}
		void INTT(value_type o = G, bool need_expand = true) {
			NTT(quickpower(o, phi - 1, mod), need_expand);
		}
		friend mod_polynomial &times(mod_polynomial &a, mod_polynomial b, log_type k) {
			if (k >= max_k) {
				vector<__int128> res(a.size() + b.size() - 1, 0);
				triple_NTT(a.size(), b.size(), a.data.begin(), b.data.begin(), res.begin());
				a.resize(a.size() + b.size() - 1);
				for (index_type i = 0; i < a.size(); i++) {
					a[i] = res[i] % mod;
				}
				return a;
			}
			index_type n = index_type(1) << k;
			a.resize(n);
			b.resize(n);
			a.NTT(G, false);
			b.NTT(G, false);
			for (index_type i = 0; i < n; i++) {
				a[i] = calc_type(a[i]) * b[i] % mod;
			}
			a.INTT(G, false);
			calc_type inv_n = quickpower(n, phi - 1, mod);
			for (index_type i = 0; i < n; i++) {
				a[i] = a[i] * inv_n % mod;
			}
			return a;
		}
		mod_polynomial &operator*=(const mod_polynomial &b) {
			times(*this, b, get_k(size() + b.size() - 1));
			shrink_back_zero();
			return *this;
		}
		mod_polynomial &operator*=(mod_polynomial &&b) {
			times(*this, b, get_k(size() + b.size() - 1));
			shrink_back_zero();
			return *this;
		}
		mod_polynomial operator*(const mod_polynomial &b) const {
			mod_polynomial res = *this;
			times(res, b, get_k(size() + b.size() - 1));
			res.shrink_back_zero();
			return res;
		}
		mod_polynomial operator*(mod_polynomial &&b) const {
			mod_polynomial res = *this;
			times(res, b, get_k(size() + b.size() - 1));
			res.shrink_back_zero();
			return res;
		}
		mod_polynomial inv() const {
			mod_polynomial G(index_type(1), quickpower(data[0], phi - 1, mod));
			while (G.size() < size()) {
				index_type new_G_size = std::min(size(), G.size() << 1);
				mod_polynomial temp = mod_polynomial(vector<value_type>(data.begin(), data.begin() + new_G_size)), NTTG = G;
				temp.resize(new_G_size * 2);
				NTTG.resize(new_G_size * 2);
				temp.expand();
				NTTG.expand();
				index_type len = temp.size();
				temp.NTT(g, false);
				NTTG.NTT(g, false);
				for (index_type i = 0; i < len; i++) {
					temp[i] = calc_type(temp[i]) * NTTG[i] % mod * NTTG[i] % mod;
				}
				temp.INTT(g, false);
				calc_type inv_n = quickpower(len, phi - 1, mod);
				for (index_type i = 0; i < len; i++) {
					temp[i] = temp[i] * inv_n % mod;
				}
				G.resize(new_G_size);
				for (index_type i = 0; i < new_G_size; i++) {
					G[i] = (calc_type(G[i]) * 2 + mod - temp[i]) % mod;
				}
			}
			return G;
		}
		mod_polynomial derivative() const {
			if (size() == 1) {
				return mod_polynomial();
			}
			mod_polynomial res(size() - 1);
			for (index_type i = 1; i < size(); i++) {
				res[i - 1] = calc_type(i) * data[i] % mod;
			}
			return res;
		}
		mod_polynomial integral() const {
			mod_polynomial res(size() + 1);
			for (index_type i = 0; i < size(); i++) {
				res[i + 1] = calc_type(quickpower(i + 1, phi - 1, mod)) * data[i] % mod;
			}
			return res;
		}
		mod_polynomial ln() const {
			if (data.empty() || data[0] != value_type(1)) {
				std::cerr << "mod poly ln with [0]!=1 or empty" << std::endl;
				exit(1);
			}
			index_type n = size();
			mod_polynomial res = derivative() * inv();
			res.resize(n - 1);
			return res.integral();
		}
		mod_polynomial exp() const {
			if (data[0] != value_type(0)) {
				std::cerr << "mod poly exp with [0]!=0" << std::endl;
				exit(1);
			}
			mod_polynomial G(index_type(1), value_type(1));
			while (G.size() < size()) {
				index_type new_G_size = std::min(size(), G.size() << 1);
				mod_polynomial temp = mod_polynomial(vector<value_type>(data.begin(), data.begin() + new_G_size));
				temp[0] += value_type(1);
				if (temp[0] >= mod) {
					temp[0] -= mod;
				}
				G.resize(new_G_size);
				temp -= G.ln();
				(G *= temp).resize(new_G_size);
			}
			return G;
		}
		mod_polynomial sqrt() const {
			if (data.empty()) return *this;
			index_type first_not0 = 0;
			while (first_not0 < size() && !data[first_not0]) {
				first_not0++;
			}
			if (first_not0 == size()) {
				return *this;
			}
			if (first_not0 & 1) {
				std::cerr << "mod poly sqrt with the exponent of the first non-zero parameter is odd" << std::endl;
				exit(1);
			}
			if (quickpower(data[first_not0], (mod - 1) / 2, mod) != 1) {
				std::cerr << "mod poly sqrt with the first non-zero parameter not quadratic residue" << std::endl;
				exit(1);
			}
			mod_polynomial G(index_type(1), quadratic_residue(data[first_not0], mod));
			while (G.size() < size() - first_not0) {
				index_type new_G_size = std::min(size() - first_not0, G.size() << 1);
				G.resize(new_G_size);
				G += mod_polynomial(vector<value_type>(data.begin() + first_not0, data.begin() + first_not0 + new_G_size)) * G.inv();
				G.resize(new_G_size);
				for (value_type &i : G.data) {
					i = ((i & 1 ? (i + mod) : i) >> 1);
				}
			}
			G.data.insert(G.data.begin(), first_not0 / 2, 0);
			G.data.insert(G.data.end(), first_not0 / 2, 0);
			return G;
		}
		friend ostream &operator<<(ostream &os, const mod_polynomial &a) {
			a.print(os);
			return os;
		}
		template<typename os_T>
		void print(os_T &os) const {
			os.put('[');
			for (index_type i = 0; i < data.size(); i++) {
				if (i) {
					os.put(',');
				}
				os << data[i];
			}
			os.put(']');
		}
		template<typename os_T>
		void print_egf(os_T &os) const {
			os.put('[');
			calc_type fac = 1;
			for (index_type i = 0; i < data.size(); i++) {
				if (i) {
					os.put(',');
				}
				os << data[i] * fac % mod;
				fac = fac * (i + 1) % mod;
			}
			os.put(']');
		}
	};
	using poly998244353 = mod_polynomial<998244353>;
	using poly_k27 = mod_polynomial<2013265921>; // biggest max_k when mod is in int
	template<typename Ta, typename Tb, typename Tc>
	void triple_NTT(index_type n, index_type m, Ta a, Tb b, Tc c) {
		// store a[0..n-1]*b[0..m-1] to c
		if (!n || !m) {
			return;
		}
		using poly1 = mod_polynomial<2013265921>;
		using poly2 = mod_polynomial<469762049>;
		using poly3 = mod_polynomial<1811939329>;
		poly1 a1(n), b1(m);
		poly2 a2(n), b2(m);
		poly3 a3(n), b3(m);
		for (index_type i = 0; i < n; i++) {
			a1[i] = *a % poly1::MOD;
			a2[i] = *a % poly2::MOD;
			a3[i] = *a % poly3::MOD;
			++a;
		}
		for (index_type i = 0; i < m; i++) {
			b1[i] = *b % poly1::MOD;
			b2[i] = *b % poly2::MOD;
			b3[i] = *b % poly3::MOD;
			++b;
		}
		poly1 ans1 = a1 * b1;
		poly2 ans2 = a2 * b2;
		poly3 ans3 = a3 * b3;
		for (index_type i = 0; i + 1 < n + m; i++) {
			*c = CRT<__int128>(CRT<__int128>(ans1[i], ans1.MOD, ans2[i], ans2.MOD), (__int128)ans1.MOD * ans2.MOD, ans3[i], ans3.MOD);
			++c;
		}
	}
	value_type *bb;
	template<value_type mod, typename Ta>
	void ex_fibonacci_DaC_solve(index_type n, Ta a, value_type *b) {
		if (n == 1) {
			if (*a) {
				*b = calc_type(*b) * quickpower((1 + mod - (*a % mod)) % mod, calc_phi(mod) - 1, mod);
			}
			return;
		}
		ex_fibonacci_DaC_solve<mod, Ta>(n >> 1, a, b);
		mod_polynomial<mod> a_fun, b_fun;
		a_fun.data = vector<value_type>(a, std::next(a, n));
		b_fun.data = vector<value_type>(b, b + (n >> 1));
		b_fun *= a_fun;
		for (index_type i = n >> 1; i < n; i++) {
			b[i] = (calc_type(b[i]) + b_fun[i]) % mod;
		}
		a_fun.data.clear();
		a_fun.data.shrink_to_fit();
		b_fun.data.clear();
		b_fun.data.shrink_to_fit();
		ex_fibonacci_DaC_solve<mod, Ta>((n + 1) >> 1, a, b + (n >> 1));
	}
	template<value_type mod, typename Ta>
	vector<value_type> ex_fibonacci_DaC(index_type n, Ta a, value_type bgn = 1) {
		vector<value_type> b(n, value_type(0));
		b[0] = bgn % mod;
		bb = b.data();
		// calculate b[i=1..n-1]=sum(j=0..i,b[i]*a[j])
		// using divide and conquer
		if (*a == 1) {
			return b;
		}
		ex_fibonacci_DaC_solve<mod, Ta>(n, a, b.data());
		return b;
	}
}
#endif



#include <bits/stdc++.h>
// #include <bits/extc++.h>
#define multiple_cases(T) signed T; cin >> T; while (T--)
#define variable_name(x) #x
#define all(x) (x).begin(), (x).end()
#define adebug(a, b, c) #a << "[" << (b) << "..." << (c) << "] = " << vector<typename decay<decltype(*((a) + (b)))>::type>((a) + (b), (a) + (c) + 1)
#define file_io(a) (freopen(#a ".in", "r", stdin), freopen(#a ".out", "w", stdout))
#ifdef assert
#undef assert
#endif
#define assert(x) if (!(x)) { std::cerr << "Assertion failed: " << #x << ", line " << __LINE__ << std::endl; exit(1); } else;
using namespace std;
// using namespace __gnu_cxx;
// using namespace __gnu_pbds;
const int mod = 167772161;
template<typename T, typename Tb>
T quickpower(T a, Tb b) {
	if (b < 0) b = b % (mod - 1) + mod - 1;
	T c = 1;
	while (b) {
		if (b & 1) {
			c *= a;
			c %= mod;
		}
		a *= a;
		a %= mod;
		b >>= 1;
	}
	return c;
}
template<typename T, typename Tb>
T auto_quickpower(T a, Tb b) {
	T c = 1;
	while (b) {
		if (b & 1) {
			c *= a;
		}
		a *= a;
		b >>= 1;
	}
	return c;
}
namespace quick_io {
	template<typename... Args>
	ostream& operator<<(ostream& os, const tuple<Args...>& t);
	template<typename T, typename Alloc>
	ostream &operator<<(ostream &A, const vector<T, Alloc> &b);
	template<typename T, typename Alloc>
	ostream &operator<<(ostream &A, const deque<T, Alloc> &b);
	template<typename T1, typename T2>
	ostream &operator<<(ostream &A, const pair<T1, T2> &b);
	template<typename T, typename Compare, typename Alloc>
	ostream &operator<<(ostream &A, const set<T, Compare, Alloc> &b);
	template<typename T, typename Compare, typename Alloc>
	ostream &operator<<(ostream &A, const multiset<T, Compare, Alloc> &b);
	template<typename T, typename T2, typename Compare, typename Alloc>
	ostream &operator<<(ostream &A, const map<T, T2, Compare, Alloc> &b);
	template<typename T, typename T2, typename Compare, typename Alloc>
	ostream &operator<<(ostream &A, const multimap<T, T2, Compare, Alloc> &b);
	template<typename T, typename Hash, typename KeyEqual, typename Alloc>
	ostream &operator<<(ostream &A, const unordered_set<T, Hash, KeyEqual, Alloc> &b);
	template<typename T, typename Hash, typename KeyEqual, typename Alloc>
	ostream &operator<<(ostream &A, const unordered_multiset<T, Hash, KeyEqual, Alloc> &b);
	template<typename T, typename T2, typename Hash, typename KeyEqual, typename Alloc>
	ostream &operator<<(ostream &A, const unordered_map<T, T2, Hash, KeyEqual, Alloc> &b);
	template<typename T, typename T2, typename Hash, typename KeyEqual, typename Alloc>
	ostream &operator<<(ostream &A, const unordered_multimap<T, T2, Hash, KeyEqual, Alloc> &b);
	template<typename T, typename Alloc>
	ostream &operator<<(ostream &A, const vector<T, Alloc> &b) {
		A << "[";
		for (typename vector<T, Alloc>::const_iterator it = b.begin(); it != b.end(); ++it) {
			if (it != b.begin()) A << ",";
			A << *it;
		}
		return A << "]";
	}
	template<typename T, typename Alloc>
	ostream &operator<<(ostream &A, const deque<T, Alloc> &b) {
		A << "[";
		for (typename deque<T, Alloc>::const_iterator it = b.begin(); it != b.end(); ++it) {
			if (it != b.begin()) A << ",";
			A << *it;
		}
		return A << "]";
	}
	template<typename T1, typename T2>
	ostream &operator<<(ostream &A, const pair<T1, T2> &b) {
		return A << '(' << b.first << ',' << b.second << ')';
	}
	template<typename T, typename Compare, typename Alloc>
	ostream &operator<<(ostream &A, const set<T, Compare, Alloc> &b) {
		A << "{";
		for (typename set<T, Compare, Alloc>::const_iterator it = b.begin(); it != b.end(); ++it) {
			if (it != b.begin()) A << ",";
			A << *it;
		}
		return A << "}";
	}
	template<typename T, typename Compare, typename Alloc>
	ostream &operator<<(ostream &A, const multiset<T, Compare, Alloc> &b) {
		A << "{";
		for (typename multiset<T, Compare, Alloc>::const_iterator it = b.begin(); it != b.end(); ++it) {
			if (it != b.begin()) A << ",";
			A << *it;
		}
		return A << "}";
	}
	template<typename T, typename T2, typename Compare, typename Alloc>
	ostream &operator<<(ostream &A, const map<T, T2, Compare, Alloc> &b) {
		A << "{";
		for (typename map<T, T2, Compare, Alloc>::const_iterator it = b.begin(); it != b.end(); ++it) {
			if (it != b.begin()) A << ",";
			A << *it;
		}
		return A << "}";
	}
	template<typename T, typename T2, typename Compare, typename Alloc>
	ostream &operator<<(ostream &A, const multimap<T, T2, Compare, Alloc> &b) {
		A << "{";
		for (typename multimap<T, T2, Compare, Alloc>::const_iterator it = b.begin(); it != b.end(); ++it) {
			if (it != b.begin()) A << ",";
			A << *it;
		}
		return A << "}";
	}
	template<typename T, typename Hash, typename KeyEqual, typename Alloc>
	ostream &operator<<(ostream &A, const unordered_set<T, Hash, KeyEqual, Alloc> &b) {
		A << "{";
		for (typename unordered_set<T, Hash, KeyEqual, Alloc>::const_iterator it = b.begin(); it != b.end(); ++it) {
			if (it != b.begin()) A << ",";
			A << *it;
		}
		return A << "}";
	}
	template<typename T, typename Hash, typename KeyEqual, typename Alloc>
	ostream &operator<<(ostream &A, const unordered_multiset<T, Hash, KeyEqual, Alloc> &b) {
		A << "{";
		for (typename unordered_multiset<T, Hash, KeyEqual, Alloc>::const_iterator it = b.begin(); it != b.end(); ++it) {
			if (it != b.begin()) A << ",";
			A << *it;
		}
		return A << "}";
	}
	template<typename T, typename T2, typename Hash, typename KeyEqual, typename Alloc>
	ostream &operator<<(ostream &A, const unordered_map<T, T2, Hash, KeyEqual, Alloc> &b) {
		A << "{";
		for (typename unordered_map<T, T2, Hash, KeyEqual, Alloc>::const_iterator it = b.begin(); it != b.end(); ++it) {
			if (it != b.begin()) A << ",";
			A << *it;
		}
		return A << "}";
	}
	template<typename T, typename T2, typename Hash, typename KeyEqual, typename Alloc>
	ostream &operator<<(ostream &A, const unordered_multimap<T, T2, Hash, KeyEqual, Alloc> &b) {
		A << "{";
		for (typename unordered_multimap<T, T2, Hash, KeyEqual, Alloc>::const_iterator it = b.begin(); it != b.end(); ++it) {
			if (it != b.begin()) A << ",";
			A << *it;
		}
		return A << "}";
	}
	void print_tuple(ostream&, const tuple<>&) {}
	template<typename T, typename... Rest>
	void print_tuple(ostream& os, const tuple<T, Rest...>& t) {
		os << get<0>(t);
		if (sizeof...(Rest) > 0) {
			os << ",";
			print_tuple(os, reinterpret_cast<const tuple<Rest...>&>(t));
		}
	}
	template<typename... Args>
	ostream& operator<<(ostream& os, const tuple<Args...>& t) {
		os << "(";
		print_tuple(os, t);
		return os << ")";
	}
	template<typename T1, typename T2>
	istream &operator>>(istream &A, pair<T1, T2> &b) {
		return A >> b.first >> b.second;
	}
	template<typename T>
	void print_array(T b, T e, string s = " ") {
		while (b != e) {
			cout << *b;
			b++;
			if (b != e) {
				cout << s;
			}
		}
	}
	template<typename T>
	void auto_print(T &b, size_t n, string s = " ") {
		for (size_t i = 1; i < n; i++) {
			cout << b[i] << s;
		}
		cout << b[n];
	}
	template<typename T>
	void auto_print(T &b, string s = " ") {
		for (auto i : b) {
			cout << i << s;
		}
	}
	template<typename T>
	void print_n(T b, size_t n, string s = " ") {
		if (n == 0) return;
		cout << *b;
		for (size_t i = 1; i < n; i++) {
			b++;
			cout << s << *b;
		}
	}
	template<typename T>
	void read_array(T b, T e) {
		while (b != e) {
			cin >> *b;
			b++;
		}
	}
	template<typename T>
	void auto_read(T &b, size_t n) {
		for (size_t i = 1; i <= n; i++) {
			cin >> b[i];
		}
	}
	template<typename T>
	void read_n(T b, size_t n) {
		cin >> *b;
		for (size_t i = 1; i < n; i++) {
			b++;
			cin >> *b;
		}
	}
	template <typename T>
	std::string to_string(const T& value) {
		std::ostringstream oss;
		oss << value;
		return oss.str();
	}
	std::string debug_index() {
		return "";
	}
	template <typename first_t, typename... rest_t>
	std::string debug_index(const first_t& first, const rest_t&... rest) {
		return "[" + to_string(first) + "]" + debug_index(rest...);
	}
	template <typename T>
	auto get_value(T&& arr) -> decltype(std::forward<T>(arr)) {
		return std::forward<T>(arr);
	}
	template <typename T, typename first_t, typename... rest_t>
	auto get_value(T&& arr, first_t&& first, rest_t&&... rest) {
		return get_value(
			std::forward<T>(arr)[std::forward<first_t>(first)],
			std::forward<rest_t>(rest)...
		);
	}
	#define debug(first, ...) #first << debug_index(__VA_ARGS__) << " = " << get_value(first, ##__VA_ARGS__)
	#define spc << ' ' <<
	#undef quick_io_int_length_limit
	#undef quick_io_int_radix_type
	#undef quick_io_length_type
}
using namespace quick_io;
namespace MATH {
	template<typename Ta, typename Tb, typename Tm>
	Ta quickpower(Ta a, Tb b, Tm MOD) { // MOD \in P
		if (b < 0) {
			b = b % (MOD - 1) + MOD - 1;
		}
		a %= MOD;
		Ta c = 1;
		while (b) {
			if (b & 1) {
				c *= a;
				c %= MOD;
			}
			a *= a;
			a %= MOD;
			b >>= 1;
		}
		return c;
	}
	template<typename T>
	T gcd(T a, T b) {
		if (b == T(0))
			return a;
		return gcd(b, a % b);
	}
	template<typename T>
	T lcm(T a, T b) {
		return a * b / gcd(a, b);
	}
	template<typename T, typename T1, typename T2>
	T exgcd(T a, T b, T1 &x, T2 &y) {
		if (b == 0) {
			x = 1;
			y = 0;
			return a;
		}
		T ans = exgcd(b, a % b, x, y);
		T1 X = y;
		T2 Y = (T2)x - ((T2)a / (T2)b) * y;
		x = X;
		y = Y;
		return ans;
	}
	int log2_(char k) { return 31 - __builtin_clz((unsigned int)k); }
	int log2_(unsigned char k) { return 31 - __builtin_clz((unsigned int)k); }
	int log2_(short k) { return 31 - __builtin_clz((unsigned int)k); }
	int log2_(unsigned short k) { return 31 - __builtin_clz((unsigned int)k); }
	int log2_(int k) { return 31 - __builtin_clz((unsigned int)k); }
	int log2_(unsigned int k) { return 31 - __builtin_clz((unsigned int)k); }
	int log2_(long long k) { return 63 - __builtin_clzll((unsigned long long)k); }
	int log2_(unsigned long long k) { return 63 - __builtin_clzll((unsigned long long)k); }
	template<typename T, typename T2>
	void build_power(T *power_array, T2 power_base, size_t len) {
		power_array[0] = 1;
		for (size_t i = 1; i <= len; i++) {
			power_array[i] = power_array[i - 1] * (T)power_base;
		}
	}
	template<typename T1, typename T2>
	void build_factorial(int n, T1 *f, T2 *inv) {
		f[0] = 1;
		for (int i = 1; i <= n; i++) {
			f[i] = f[i - 1] * (T1)i;
		}
		if (inv == nullptr) {
			return;
		}
		inv[n] = T2(1) / T2(f[n]);
		for (int i = n - 1; i >= 0; i--) {
			inv[i] = inv[i + 1] * (T2)(i + 1);
		}
	}
	template<typename T1, typename T2>
	T1 C(size_t n, size_t m, T1 *f, T2 *i) {
		if (m > n) return 0;
		return f[n] * (T1)i[m] * (T1)i[n - m];
	}
}
namespace modulo_int {
	#define mint_int long long
	void exgcd(mint_int& x, mint_int& y, mint_int n, mint_int m) {
		if (m) {
			exgcd(y, x, m, n % m);
			y -= n / m * x;
		} else {
			x = 1;
			y = 0;
		}
	}
	mint_int mint_exgcd_a, mint_exgcd_b;
	#define mint_mod mod
	struct mint {
		mint_int n;
		mint() : n(0) {}
		mint(const mint_int &_n) { n = (_n % mint_mod + mint_mod) % mint_mod; }
		template<typename T> const mint operator+(const T &x) const { return n + mint(x).n; }
		template<typename T> const mint operator-(const T &x) const { return n - mint(x).n; }
		template<typename T> const mint operator*(const T &x) const { return n * mint(x).n; }
		template<typename T> const mint operator%(const T &x) const { return n % mint(x).n; }
		template<typename T> const mint operator|(const T &x) const { return n | mint(x).n; }
		template<typename T> const mint operator&(const T &x) const { return n & mint(x).n; }
		template<typename T> const mint operator^(const T &x) const { return n ^ mint(x).n; }
		template<typename T> const mint operator/(const T &x) const {
			exgcd(mint_exgcd_a, mint_exgcd_b, mint(x).n, mint_mod);
			return n * mint_exgcd_a;
		}
		template<typename T> mint &operator+=(const T x) { return *this = *this + (mint)x; }
		template<typename T> mint &operator-=(const T x) { return *this = *this - (mint)x; }
		template<typename T> mint &operator*=(const T x) { return *this = *this * (mint)x; }
		template<typename T> mint &operator/=(const T x) { return *this = *this / (mint)x; }
		template<typename T> mint &operator%=(const T x) { return *this = *this % (mint)x; }
		template<typename T> mint &operator|=(const T x) { return *this = *this | (mint)x; }
		template<typename T> mint &operator&=(const T x) { return *this = *this & (mint)x; }
		template<typename T> mint &operator^=(const T x) { return *this = *this ^ (mint)x; }
		mint &operator++() { return *this = n + 1; }
		mint &operator--() { return *this = n - 1; }
		mint operator++(signed) {
			n = ((n + 1 == mint_mod) ? 0 : (n + 1));
			return n - 1;
		}
		mint operator--(signed) {
			n = (n ? (n - 1) : (mint_mod - 1));
			return n + 1;
		}
		template<typename T> bool  operator<(const T &b) { return n <  mint(b).n; }
		template<typename T> bool operator<=(const T &b) { return n <= mint(b).n; }
		template<typename T> bool  operator>(const T &b) { return n >  mint(b).n; }
		template<typename T> bool operator>=(const T &b) { return n >= mint(b).n; }
		template<typename T> bool operator==(const T &b) { return n == mint(b).n; }
		template<typename T> bool operator!=(const T &b) { return n != mint(b).n; }
		operator mint_int() const { return n; }
		mint operator-() const { return -n; }
		const mint &operator+() const { return *this; }
	};
	istream &operator>>(istream &A, mint &b) {
		mint_int c;
		A >> c;
		b = c;
		return A;
	}
	ostream &operator<<(ostream &A, const mint &b) {
		return A << b.n;
	}
	#undef mint_mod
	#undef mint_int
}
namespace fast_ios {
	// #define fast_ios_buffer_enough
	// #define fast_is_buffer_enough
	// #define fast_os_buffer_enough
	// #define fast_ios_jump_invisible
	// #define fast_is_jump_invisible
	// #define fast_os_jump_invisible
	#ifdef fast_ios_buffer_enough
		#define fast_is_buffer_enough
		#define fast_os_buffer_enough
	#endif
	#ifdef fast_ios_jump_invisible
		#define fast_is_jump_invisible
		#define fast_os_jump_invisible
	#endif
	template<typename T>
	struct fast_make_unsigned : make_unsigned<T> {};
	template<>
	struct fast_make_unsigned<__int128> {
		typedef unsigned __int128 type;
	};
	template<>
	struct fast_make_unsigned<unsigned __int128> {
		typedef unsigned __int128 type;
	};
	template<size_t buffer_size = 65536>
	struct fast_reader_t {
		// short, int, long, long long, __int128
		// unsigned short, int, long, long long, __int128
		// very safe if there are no overflow
		size_t cursor;
		unsigned char c;
		unsigned char buffer[buffer_size];
		inline fast_reader_t() : cursor(buffer_size), c(EOF) {}
		inline unsigned char &get() {
			#ifndef fast_is_buffer_enough
			if (cursor < buffer_size) {
			#endif
				return c = buffer[cursor++];
			#ifndef fast_is_buffer_enough
			}
			for (size_t i = fread(buffer, 1, buffer_size, stdin); i < buffer_size; i++) {
				buffer[i] = EOF;
			}
			return c = buffer[(cursor = 0)++];
			#endif
		}
		inline void unget() {
			cursor--;
		}
		template<typename T>
		typename enable_if<(is_integral<T>::value
							&& is_unsigned<T>::value
							|| is_same<T, unsigned __int128>::value)
						&& !is_same<T, unsigned char>::value
						 , fast_reader_t&>::type
		inline operator>>(T &x) {
			x = 0;
			while (get() < '0' || c > '9');
			do {
				x = (x << 3) + (x << 1) + (c ^ '0');
			} while (get() >= '0' && c <= '9');
			#ifndef fast_is_jump_invisible
			unget();
			#endif
			return *this;
		}
		template<typename T>
		typename enable_if<(is_integral<T>::value
							&& is_signed<T>::value
							|| is_same<T, __int128>::value)
						&& !is_same<T, char>::value
						 , fast_reader_t&>::type
		inline operator>>(T &x) {
			typename fast_make_unsigned<T>::type x_ = 0;
			bool sign = false;
			while ((get() < '0' || c > '9') && c != '-' && c != '+');
			if (c == '-') {
				sign = true;
				get();
			} else if (c == '+') {
				get();
			}
			do {
				x_ = (x_ << 3) + (x_ << 1) + (c ^ '0');
			} while (get() >= '0' && c <= '9');
			if (sign && x_) {
				x = -T(x_ - 1) - 1;
			} else {
				x = T(x_);
			}
			#ifndef fast_is_jump_invisible
			unget();
			#endif
			return *this;
		}
		inline fast_reader_t &operator>>(char &x) {
			while (!isgraph(get()));
			x = c;
			return *this;
		}
		inline fast_reader_t &operator>>(unsigned char &x) {
			while (!isgraph(get()));
			x = c;
			return *this;
		}
		inline fast_reader_t &operator>>(string &x) {
			x = "";
			while (get() <= 32);
			do {
				x += c;
			} while (get() > 32);
			#ifndef fast_is_jump_invisible
			unget();
			#endif
			return *this;
		}
		inline fast_reader_t &operator>>(char *x) {
			while (get() <= 32);
			do {
				*(x++) = c;
			} while (get() > 32);
			*x = 0;
			#ifndef fast_is_jump_invisible
			unget();
			#endif
			return *this;
		}
		template<typename T>
		typename enable_if<is_floating_point<T>::value, fast_reader_t&>::type
		inline operator>>(T &x) {
			x = 0;
			bool sign = false;
			while ((get() < '0' || c > '9') && c != '-' && c != '+' && c != '.');
			if (c == '-') {
				sign = true;
				get();
			} else if (c == '+') {
				get();
			} else if (c == '.') {
				unget();
			}
			if (c != '.') do {
				x = x * 10 + (c ^ '0');
			} while (get() >= '0' && c <= '9');
			if (c == '.') {
				T f = 0.1;
				while (get() >= '0' && c <= '9') {
					x += (c ^ '0') * f;
					f /= 10;
				}
			}
			if (sign) {
				x = -x;
			}
			unget();
			return *this;
		}
	};
	template<size_t buffer_size = 65536>
	struct fast_writer_t {
		// short, int, long, long long, __int128
		// unsigned short, int, long, long long, __int128
		size_t cursor;
		unsigned char buffer[buffer_size];
		inline fast_writer_t() : cursor(0) {}
		inline ~fast_writer_t() {
			if (cursor) {
				flush();
			}
		}
		inline void flush() {
			__builtin_fwrite(buffer, 1, cursor, stdout);
			cursor = 0;
		}
		inline void put(unsigned char c) {
			buffer[cursor++] = c;
			#ifndef fast_os_buffer_enough
			if (cursor == buffer_size) {
				flush();
			}
			#endif
		}
		template<typename T>
		typename enable_if<(is_integral<T>::value
							&& is_unsigned<T>::value
							|| is_same<T, unsigned __int128>::value)
						&& !is_same<unsigned char, T>::value,
						fast_writer_t&>::type
		inline operator<<(const T &x) {
			if (x >= T(10)) {
				*this << x / T(10);
			}
			put('0' ^ x % T(10));
			return *this;
		}
		template<typename T>
		typename enable_if<(is_integral<T>::value
							&& is_signed<T>::value
							|| is_same<T, __int128>::value)
						&& !is_same<char, T>::value,
						fast_writer_t&>::type
		inline operator<<(const T &x) {
			typename fast_make_unsigned<T>::type x_ = x;
			if (x < T(0)) {
				put('-');
				x_ = 0 - x_;
			}
			return *this << x_;
		}
		inline fast_writer_t &operator<<(char x) {
			put(x);
			return *this;
		}
		inline fast_writer_t &operator<<(unsigned char x) {
			put(x);
			return *this;
		}
		inline fast_writer_t &operator<<(const string &x) {
			for (string::const_iterator it = x.cbegin(); it != x.cend(); it++) {
				put(*it);
			}
			return *this;
		}
		inline fast_writer_t &operator<<(const char *x) {
			while (*x) {
				put(*(x++));
			}
			return *this;
		}
		inline fast_writer_t &operator<<(const unsigned char *x) {
			while (*x) {
				put(*(x++));
			}
			return *this;
		}
	};
	fast_reader_t<> ewin;
	fast_writer_t<> ewout;
}
template<typename T>
typename decay<decltype(*declval<T>())>::type range_sum(T a, const T &b) {
	if (a == b) return *T();
	typename decay<decltype(*declval<T>())>::type ans = *(a++);
	while (a != b) {
		ans += *(a++);
	}
	return ans;
}
template<typename T>
typename decay<decltype(*declval<T>())>::type range_prod(T a, const T &b) {
	if (a == b) return *T();
	typename decay<decltype(*declval<T>())>::type ans = *(a++);
	while (a != b) {
		ans *= *(a++);
	}
	return ans;
}
template<typename T>
typename decay<decltype(*declval<T>())>::type range_bor(T a, const T &b) {
	if (a == b) return *T();
	typename decay<decltype(*declval<T>())>::type ans = *(a++);
	while (a != b) {
		ans |= *(a++);
	}
	return ans;
}
template<typename T>
typename decay<decltype(*declval<T>())>::type range_band(T a, const T &b) {
	if (a == b) return *T();
	typename decay<decltype(*declval<T>())>::type ans = *(a++);
	while (a != b) {
		ans &= *(a++);
	}
	return ans;
}
template<typename T>
typename decay<decltype(*declval<T>())>::type range_bxor(T a, const T &b) {
	if (a == b) return *T();
	typename decay<decltype(*declval<T>())>::type ans = *(a++);
	while (a != b) {
		ans ^= *(a++);
	}
	return ans;
}
template<typename T, typename T2>
void range_plus(T a, const T &b, const T2 &c) { while (a != b) { *a += c; a++; } }
template<typename T, typename T2>
void range_minus(T a, const T &b, const T2 &c) { while (a != b) { *a -= c; a++; } }
template<typename T, typename T2>
void range_multiplies(T a, const T &b, const T2 &c) { while (a != b) { *a *= c; a++; } }
template<typename T, typename T2>
void range_divides(T a, const T &b, const T2 &c) { while (a != b) { *a /= c; a++; } }
template<typename T, typename T2>
void range_negate(T a, const T &b) { while (a != b) { *a = -*a; a++; } }
template<typename T, typename T2>
void range_band(T a, const T &b, const T2 &c) { while (a != b) { *a &= c; a++; } }
template<typename T, typename T2>
void range_bor(T a, const T &b, const T2 &c) { while (a != b) { *a |= c; a++; } }
template<typename T, typename T2>
void range_bxor(T a, const T &b, const T2 &c) { while (a != b) { *a ^= c; a++; } }
template<typename T, typename T2>
void range_bnot(T a, const T &b) { while (a != b) { *a = ~*a; a++; } }
template<typename T1, typename T2>
typename decay<typename common_type<T1, T2>::type>::type std_max(const T1 &a, const T2 &b) { return a > b ? a : b; }
template<typename T1, typename T2>
typename decay<typename common_type<T1, T2>::type>::type std_min(const T1 &a, const T2 &b) { return a < b ? a : b; }
template<typename T>
void std_swap(T &x, T &y) { swap(x, y); }
template<typename T1, typename T2>
T1 &ckmin(T1 &a, const T2 &b) { if (b < a) { a = b; } return a; }
template<typename T1, typename T2>
T1 &ckmax(T1 &a, const T2 &b) { if (b > a) { a = b; } return a; }
template<typename T> // const reference to reference
T &crtr(const T& x) { return (T&)x; }
void sios() {
	ios::sync_with_stdio(0);
	cin.tie(0);
	cout.tie(0);
}
#define int long long
#if 1
using ll = long long;
using ull = unsigned long long;
using i8 = int8_t;
using u8 = uint8_t;
using i16 = int16_t;
using u16 = uint16_t;
using i32 = int32_t;
using u32 = uint32_t;
using i64 = int64_t;
using u64 = uint64_t;
using i128 = __int128_t;
using u128 = __uint128_t;
using pii = pair<int, int>;
using vi = vector<int>;
using vvi = vector<vi>;
using vpii = vector<pii>;
using sti = set<int>;
using mpii = map<int, int>;
using usti = unordered_set<int>;
using umpii = unordered_map<int, int>;
using msti = multiset<int>;
using umsti = unordered_multiset<int>;
using sos = ostream;
using sis = istream;
using soss = ostringstream;
using siss = istringstream;
#endif
#define min(x, y) ((x) < (y) ? (x) : (y))
#define max(x, y) ((x) > (y) ? (x) : (y))
#define mmin(x, y) ((x) < (y) ? (x) : (y))
#define mmax(x, y) ((x) > (y) ? (x) : (y))
#define Cpre(x) mint fac[(x) + 5], inv[(x) + 5]; struct Cpre##x##_t { Cpre##x##_t() { build_factorial(x, fac, inv); } } Cpre##x;
#define lowbit(x) ((x) & -(x))
#define abs(x) ((x) < 0 ? -(x) : (x))
// #define swap(a,b) a ^= b ^= a ^= b
#define INF 1e18
#define bin(a,b) bitset<a>(b)
#define getbit(a, b) (((a) >> (b)) & 1)
#define cde(...) cout << debug(__VA_ARGS__) << endl
#define dmi << '-' <<
#define dpl << '+' <<
#define dmu << '*' <<
#define ddi << '/' <<
#define dor << '|' <<
#define dan << '&' <<
#define dxo << '^' <<
#define dno << '!' <<
#define dco << ',' <<
#define ddo << '.' <<
#define mpow auto_quickpower<mint>
ostream &cans(cout);
// #define cout cerr
using namespace MATH;
using modulo_int::mint;
using fast_ios::ewin;
using fast_ios::ewout;
#define cin ewin
#define cout ewout

Cpre(1000005);
int n, k;
signed main() {
	cin >> n >> k;
	if (k > n) {
		for (int i = 0; i <= n; i++) {
			cout << "0 ";
		}
		return 0;
	}
	polynomial::mod_polynomial<167772161> C(n), ans{1};
	for (int i = 1; i <= n; i++) {
		C[i - 1] = inv[i] * fac[i - 1];
	}
	// C.print_egf(cout);
	int ok = k;
	// cout << endl;
	while (k) {
		if (k & 1) {
			ans *= C;
			ans.resize(n - k + 1);
		}
		k >>= 1;
		if (k) {
			C *= C;
			C.resize(n - k + 1);
		}
	}
	ans.data.insert(ans.data.begin(), ok, 0);
	for (int i = 0; i <= n; i++) {
		cout << (fac[i] * ans[i] * inv[ok]).n << ' ';
	}
	return 0;
}
```
:::

upd: 改完了，效率没有提高太多，因为 $\ln$ 和 $\exp$ 实在是太慢了。

:::success[代码]
```cpp
#ifndef ERICWAN_MOD_POLYNOMIAL_HPP
#define ERICWAN_MOD_POLYNOMIAL_HPP
#include <vector>
#include <iostream>
#include <type_traits>
#include <iterator>
#include <algorithm>
#include <string>
namespace polynomial {
	using value_type = unsigned int;
	using calc_type = unsigned long long;
	using index_type = unsigned int;
	using log_type = unsigned int;
	using std::swap;
	using std::vector;
	using std::ostream;
	constexpr value_type calc_phi(value_type x) {
		value_type ans = x;
		for (value_type i = 2; i * i <= x; i++) {
			if (x % i == 0) {
				ans = ans / i * (i - 1);
				do {
					x /= i;
				} while (x % i == 0);
			}
		}
		if (x > 1) {
			ans = ans / x * (x - 1);
		}
		return ans;
	}
	constexpr value_type quickpower(value_type x, value_type p, value_type mod) {
		value_type ans = 1;
		while (p) {
			if (p & 1) {
				ans = calc_type(ans) * x % mod;
			}
			x = calc_type(x) * x % mod;
			p >>= 1;
		}
		return ans;
	}
	constexpr value_type constexpr_gcd(value_type a, value_type b) {
		while (b) {
			const value_type temp = b;
			b = a % b;
			a = temp;
		}
		return a;
	}
	constexpr bool have_primitive_root(value_type x) {
		if (!(x & 1)) {
			x >>= 1;
		}
		for (value_type i = 2; i * i <= x; i++) {
			if (x % i == 0) {
				do {
					x /= i;
				} while (x % i == 0);
				if (x == 1) {
					return true;
				} else {
					return false;
				}
			}
		}
		return true;
	}
	constexpr value_type primitive_root(value_type mod, value_type phi) {
		if (!have_primitive_root(mod)) {
			return 0;
		}
		value_type dcnt = 0, d[10]{}, t = phi;
		for (log_type i = 0; i < sizeof(d) / sizeof(value_type); i++) {
			d[i] = 0;
		}
		for (value_type i = 2; i * i <= t; i++) {
			if (t % i == 0) {
				d[dcnt++] = i;
				do {
					t /= i;
				} while (t % i == 0);
			}
		}
		if (t > 1) {
			d[dcnt++] = t;
		}
		for (value_type g = 1; g < mod; g++) {
			if (constexpr_gcd(g, mod) != 1) {
				continue;
			}
			bool flag = true;
			for (value_type i = 0; i < dcnt; i++) {
				if (quickpower(g, phi / d[i], mod) == 1u) {
					flag = false;
					break;
				}
			}
			if (flag) {
				return g;
			}
		}
		return 0;
	}
	template<typename T>
	void bit_reverse(index_type n, T *A) {
		vector<index_type> rev(n, index_type(0));
		for (index_type i = 1; i < n; i++) {
			rev[i] = rev[i >> 1] >> 1;
			if (i & 1) {
				rev[i] |= n >> 1;
			}
		}
		for (index_type i = 0; i < n; i++) {
			if (i < rev[i]) {
				swap(A[i], A[rev[i]]);
			}
		}
		return;
	}
	template<typename T, typename Tx, typename Ty>
	T exgcd(T a, T b, Tx &x, Ty &y) {
		if (b == 0) {
			x = 1;
			y = 0;
			return a;
		}
		T ans = exgcd(b, a % b, x, y);
		Tx X = y;
		y = x - (a / b) * y;
		x = X;
		return ans;
	}
	template<typename T>
	T CRT(T a1, T b1, T a2, T b2) {
		T q, r;
		exgcd(b1, b2, q, r);
		q = (q % b2 + b2) % b2;
		r = (r % b1 + b1) % b1;
		T mod = b1 * b2;
		q %= mod;
		r %= mod;
		return (a2 * q % mod * b1 % mod + a1 * r % mod * b2 % mod) % mod;
	}
	log_type get_k(index_type n) {
		log_type l = 0, r = 28;
		while (l < r) {
			if ((index_type(1) << ((l + r) >> 1)) >= n) {
				r = (l + r) >> 1;
			} else {
				l = ((l + r) >> 1) + 1;
			}
		}
		return l;
	}
	struct xorshift {
		unsigned long long seed;
		const unsigned long long &operator()() {
			return seed ^= (seed ^= (seed ^= seed << 5) >> 11) << 54;
		}
	} rnd{1145141919810ll};
	namespace quadratic_residue_detail {
		value_type w, mod;
		struct mod_complex {
			value_type r, i;
			mod_complex operator*(const mod_complex &b) const {
				return {value_type(((calc_type)r * b.r + (calc_type)i * b.i % mod * w) % mod),
						value_type(((calc_type)r * b.i + (calc_type)i * b.r) % mod)};
			}
		};
		mod_complex quickpower(mod_complex a, value_type b) {
			mod_complex c{1, 0};
			while (b) {
				if (b & 1) {
					c = c * a;
				}
				a = a * a;
				b >>= 1;
			}
			return c;
		}
	}
	value_type quadratic_residue(value_type a, value_type p) {
		// true if p is odd prime and a is a quadratic_residue
		quadratic_residue_detail::mod = p;
		unsigned t = rnd() % p;
		while (1) {
			quadratic_residue_detail::w = (calc_type(t) * t + p - a) % p;
			if (quickpower(quadratic_residue_detail::w, (p - 1) / 2, p) == p - 1) {
				break;
			}
			t = rnd();
		}
		value_type x = quadratic_residue_detail::quickpower({t, 1}, (p + 1) / 2).r;
		return p < x * 2 ? p - x : x;
	}
	constexpr unsigned c2i[128] = {
		0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  0,
		0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  0,
		0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  0,
		0,  1,  2,  3,  4,  5,  6,  7,  8,  9,  0,  0,  0,  0,  0,  0,
		0, 10, 11, 12, 13, 14, 15,  0,  0,  0,  0,  0,  0,  0,  0,  0,
		0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  0,
		0, 10, 11, 12, 13, 14, 15,  0,  0,  0,  0,  0,  0,  0,  0,  0,
		0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  0,
	};
	template<typename Ta, typename Tb, typename Tc>
	void triple_NTT(index_type n, index_type m, Ta a, Tb b, Tc c);
	template<value_type mod = 998244353,
			 value_type phi = calc_phi(mod),
			 value_type g = primitive_root(mod, phi),
			 value_type max_k = __builtin_ctz(mod - 1),
			 typename = std::enable_if_t<(mod >= 2 && mod <= 2147483647 && have_primitive_root(mod))> >
	struct mod_polynomial {
		static constexpr value_type MOD = mod;
		static constexpr value_type PHI = phi;
		static constexpr value_type G = g;
		static constexpr value_type MAX_K = max_k;
		vector<value_type> data;
		mod_polynomial(size_t n = 0, value_type val = 0) : data(n, val) {}
		mod_polynomial(std::initializer_list<value_type> f) : data(f) {
			if (data.empty()) {
				data.push_back(value_type(0));
			}
		}
		mod_polynomial(const vector<value_type> &f) : data(f) {}
		mod_polynomial(vector<value_type> &&f) : data(std::move(f)) {}
		mod_polynomial(const mod_polynomial &other) : data(other.data) {}
		mod_polynomial(mod_polynomial &&other) : data(std::move(other.data)) {}
		mod_polynomial &operator=(const mod_polynomial &other) {
			if (this != &other) {
				data = other.data;
			}
			return *this;
		}
		mod_polynomial &operator=(mod_polynomial &&other) {
			if (this != &other) {
				data = std::move(other.data);
			}
			return *this;
		}
		index_type size() const {
			return data.size();
		}
		index_type degree() const {
			return data.size() - 1;
		}
		void clear() {
			data = vector<value_type>{value_type(0)};
		}
		void resize(index_type x) {
			if (x == 0) {
				clear();
			} else {
				data.resize(x, 0ll);
			}
			data.shrink_to_fit();
		}
		bool operator==(const mod_polynomial &other) const {
			return data == other.data;
		}
		bool operator!=(const mod_polynomial &other) const {
			return data != other.data;
		}
		void shrink_back_zero() {
			while (data.size() > 1 && !data.back()) {
				data.pop_back();
			}
			data.shrink_to_fit();
		}
		value_type &operator[](index_type x) {
			return data[x];
		}
		const value_type &operator[](index_type x) const {
			return data[x];
		}
		mod_polynomial &operator+=(const mod_polynomial &other) {
			if (size() < other.size()) {
				resize(other.size());
			}
			for (index_type i = 0; i < other.size(); ++i) {
				data[i] += other[i];
				if (data[i] >= mod) {
					data[i] -= mod;
				}
			}
			return *this;
		}
		mod_polynomial operator+(const mod_polynomial &b) const {
			mod_polynomial a = *this;
			a += b;
			return a;
		}
		mod_polynomial &operator-=(const mod_polynomial &other) {
			if (size() < other.size()) {
				resize(other.size());
			}
			for (index_type i = 0; i < other.size(); ++i) {
				if (data[i] < other[i]) {
					data[i] += mod - other[i];
				} else {
					data[i] -= other[i];
				}
			}
			return *this;
		}
		mod_polynomial operator-(const mod_polynomial &b) const {
			mod_polynomial a = *this;
			a -= b;
			return a;
		}
		void expand() {
			index_type n = data.size() - 1;
			n |= n >> 16;
			n |= n >> 8;
			n |= n >> 4;
			n |= n >> 2;
			n |= n >> 1;
			++n;
			resize(n);
		}
		void NTT(value_type o = G, bool need_expand = true) {
			if (need_expand) {
				expand();
			}
			index_type n = data.size();
			if (n > (index_type(1) << max_k)) {
				std::cerr << "NTT with n too big" << std::endl;
				exit(1);
			}
			o = quickpower(o, phi / n, mod);
			bit_reverse(n, data.data());
			for (index_type k = 1; k < n; k <<= 1) {
				vector<value_type> os(k, value_type(0));
				os[0] = value_type(1);
				value_type now_o = quickpower(o, (n / k) >> 1, mod);
				for (index_type i = 1; i < k; i++) {
					os[i] = os[i - 1] * calc_type(now_o) % mod;
				}
				value_type F_o;
				for (index_type i = 0; i < n; i += (k << 1)) {
					for (index_type j = i; ~j & k; j++) {
						F_o = calc_type(os[j - i]) * data[j + k] % mod;
						data[j + k] = mod + data[j] - F_o;
						if (data[j + k] >= mod) {
							data[j + k] -= mod;
						}
						data[j] += F_o;
						if (data[j] >= mod) {
							data[j] -= mod;
						}
					}
				}
			}
		}
		void INTT(value_type o = G, bool need_expand = true) {
			NTT(quickpower(o, phi - 1, mod), need_expand);
		}
		friend mod_polynomial &times(mod_polynomial &a, mod_polynomial b, log_type k) {
			if (k >= max_k) {
				vector<__int128> res(a.size() + b.size() - 1, 0);
				triple_NTT(a.size(), b.size(), a.data.begin(), b.data.begin(), res.begin());
				a.resize(a.size() + b.size() - 1);
				for (index_type i = 0; i < a.size(); i++) {
					a[i] = res[i] % mod;
				}
				return a;
			}
			index_type n = index_type(1) << k;
			a.resize(n);
			b.resize(n);
			a.NTT(G, false);
			b.NTT(G, false);
			for (index_type i = 0; i < n; i++) {
				a[i] = calc_type(a[i]) * b[i] % mod;
			}
			a.INTT(G, false);
			calc_type inv_n = quickpower(n, phi - 1, mod);
			for (index_type i = 0; i < n; i++) {
				a[i] = a[i] * inv_n % mod;
			}
			return a;
		}
		mod_polynomial &operator*=(const mod_polynomial &b) {
			times(*this, b, get_k(size() + b.size() - 1));
			shrink_back_zero();
			return *this;
		}
		mod_polynomial &operator*=(mod_polynomial &&b) {
			times(*this, b, get_k(size() + b.size() - 1));
			shrink_back_zero();
			return *this;
		}
		mod_polynomial operator*(const mod_polynomial &b) const {
			mod_polynomial res = *this;
			times(res, b, get_k(size() + b.size() - 1));
			res.shrink_back_zero();
			return res;
		}
		mod_polynomial operator*(mod_polynomial &&b) const {
			mod_polynomial res = *this;
			times(res, b, get_k(size() + b.size() - 1));
			res.shrink_back_zero();
			return res;
		}
		mod_polynomial inv() const {
			mod_polynomial G(index_type(1), quickpower(data[0], phi - 1, mod));
			while (G.size() < size()) {
				index_type new_G_size = std::min(size(), G.size() << 1);
				mod_polynomial temp = mod_polynomial(vector<value_type>(data.begin(), data.begin() + new_G_size)), NTTG = G;
				temp.resize(new_G_size * 2);
				NTTG.resize(new_G_size * 2);
				temp.expand();
				NTTG.expand();
				index_type len = temp.size();
				temp.NTT(g, false);
				NTTG.NTT(g, false);
				for (index_type i = 0; i < len; i++) {
					temp[i] = calc_type(temp[i]) * NTTG[i] % mod * NTTG[i] % mod;
				}
				temp.INTT(g, false);
				calc_type inv_n = quickpower(len, phi - 1, mod);
				for (index_type i = 0; i < len; i++) {
					temp[i] = temp[i] * inv_n % mod;
				}
				G.resize(new_G_size);
				for (index_type i = 0; i < new_G_size; i++) {
					G[i] = (calc_type(G[i]) * 2 + mod - temp[i]) % mod;
				}
			}
			return G;
		}
		mod_polynomial derivative() const {
			if (size() == 1) {
				return mod_polynomial();
			}
			mod_polynomial res(size() - 1);
			for (index_type i = 1; i < size(); i++) {
				res[i - 1] = calc_type(i) * data[i] % mod;
			}
			return res;
		}
		mod_polynomial integral() const {
			mod_polynomial res(size() + 1);
			for (index_type i = 0; i < size(); i++) {
				res[i + 1] = calc_type(quickpower(i + 1, phi - 1, mod)) * data[i] % mod;
			}
			return res;
		}
		mod_polynomial ln() const {
			if (data.empty() || data[0] != value_type(1)) {
				std::cerr << "mod poly ln with [0]!=1 or empty" << std::endl;
				exit(1);
			}
			index_type n = size();
			mod_polynomial res = derivative() * inv();
			res.resize(n - 1);
			return res.integral();
		}
		mod_polynomial exp() const {
			if (data[0] != value_type(0)) {
				std::cerr << "mod poly exp with [0]!=0" << std::endl;
				exit(1);
			}
			mod_polynomial G(index_type(1), value_type(1));
			while (G.size() < size()) {
				index_type new_G_size = std::min(size(), G.size() << 1);
				mod_polynomial temp = mod_polynomial(vector<value_type>(data.begin(), data.begin() + new_G_size));
				temp[0] += value_type(1);
				if (temp[0] >= mod) {
					temp[0] -= mod;
				}
				G.resize(new_G_size);
				temp -= G.ln();
				(G *= temp).resize(new_G_size);
			}
			return G;
		}
		mod_polynomial sqrt() const {
			if (data.empty()) return *this;
			index_type first_not0 = 0;
			while (first_not0 < size() && !data[first_not0]) {
				first_not0++;
			}
			if (first_not0 == size()) {
				return *this;
			}
			if (first_not0 & 1) {
				std::cerr << "mod poly sqrt with the exponent of the first non-zero parameter is odd" << std::endl;
				exit(1);
			}
			if (quickpower(data[first_not0], (mod - 1) / 2, mod) != 1) {
				std::cerr << "mod poly sqrt with the first non-zero parameter not quadratic residue" << std::endl;
				exit(1);
			}
			mod_polynomial G(index_type(1), quadratic_residue(data[first_not0], mod));
			while (G.size() < size() - first_not0) {
				index_type new_G_size = std::min(size() - first_not0, G.size() << 1);
				G.resize(new_G_size);
				G += mod_polynomial(vector<value_type>(data.begin() + first_not0, data.begin() + first_not0 + new_G_size)) * G.inv();
				G.resize(new_G_size);
				for (value_type &i : G.data) {
					i = ((i & 1 ? (i + mod) : i) >> 1);
				}
			}
			G.data.insert(G.data.begin(), first_not0 / 2, 0);
			G.data.insert(G.data.end(), first_not0 / 2, 0);
			return G;
		}
		mod_polynomial pow(calc_type k, calc_type kmodphi, bool large = 0) const {
			if (k >= mod || k != kmodphi || large) {
				if (size() == 0 || data[0] == 0) {
					return mod_polynomial(size());
				}
			}
			k %= mod;
			kmodphi %= phi;
			index_type first_not0 = 0;
			while (first_not0 < size() && !data[first_not0]) {
				first_not0++;
			}
			if (first_not0 == size()) {
				return *this;
			}
			calc_type end0 = first_not0 * k;
			if (end0 >= size()) {
				return mod_polynomial(size());
			}
			mod_polynomial f = vector<value_type>(data.begin() + first_not0, data.end());
			calc_type f0 = f[0];
			calc_type invf0 = quickpower(f[0], phi - 1, mod);
			for (value_type &i : f.data) {
				i = i * invf0 % mod;
			}
			f = f.ln();
			for (value_type &i : f.data) {
				i = i * k % mod;
			}
			f = f.exp();
			f0 = quickpower(f0, kmodphi, mod);
			for (value_type &i : f.data) {
				i = i * f0 % mod;
			}
			f.data.insert(f.data.begin(), end0, 0);
			f.data.resize(size());
			return f;
		}
		mod_polynomial pow(calc_type k) const {
			return pow(k, k);
		}
		mod_polynomial pow(const std::string &k, value_type radix = 10) const {
			// 2 <= radix <= 1
			calc_type kmod = 0, kmodphi = 0;
			bool large = 0;
			for (unsigned i : k) {
				kmod = kmod * radix + c2i[i];
				if (kmod >= mod) large = 1;
				kmod %= mod;
				kmodphi = (kmodphi * radix + c2i[i]) % phi;
			}
			return pow(kmod, kmodphi, large);
		}
		mod_polynomial mfac() const {
			mod_polynomial ans = *this;
			calc_type fac = 1;
			for (index_type i = 0; i < data.size(); i++) {
				ans.data[i] = ans.data[i] * fac % mod;
				fac = fac * (i + 1) % mod;
			}
			return ans;
		}
		friend ostream &operator<<(ostream &os, const mod_polynomial &a) {
			a.print(os);
			return os;
		}
		template<typename os_T>
		void print(os_T &os) const {
			os.put('[');
			for (index_type i = 0; i < data.size(); i++) {
				if (i) {
					os.put(',');
				}
				os << data[i];
			}
			os.put(']');
		}
		template<typename os_T>
		void print_egf(os_T &os) const {
			os.put('[');
			calc_type fac = 1;
			for (index_type i = 0; i < data.size(); i++) {
				if (i) {
					os.put(',');
				}
				os << data[i] * fac % mod;
				fac = fac * (i + 1) % mod;
			}
			os.put(']');
		}
	};
	using poly998244353 = mod_polynomial<998244353>;
	using poly_k27 = mod_polynomial<2013265921>; // biggest max_k when mod is in int
	template<typename Ta, typename Tb, typename Tc>
	void triple_NTT(index_type n, index_type m, Ta a, Tb b, Tc c) {
		// store a[0..n-1]*b[0..m-1] to c
		if (!n || !m) {
			return;
		}
		using poly1 = mod_polynomial<2013265921>;
		using poly2 = mod_polynomial<469762049>;
		using poly3 = mod_polynomial<1811939329>;
		poly1 a1(n), b1(m);
		poly2 a2(n), b2(m);
		poly3 a3(n), b3(m);
		for (index_type i = 0; i < n; i++) {
			a1[i] = *a % poly1::MOD;
			a2[i] = *a % poly2::MOD;
			a3[i] = *a % poly3::MOD;
			++a;
		}
		for (index_type i = 0; i < m; i++) {
			b1[i] = *b % poly1::MOD;
			b2[i] = *b % poly2::MOD;
			b3[i] = *b % poly3::MOD;
			++b;
		}
		poly1 ans1 = a1 * b1;
		poly2 ans2 = a2 * b2;
		poly3 ans3 = a3 * b3;
		for (index_type i = 0; i + 1 < n + m; i++) {
			*c = CRT<__int128>(CRT<__int128>(ans1[i], ans1.MOD, ans2[i], ans2.MOD), (__int128)ans1.MOD * ans2.MOD, ans3[i], ans3.MOD);
			++c;
		}
	}
	value_type *bb;
	template<value_type mod, typename Ta>
	void ex_fibonacci_DaC_solve(index_type n, Ta a, value_type *b) {
		if (n == 1) {
			if (*a) {
				*b = calc_type(*b) * quickpower((1 + mod - (*a % mod)) % mod, calc_phi(mod) - 1, mod);
			}
			return;
		}
		ex_fibonacci_DaC_solve<mod, Ta>(n >> 1, a, b);
		mod_polynomial<mod> a_fun, b_fun;
		a_fun.data = vector<value_type>(a, std::next(a, n));
		b_fun.data = vector<value_type>(b, b + (n >> 1));
		b_fun *= a_fun;
		for (index_type i = n >> 1; i < n; i++) {
			b[i] = (calc_type(b[i]) + b_fun[i]) % mod;
		}
		a_fun.data.clear();
		a_fun.data.shrink_to_fit();
		b_fun.data.clear();
		b_fun.data.shrink_to_fit();
		ex_fibonacci_DaC_solve<mod, Ta>((n + 1) >> 1, a, b + (n >> 1));
	}
	template<value_type mod, typename Ta>
	vector<value_type> ex_fibonacci_DaC(index_type n, Ta a, value_type bgn = 1) {
		vector<value_type> b(n, value_type(0));
		b[0] = bgn % mod;
		bb = b.data();
		// calculate b[i=1..n-1]=sum(j=0..i,b[i]*a[j])
		// using divide and conquer
		if (*a == 1) {
			return b;
		}
		ex_fibonacci_DaC_solve<mod, Ta>(n, a, b.data());
		return b;
	}
}
#endif





#include <bits/stdc++.h>
// #include <bits/extc++.h>
#define multiple_cases(T) signed T; cin >> T; while (T--)
#define variable_name(x) #x
#define all(x) (x).begin(), (x).end()
#define adebug(a, b, c) #a << "[" << (b) << "..." << (c) << "] = " << vector<typename decay<decltype(*((a) + (b)))>::type>((a) + (b), (a) + (c) + 1)
#define file_io(a) (freopen(#a ".in", "r", stdin), freopen(#a ".out", "w", stdout))
#ifdef assert
#undef assert
#endif
#define assert(x) if (!(x)) { std::cerr << "Assertion failed: " << #x << ", line " << __LINE__ << std::endl; exit(1); } else;
using namespace std;
// using namespace __gnu_cxx;
// using namespace __gnu_pbds;
const int mod = 167772161;
template<typename T, typename Tb>
T quickpower(T a, Tb b) {
	if (b < 0) b = b % (mod - 1) + mod - 1;
	T c = 1;
	while (b) {
		if (b & 1) {
			c *= a;
			c %= mod;
		}
		a *= a;
		a %= mod;
		b >>= 1;
	}
	return c;
}
template<typename T, typename Tb>
T auto_quickpower(T a, Tb b) {
	T c = 1;
	while (b) {
		if (b & 1) {
			c *= a;
		}
		a *= a;
		b >>= 1;
	}
	return c;
}
namespace quick_io {
	template<typename... Args>
	ostream& operator<<(ostream& os, const tuple<Args...>& t);
	template<typename T, typename Alloc>
	ostream &operator<<(ostream &A, const vector<T, Alloc> &b);
	template<typename T, typename Alloc>
	ostream &operator<<(ostream &A, const deque<T, Alloc> &b);
	template<typename T1, typename T2>
	ostream &operator<<(ostream &A, const pair<T1, T2> &b);
	template<typename T, typename Compare, typename Alloc>
	ostream &operator<<(ostream &A, const set<T, Compare, Alloc> &b);
	template<typename T, typename Compare, typename Alloc>
	ostream &operator<<(ostream &A, const multiset<T, Compare, Alloc> &b);
	template<typename T, typename T2, typename Compare, typename Alloc>
	ostream &operator<<(ostream &A, const map<T, T2, Compare, Alloc> &b);
	template<typename T, typename T2, typename Compare, typename Alloc>
	ostream &operator<<(ostream &A, const multimap<T, T2, Compare, Alloc> &b);
	template<typename T, typename Hash, typename KeyEqual, typename Alloc>
	ostream &operator<<(ostream &A, const unordered_set<T, Hash, KeyEqual, Alloc> &b);
	template<typename T, typename Hash, typename KeyEqual, typename Alloc>
	ostream &operator<<(ostream &A, const unordered_multiset<T, Hash, KeyEqual, Alloc> &b);
	template<typename T, typename T2, typename Hash, typename KeyEqual, typename Alloc>
	ostream &operator<<(ostream &A, const unordered_map<T, T2, Hash, KeyEqual, Alloc> &b);
	template<typename T, typename T2, typename Hash, typename KeyEqual, typename Alloc>
	ostream &operator<<(ostream &A, const unordered_multimap<T, T2, Hash, KeyEqual, Alloc> &b);
	template<typename T, typename Alloc>
	ostream &operator<<(ostream &A, const vector<T, Alloc> &b) {
		A << "[";
		for (typename vector<T, Alloc>::const_iterator it = b.begin(); it != b.end(); ++it) {
			if (it != b.begin()) A << ",";
			A << *it;
		}
		return A << "]";
	}
	template<typename T, typename Alloc>
	ostream &operator<<(ostream &A, const deque<T, Alloc> &b) {
		A << "[";
		for (typename deque<T, Alloc>::const_iterator it = b.begin(); it != b.end(); ++it) {
			if (it != b.begin()) A << ",";
			A << *it;
		}
		return A << "]";
	}
	template<typename T1, typename T2>
	ostream &operator<<(ostream &A, const pair<T1, T2> &b) {
		return A << '(' << b.first << ',' << b.second << ')';
	}
	template<typename T, typename Compare, typename Alloc>
	ostream &operator<<(ostream &A, const set<T, Compare, Alloc> &b) {
		A << "{";
		for (typename set<T, Compare, Alloc>::const_iterator it = b.begin(); it != b.end(); ++it) {
			if (it != b.begin()) A << ",";
			A << *it;
		}
		return A << "}";
	}
	template<typename T, typename Compare, typename Alloc>
	ostream &operator<<(ostream &A, const multiset<T, Compare, Alloc> &b) {
		A << "{";
		for (typename multiset<T, Compare, Alloc>::const_iterator it = b.begin(); it != b.end(); ++it) {
			if (it != b.begin()) A << ",";
			A << *it;
		}
		return A << "}";
	}
	template<typename T, typename T2, typename Compare, typename Alloc>
	ostream &operator<<(ostream &A, const map<T, T2, Compare, Alloc> &b) {
		A << "{";
		for (typename map<T, T2, Compare, Alloc>::const_iterator it = b.begin(); it != b.end(); ++it) {
			if (it != b.begin()) A << ",";
			A << *it;
		}
		return A << "}";
	}
	template<typename T, typename T2, typename Compare, typename Alloc>
	ostream &operator<<(ostream &A, const multimap<T, T2, Compare, Alloc> &b) {
		A << "{";
		for (typename multimap<T, T2, Compare, Alloc>::const_iterator it = b.begin(); it != b.end(); ++it) {
			if (it != b.begin()) A << ",";
			A << *it;
		}
		return A << "}";
	}
	template<typename T, typename Hash, typename KeyEqual, typename Alloc>
	ostream &operator<<(ostream &A, const unordered_set<T, Hash, KeyEqual, Alloc> &b) {
		A << "{";
		for (typename unordered_set<T, Hash, KeyEqual, Alloc>::const_iterator it = b.begin(); it != b.end(); ++it) {
			if (it != b.begin()) A << ",";
			A << *it;
		}
		return A << "}";
	}
	template<typename T, typename Hash, typename KeyEqual, typename Alloc>
	ostream &operator<<(ostream &A, const unordered_multiset<T, Hash, KeyEqual, Alloc> &b) {
		A << "{";
		for (typename unordered_multiset<T, Hash, KeyEqual, Alloc>::const_iterator it = b.begin(); it != b.end(); ++it) {
			if (it != b.begin()) A << ",";
			A << *it;
		}
		return A << "}";
	}
	template<typename T, typename T2, typename Hash, typename KeyEqual, typename Alloc>
	ostream &operator<<(ostream &A, const unordered_map<T, T2, Hash, KeyEqual, Alloc> &b) {
		A << "{";
		for (typename unordered_map<T, T2, Hash, KeyEqual, Alloc>::const_iterator it = b.begin(); it != b.end(); ++it) {
			if (it != b.begin()) A << ",";
			A << *it;
		}
		return A << "}";
	}
	template<typename T, typename T2, typename Hash, typename KeyEqual, typename Alloc>
	ostream &operator<<(ostream &A, const unordered_multimap<T, T2, Hash, KeyEqual, Alloc> &b) {
		A << "{";
		for (typename unordered_multimap<T, T2, Hash, KeyEqual, Alloc>::const_iterator it = b.begin(); it != b.end(); ++it) {
			if (it != b.begin()) A << ",";
			A << *it;
		}
		return A << "}";
	}
	void print_tuple(ostream&, const tuple<>&) {}
	template<typename T, typename... Rest>
	void print_tuple(ostream& os, const tuple<T, Rest...>& t) {
		os << get<0>(t);
		if (sizeof...(Rest) > 0) {
			os << ",";
			print_tuple(os, reinterpret_cast<const tuple<Rest...>&>(t));
		}
	}
	template<typename... Args>
	ostream& operator<<(ostream& os, const tuple<Args...>& t) {
		os << "(";
		print_tuple(os, t);
		return os << ")";
	}
	template<typename T1, typename T2>
	istream &operator>>(istream &A, pair<T1, T2> &b) {
		return A >> b.first >> b.second;
	}
	template<typename T>
	void print_array(T b, T e, string s = " ") {
		while (b != e) {
			cout << *b;
			b++;
			if (b != e) {
				cout << s;
			}
		}
	}
	template<typename T>
	void auto_print(T &b, size_t n, string s = " ") {
		for (size_t i = 1; i < n; i++) {
			cout << b[i] << s;
		}
		cout << b[n];
	}
	template<typename T>
	void auto_print(T &b, string s = " ") {
		for (auto i : b) {
			cout << i << s;
		}
	}
	template<typename T>
	void print_n(T b, size_t n, string s = " ") {
		if (n == 0) return;
		cout << *b;
		for (size_t i = 1; i < n; i++) {
			b++;
			cout << s << *b;
		}
	}
	template<typename T>
	void read_array(T b, T e) {
		while (b != e) {
			cin >> *b;
			b++;
		}
	}
	template<typename T>
	void auto_read(T &b, size_t n) {
		for (size_t i = 1; i <= n; i++) {
			cin >> b[i];
		}
	}
	template<typename T>
	void read_n(T b, size_t n) {
		cin >> *b;
		for (size_t i = 1; i < n; i++) {
			b++;
			cin >> *b;
		}
	}
	template <typename T>
	std::string to_string(const T& value) {
		std::ostringstream oss;
		oss << value;
		return oss.str();
	}
	std::string debug_index() {
		return "";
	}
	template <typename first_t, typename... rest_t>
	std::string debug_index(const first_t& first, const rest_t&... rest) {
		return "[" + to_string(first) + "]" + debug_index(rest...);
	}
	template <typename T>
	auto get_value(T&& arr) -> decltype(std::forward<T>(arr)) {
		return std::forward<T>(arr);
	}
	template <typename T, typename first_t, typename... rest_t>
	auto get_value(T&& arr, first_t&& first, rest_t&&... rest) {
		return get_value(
			std::forward<T>(arr)[std::forward<first_t>(first)],
			std::forward<rest_t>(rest)...
		);
	}
	#define debug(first, ...) #first << debug_index(__VA_ARGS__) << " = " << get_value(first, ##__VA_ARGS__)
	#define spc << ' ' <<
	#undef quick_io_int_length_limit
	#undef quick_io_int_radix_type
	#undef quick_io_length_type
}
using namespace quick_io;
namespace MATH {
	template<typename Ta, typename Tb, typename Tm>
	Ta quickpower(Ta a, Tb b, Tm MOD) { // MOD \in P
		if (b < 0) {
			b = b % (MOD - 1) + MOD - 1;
		}
		a %= MOD;
		Ta c = 1;
		while (b) {
			if (b & 1) {
				c *= a;
				c %= MOD;
			}
			a *= a;
			a %= MOD;
			b >>= 1;
		}
		return c;
	}
	template<typename T>
	T gcd(T a, T b) {
		if (b == T(0))
			return a;
		return gcd(b, a % b);
	}
	template<typename T>
	T lcm(T a, T b) {
		return a * b / gcd(a, b);
	}
	template<typename T, typename T1, typename T2>
	T exgcd(T a, T b, T1 &x, T2 &y) {
		if (b == 0) {
			x = 1;
			y = 0;
			return a;
		}
		T ans = exgcd(b, a % b, x, y);
		T1 X = y;
		T2 Y = (T2)x - ((T2)a / (T2)b) * y;
		x = X;
		y = Y;
		return ans;
	}
	int log2_(char k) { return 31 - __builtin_clz((unsigned int)k); }
	int log2_(unsigned char k) { return 31 - __builtin_clz((unsigned int)k); }
	int log2_(short k) { return 31 - __builtin_clz((unsigned int)k); }
	int log2_(unsigned short k) { return 31 - __builtin_clz((unsigned int)k); }
	int log2_(int k) { return 31 - __builtin_clz((unsigned int)k); }
	int log2_(unsigned int k) { return 31 - __builtin_clz((unsigned int)k); }
	int log2_(long long k) { return 63 - __builtin_clzll((unsigned long long)k); }
	int log2_(unsigned long long k) { return 63 - __builtin_clzll((unsigned long long)k); }
	template<typename T, typename T2>
	void build_power(T *power_array, T2 power_base, size_t len) {
		power_array[0] = 1;
		for (size_t i = 1; i <= len; i++) {
			power_array[i] = power_array[i - 1] * (T)power_base;
		}
	}
	template<typename T1, typename T2>
	void build_factorial(int n, T1 *f, T2 *inv) {
		f[0] = 1;
		for (int i = 1; i <= n; i++) {
			f[i] = f[i - 1] * (T1)i;
		}
		if (inv == nullptr) {
			return;
		}
		inv[n] = T2(1) / T2(f[n]);
		for (int i = n - 1; i >= 0; i--) {
			inv[i] = inv[i + 1] * (T2)(i + 1);
		}
	}
	template<typename T1, typename T2>
	T1 C(size_t n, size_t m, T1 *f, T2 *i) {
		if (m > n) return 0;
		return f[n] * (T1)i[m] * (T1)i[n - m];
	}
}
namespace modulo_int {
	#define mint_int long long
	void exgcd(mint_int& x, mint_int& y, mint_int n, mint_int m) {
		if (m) {
			exgcd(y, x, m, n % m);
			y -= n / m * x;
		} else {
			x = 1;
			y = 0;
		}
	}
	mint_int mint_exgcd_a, mint_exgcd_b;
	#define mint_mod mod
	struct mint {
		mint_int n;
		mint() : n(0) {}
		mint(const mint_int &_n) { n = (_n % mint_mod + mint_mod) % mint_mod; }
		template<typename T> const mint operator+(const T &x) const { return n + mint(x).n; }
		template<typename T> const mint operator-(const T &x) const { return n - mint(x).n; }
		template<typename T> const mint operator*(const T &x) const { return n * mint(x).n; }
		template<typename T> const mint operator%(const T &x) const { return n % mint(x).n; }
		template<typename T> const mint operator|(const T &x) const { return n | mint(x).n; }
		template<typename T> const mint operator&(const T &x) const { return n & mint(x).n; }
		template<typename T> const mint operator^(const T &x) const { return n ^ mint(x).n; }
		template<typename T> const mint operator/(const T &x) const {
			exgcd(mint_exgcd_a, mint_exgcd_b, mint(x).n, mint_mod);
			return n * mint_exgcd_a;
		}
		template<typename T> mint &operator+=(const T x) { return *this = *this + (mint)x; }
		template<typename T> mint &operator-=(const T x) { return *this = *this - (mint)x; }
		template<typename T> mint &operator*=(const T x) { return *this = *this * (mint)x; }
		template<typename T> mint &operator/=(const T x) { return *this = *this / (mint)x; }
		template<typename T> mint &operator%=(const T x) { return *this = *this % (mint)x; }
		template<typename T> mint &operator|=(const T x) { return *this = *this | (mint)x; }
		template<typename T> mint &operator&=(const T x) { return *this = *this & (mint)x; }
		template<typename T> mint &operator^=(const T x) { return *this = *this ^ (mint)x; }
		mint &operator++() { return *this = n + 1; }
		mint &operator--() { return *this = n - 1; }
		mint operator++(signed) {
			n = ((n + 1 == mint_mod) ? 0 : (n + 1));
			return n - 1;
		}
		mint operator--(signed) {
			n = (n ? (n - 1) : (mint_mod - 1));
			return n + 1;
		}
		template<typename T> bool  operator<(const T &b) { return n <  mint(b).n; }
		template<typename T> bool operator<=(const T &b) { return n <= mint(b).n; }
		template<typename T> bool  operator>(const T &b) { return n >  mint(b).n; }
		template<typename T> bool operator>=(const T &b) { return n >= mint(b).n; }
		template<typename T> bool operator==(const T &b) { return n == mint(b).n; }
		template<typename T> bool operator!=(const T &b) { return n != mint(b).n; }
		operator mint_int() const { return n; }
		mint operator-() const { return -n; }
		const mint &operator+() const { return *this; }
	};
	istream &operator>>(istream &A, mint &b) {
		mint_int c;
		A >> c;
		b = c;
		return A;
	}
	ostream &operator<<(ostream &A, const mint &b) {
		return A << b.n;
	}
	#undef mint_mod
	#undef mint_int
}
namespace fast_ios {
	// #define fast_ios_buffer_enough
	// #define fast_is_buffer_enough
	// #define fast_os_buffer_enough
	// #define fast_ios_jump_invisible
	// #define fast_is_jump_invisible
	// #define fast_os_jump_invisible
	#ifdef fast_ios_buffer_enough
		#define fast_is_buffer_enough
		#define fast_os_buffer_enough
	#endif
	#ifdef fast_ios_jump_invisible
		#define fast_is_jump_invisible
		#define fast_os_jump_invisible
	#endif
	template<typename T>
	struct fast_make_unsigned : make_unsigned<T> {};
	template<>
	struct fast_make_unsigned<__int128> {
		typedef unsigned __int128 type;
	};
	template<>
	struct fast_make_unsigned<unsigned __int128> {
		typedef unsigned __int128 type;
	};
	template<size_t buffer_size = 65536>
	struct fast_reader_t {
		// short, int, long, long long, __int128
		// unsigned short, int, long, long long, __int128
		// very safe if there are no overflow
		size_t cursor;
		unsigned char c;
		unsigned char buffer[buffer_size];
		inline fast_reader_t() : cursor(buffer_size), c(EOF) {}
		inline unsigned char &get() {
			#ifndef fast_is_buffer_enough
			if (cursor < buffer_size) {
			#endif
				return c = buffer[cursor++];
			#ifndef fast_is_buffer_enough
			}
			for (size_t i = fread(buffer, 1, buffer_size, stdin); i < buffer_size; i++) {
				buffer[i] = EOF;
			}
			return c = buffer[(cursor = 0)++];
			#endif
		}
		inline void unget() {
			cursor--;
		}
		template<typename T>
		typename enable_if<(is_integral<T>::value
							&& is_unsigned<T>::value
							|| is_same<T, unsigned __int128>::value)
						&& !is_same<T, unsigned char>::value
						 , fast_reader_t&>::type
		inline operator>>(T &x) {
			x = 0;
			while (get() < '0' || c > '9');
			do {
				x = (x << 3) + (x << 1) + (c ^ '0');
			} while (get() >= '0' && c <= '9');
			#ifndef fast_is_jump_invisible
			unget();
			#endif
			return *this;
		}
		template<typename T>
		typename enable_if<(is_integral<T>::value
							&& is_signed<T>::value
							|| is_same<T, __int128>::value)
						&& !is_same<T, char>::value
						 , fast_reader_t&>::type
		inline operator>>(T &x) {
			typename fast_make_unsigned<T>::type x_ = 0;
			bool sign = false;
			while ((get() < '0' || c > '9') && c != '-' && c != '+');
			if (c == '-') {
				sign = true;
				get();
			} else if (c == '+') {
				get();
			}
			do {
				x_ = (x_ << 3) + (x_ << 1) + (c ^ '0');
			} while (get() >= '0' && c <= '9');
			if (sign && x_) {
				x = -T(x_ - 1) - 1;
			} else {
				x = T(x_);
			}
			#ifndef fast_is_jump_invisible
			unget();
			#endif
			return *this;
		}
		inline fast_reader_t &operator>>(char &x) {
			while (!isgraph(get()));
			x = c;
			return *this;
		}
		inline fast_reader_t &operator>>(unsigned char &x) {
			while (!isgraph(get()));
			x = c;
			return *this;
		}
		inline fast_reader_t &operator>>(string &x) {
			x = "";
			while (get() <= 32);
			do {
				x += c;
			} while (get() > 32);
			#ifndef fast_is_jump_invisible
			unget();
			#endif
			return *this;
		}
		inline fast_reader_t &operator>>(char *x) {
			while (get() <= 32);
			do {
				*(x++) = c;
			} while (get() > 32);
			*x = 0;
			#ifndef fast_is_jump_invisible
			unget();
			#endif
			return *this;
		}
		template<typename T>
		typename enable_if<is_floating_point<T>::value, fast_reader_t&>::type
		inline operator>>(T &x) {
			x = 0;
			bool sign = false;
			while ((get() < '0' || c > '9') && c != '-' && c != '+' && c != '.');
			if (c == '-') {
				sign = true;
				get();
			} else if (c == '+') {
				get();
			} else if (c == '.') {
				unget();
			}
			if (c != '.') do {
				x = x * 10 + (c ^ '0');
			} while (get() >= '0' && c <= '9');
			if (c == '.') {
				T f = 0.1;
				while (get() >= '0' && c <= '9') {
					x += (c ^ '0') * f;
					f /= 10;
				}
			}
			if (sign) {
				x = -x;
			}
			unget();
			return *this;
		}
	};
	template<size_t buffer_size = 65536>
	struct fast_writer_t {
		// short, int, long, long long, __int128
		// unsigned short, int, long, long long, __int128
		size_t cursor;
		unsigned char buffer[buffer_size];
		inline fast_writer_t() : cursor(0) {}
		inline ~fast_writer_t() {
			if (cursor) {
				flush();
			}
		}
		inline void flush() {
			__builtin_fwrite(buffer, 1, cursor, stdout);
			cursor = 0;
		}
		inline void put(unsigned char c) {
			buffer[cursor++] = c;
			#ifndef fast_os_buffer_enough
			if (cursor == buffer_size) {
				flush();
			}
			#endif
		}
		template<typename T>
		typename enable_if<(is_integral<T>::value
							&& is_unsigned<T>::value
							|| is_same<T, unsigned __int128>::value)
						&& !is_same<unsigned char, T>::value,
						fast_writer_t&>::type
		inline operator<<(const T &x) {
			if (x >= T(10)) {
				*this << x / T(10);
			}
			put('0' ^ x % T(10));
			return *this;
		}
		template<typename T>
		typename enable_if<(is_integral<T>::value
							&& is_signed<T>::value
							|| is_same<T, __int128>::value)
						&& !is_same<char, T>::value,
						fast_writer_t&>::type
		inline operator<<(const T &x) {
			typename fast_make_unsigned<T>::type x_ = x;
			if (x < T(0)) {
				put('-');
				x_ = 0 - x_;
			}
			return *this << x_;
		}
		inline fast_writer_t &operator<<(char x) {
			put(x);
			return *this;
		}
		inline fast_writer_t &operator<<(unsigned char x) {
			put(x);
			return *this;
		}
		inline fast_writer_t &operator<<(const string &x) {
			for (string::const_iterator it = x.cbegin(); it != x.cend(); it++) {
				put(*it);
			}
			return *this;
		}
		inline fast_writer_t &operator<<(const char *x) {
			while (*x) {
				put(*(x++));
			}
			return *this;
		}
		inline fast_writer_t &operator<<(const unsigned char *x) {
			while (*x) {
				put(*(x++));
			}
			return *this;
		}
	};
	fast_reader_t<> ewin;
	fast_writer_t<> ewout;
}
#define int long long
#if 1
using ll = long long;
using ull = unsigned long long;
using i8 = int8_t;
using u8 = uint8_t;
using i16 = int16_t;
using u16 = uint16_t;
using i32 = int32_t;
using u32 = uint32_t;
using i64 = int64_t;
using u64 = uint64_t;
using i128 = __int128_t;
using u128 = __uint128_t;
using pii = pair<int, int>;
using vi = vector<int>;
using vvi = vector<vi>;
using vpii = vector<pii>;
using sti = set<int>;
using mpii = map<int, int>;
using usti = unordered_set<int>;
using umpii = unordered_map<int, int>;
using msti = multiset<int>;
using umsti = unordered_multiset<int>;
using sos = ostream;
using sis = istream;
using soss = ostringstream;
using siss = istringstream;
#endif
#define min(x, y) ((x) < (y) ? (x) : (y))
#define max(x, y) ((x) > (y) ? (x) : (y))
#define mmin(x, y) ((x) < (y) ? (x) : (y))
#define mmax(x, y) ((x) > (y) ? (x) : (y))
#define Cpre(x) mint fac[(x) + 5], inv[(x) + 5]; struct Cpre##x##_t { Cpre##x##_t() { build_factorial(x, fac, inv); } } Cpre##x;
#define lowbit(x) ((x) & -(x))
#define abs(x) ((x) < 0 ? -(x) : (x))
// #define swap(a,b) a ^= b ^= a ^= b
#define INF 1e18
#define bin(a,b) bitset<a>(b)
#define getbit(a, b) (((a) >> (b)) & 1)
#define cde(...) cout << debug(__VA_ARGS__) << endl
#define dmi << '-' <<
#define dpl << '+' <<
#define dmu << '*' <<
#define ddi << '/' <<
#define dor << '|' <<
#define dan << '&' <<
#define dxo << '^' <<
#define dno << '!' <<
#define dco << ',' <<
#define ddo << '.' <<
#define mpow auto_quickpower<mint>
ostream &cans(cout);
// #define cout cerr
using namespace MATH;
using modulo_int::mint;
using fast_ios::ewin;
using fast_ios::ewout;
// #define cin ewin
// #define cout ewout

Cpre(1000005);
int n, k;
signed main() {
	cin >> n >> k;
	if (k > n) {
		for (int i = 0; i <= n; i++) {
			cout << "0 ";
		}
		return 0;
	}
	polynomial::mod_polynomial<167772161> C(n + 1);
	for (int i = 1; i <= n; i++) {
		C[i] = inv[i] * fac[i - 1];
	}
	C = C.pow(k).mfac();
	for (int i = 0; i <= n; i++) {
		cout << (inv[k] * C[i]).n << ' ';
	}
	return 0;
}
```
:::
