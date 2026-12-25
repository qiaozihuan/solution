调了一个半小时，烦死了。

---

## 第一步，简化 $[P,Q]$。

把 $[P,Q]$ 转成小于等于 $Q$ 的减小于等于 $\operatorname{prev\_permutation}(P)$ 的。

下面讨论对于排列 $P$ 如何求小于等于 $P$ 的答案。

同时下面暂时认为 $L>0$。

---

## 第二步，套用结论，简化 $[L,R]$

### $L=0$ 的处理

考虑无解的情况，这当且仅当最后一位不是 $n$，容斥一下，计算小于等于 $P$ 的排列数量，和小于等于 $P$ 且最后一位是 $n$ 的排列数量，上面说过怎么转换“小于等于一个长度为 $n$ 的排列且最后一位是 $n$ 的排列”和“小于等于一个长度为 $n-1$ 的排列”。因此这个问题可以转化成求两次排列的序号。

排列的序号是 $1+\sum\limits_{i=1}^n(n-i)!\sum\limits_{j=i+1}^n[P_j<P_i]$。因此这个问题处理完了。

处理完这个后面认为 $L>0$。

### 分析 $\operatorname{cnt}$ 是个啥

这个结论在 [P10305](https://www.luogu.com.cn/problem/P10305) 中亦有记载。

大致证明可以看我在那个题的题解 <https://www.luogu.com.cn/article/jrjg48tx>。这里直接放结论：

$$
\operatorname{cnt}(A)=
\begin{cases}
2^{\left|\left\{i\in\{1,\ldots,n-1\}\mid
A_i=\max\limits_{1\le j\le i}A_j\right\}\right|},
& A_n=n,\\
0,& A_n\ne n.
\end{cases}
$$

（人话：当最后一位不是 $n$ 就无解，否则就是二的除了最后一位的前缀最大值数量次幂。）

这样问题关于 $[L,R]$ 的部分可以转化为前 $n-1$ 个元素前缀最大值数量在某个范围内，也就是 $[\left\lceil\log_2 L\right\rceil,\left\lfloor\log_2 R\right\rfloor]$。

---

## 第三步，计算答案

首先如果最后一位不是 $n$，那就找到小于 $P$ 的最大的最后是 $n$ 的排列代替 $P$，观察发现这等价于把 $n$ 挪到最后，并把跨过的元素降序排列。后面讨论的 $n$ 都是输入的 $n-1$。

我们设长度为 $n$ 的有 $m$ 个前缀最大值的排列数量为 $f(n,m)$。

我们枚举 $\operatorname{LCP}(A,P)=i-1\in[0,n-1]$，前 $i-1$ 位造成的前缀最大值数量的贡献就可以知道，同时前面的最大值也可以知道。（对于 $A=P$ 的情况随便判断一下就好了。）

这时候有两类可能的贡献。

### 第一种情况，$A_i<\max\limits_{j=1}^{i-1}P_j$

因为 $\operatorname{LCP}(A,P)=i-1$，所以 $A_i$ 也需要小于 $P_i$，$A_i$ 可以取 $P_{i\dots n}$，我们可以用树状数组求出符合条件的 $A_i$ 的方案数。

选择了一个比较小的东西放在 $i$，剩下的东西中大于 $\max\limits_{j=1}^{i-1}P_j$ 的元素数量是固定的，而且之后造成贡献的只与它们有关，另外我们还需要在剩下的位置中排列仍然小于 $\max\limits_{j=1}^{i-1}P_j$ 的其他元素。设 $t=\left|\left\{x\in\left\{P_{i\dots n}\right\}|x<\min\left\{P_i,\max\limits_{j=1}^{i-1}P_j\right\}\right\}\right|$，$u=\left|\left\{x\in\left\{P_{i\dots n}\right\}|x>\max\limits_{j=1}^{i-1}P_j\right\}\right|$，这是用树状数组可以求出的。维护 $p$ 为 $P$ 中 $[1,i-1]$ 的前缀最大值数量。

那么这个 $i$ 造成的答案就是：

$$t\cdot\frac{(n-i)!}{u!}\cdot\sum_{m+p\in[\left\lceil\log_2 L\right\rceil,\left\lfloor\log_2 R\right\rfloor]}f(u,m)$$

### 第二种情况，$A_i>\max\limits_{j=1}^{i-1}P_j$

定义 $v=\left|\left\{x\in\left\{P_{i\dots n}\right\}|x<P_i\right\}\right|$，$t$ 和 $u$ 沿用上面的定义，我们枚举 $A_i$ 在 $A_{i\dots n}$ 中的排名 $j\in[t+1,v]$。这时候只有大于第 $j$ 个的元素才可能做出贡献。可以计算出贡献为：

$$\sum_{j=t+1}^v\frac{(n-i)!}{(n-i+1-j)!}\cdot\sum_{m+p+1\in[\left\lceil\log_2 L\right\rceil,\left\lfloor\log_2 R\right\rfloor]}f(n-i+1-j,m)$$

---

## 第四步，计算 $f$

最后一位如果填 $n$，则必定会做出一点贡献，否则贡献全部来自前面，前面的数可以压成 $n-1$ 的排列，因此可以推出递推公式 $f(n,m)=f(n-1,m-1)+f(n-1,m)\times(n-1)$。我们需要用到 $n\times \log R$ 个 $f$，使用 32 位整数存储，发现空间刚好够用。

---

## 第五步，优化

推理到这就可以写 $O(n^2\log R)$ 做法了，我们发现对 $f$ 的 $m$ 这一维做前缀和可以把 $\log R$ 消掉。

继续观察式子，发现只有 $t$ 和 $(n-i)!$ 与 $i$ 有关（其他地方 $i$ 只决定枚举边界啥的，与内层具体数值无关），其他东西都只与某对 $(n,m)$ 的 $\frac{f(n,m)}{n!}$ 有关，而第二个式子只需要求 $\frac{f(n,m)}{n!}$ 的一个子矩阵和。考虑计算 $\frac{f(n,m)}{n!}$ 的二维前缀和，因此每一次只需要 $O(1)$ 就能计算答案。

---

总时空复杂度均为线性对数。

:::success[代码]
```cpp
#include <bits/stdc++.h>
using namespace std;
const int mod = 998244353;
namespace MATH {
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
		template<typename T> const mint operator/(const T &x) const {
			exgcd(mint_exgcd_a, mint_exgcd_b, mint(x).n, mint_mod);
			return n * mint_exgcd_a;
		}
		template<typename T> mint &operator+=(const T x) { return *this = *this + (mint)x; }
		template<typename T> mint &operator-=(const T x) { return *this = *this - (mint)x; }
		mint operator++(signed) {
			n = ((n + 1 == mint_mod) ? 0 : (n + 1));
			return n - 1;
		}
		operator mint_int() const { return n; }
	};
	ostream &operator<<(ostream &A, const mint &b) {
		return A << b.n;
	}
	#undef mint_mod
	#undef mint_int
}
namespace fast_ios {
	template<size_t buffer_size = 65536>
	struct fast_reader_t {
		size_t cursor;
		unsigned char c;
		unsigned char buffer[buffer_size];
		inline fast_reader_t() : cursor(buffer_size), c(EOF) {}
		inline unsigned char &get() {
			if (cursor < buffer_size) {
				return c = buffer[cursor++];
			}
			for (size_t i = fread(buffer, 1, buffer_size, stdin); i < buffer_size; i++) {
				buffer[i] = EOF;
			}
			return c = buffer[(cursor = 0)++];
		}
		template<typename T>
		typename enable_if<is_integral<T>::value
						&& is_signed<T>::value
						&& !is_same<T, char>::value
						 , fast_reader_t&>::type
		inline operator>>(T &x) {
			typename make_unsigned<T>::type x_ = 0;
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
			x = x_;
			if (sign) {
				x = -x;
			}
			return *this;
		}
	};
	fast_reader_t<> ewin;
}
#define lowbit(x) ((x)&-(x))
template<typename T, typename BIT_index = size_t, typename container = vector<T> >
struct BIT {
	container t;
	BIT(const BIT_index &n) : t(n, 0) {}
	void update(BIT_index x, const T k) {
		if (x == 0) {
			t[0] += k;
		}
		while (x != 0 && x < t.size()) {
			t[x] += k;
			x += lowbit(x);
		}
	}
	T query(BIT_index x) {
		T ans = t[0];
		while (x) {
			ans += t[x];
			x ^= lowbit(x);
		}
		return ans;
	}
};
#define int long long
using ull = unsigned long long;
#define min(x, y) ((x) < (y) ? (x) : (y))
#define Cpre(x) mint fac[(x) + 5], inv[(x) + 5]; struct Cpre##x##_t { Cpre##x##_t() { build_factorial(x, fac, inv); } } Cpre##x;
using namespace MATH;
using modulo_int::mint;
using fast_ios::ewin;
#define cin ewin
#define MAXN 1000005
int n, L, R, p[MAXN], tmp[MAXN];
signed dp[MAXN][62];
Cpre(MAXN);
mint calc_le() {
	BIT<int> t(n + 5);
	for (int i = 1; i <= n; i++) {
		t.update(i, 1);
	}
	mint ans = 0;
	for (int i = 1; i <= n; i++) {
		int o = t.query(p[i]);
		t.update(p[i], -1);
		ans += fac[n - i] * (o - 1);
	}
	return ans;
}
mint solve0() {
	memcpy(tmp, p, sizeof(p));
	n++;
	mint ans = 0;
	ans += calc_le();
	if (p[n] != n) {
		for (int i = 1; i < n; i++) {
			if (p[i] == n) {
				swap(p[i], p[n]);
				sort(p + i, p + n, greater<int>());
			}
		}
	}
	n--;
	ans -= calc_le();
	memcpy(p, tmp, sizeof(p));
	return ans;
}
mint solve() {
	BIT<int> t(n + 5);
	for (int i = 1; i <= n; i++) {
		t.update(i, 1);
	}
	mint ans = 0;
	int cnt_premax = 0, maxn = 0;
	for (int i = 1; i <= n; i++) {
		int m = n - i + 1;
		int ok = t.query(p[i] - 1);
		int qmaxn = t.query(maxn);
		int no_add = min(ok, qmaxn);
		if (no_add)
		ans += (mint)no_add
			 * fac[m - 1]
			 * ((mint)dp[m - qmaxn][R - cnt_premax] - (cnt_premax <= L - 1 ? dp[m - qmaxn][L - cnt_premax - 1] : 0)
			  - (m - qmaxn - 1 >= 0 ? dp[m - qmaxn - 1][R - cnt_premax] : 0)
			  + (cnt_premax <= L - 1 && m - qmaxn - 1 >= 0 ? dp[m - qmaxn - 1][L - cnt_premax - 1] : 0));
		if (no_add != ok) {
			mint nowans = 0;
			nowans += (cnt_premax <= R - 1 && m - no_add - 1 >= 0 ? dp[m - no_add - 1][R - cnt_premax - 1] : 0);
			nowans -= (cnt_premax <= L - 2 && m - no_add - 1 >= 0 ? dp[m - no_add - 1][L - cnt_premax - 2] : 0);
			nowans -= (cnt_premax <= R - 1 && m - ok - 1 >= 0 ? dp[m - ok - 1][R - cnt_premax - 1] : 0);
			nowans += (cnt_premax <= L - 2 && m - ok - 1 >= 0 ? dp[m - ok - 1][L - cnt_premax - 2] : 0);
			ans += nowans * fac[m - 1];
		}
		t.update(p[i], -1);
		if (p[i] > maxn) {
			maxn = p[i];
			cnt_premax++;
			if (cnt_premax > R) break;
		}
	}
	if (cnt_premax >= L && cnt_premax <= R) ans++;
	return ans;
}
signed main() {
	dp[0][0] = 1;
	int n;
	bool can0 = 0;
	cin >> n >> L >> R;
	for (int i = 1; i <= n; i++) {
		for (int j = 0; j <= 60 && j < i; j++) {
			dp[i][j] += (ull)dp[i - 1][j] * (i - 1) % mod;
			dp[i][j + 1] += dp[i - 1][j];
			if (dp[i][j] >= mod) dp[i][j] -= mod;
		}
	}
	for (int i = 0; i <= n; i++) {
		for (int j = 0; j <= 60; j++) {
			dp[i][j] = inv[i] * dp[i][j];
		}
	}
	for (int i = 0; i <= n; i++) {
		for (int j = 1; j <= 60; j++) {
			dp[i][j] += dp[i][j - 1];
			if (dp[i][j] >= mod) dp[i][j] -= mod;
		}
	}
	for (int i = 1; i <= n; i++) {
		for (int j = 0; j <= 60; j++) {
			dp[i][j] += dp[i - 1][j];
			if (dp[i][j] >= mod) dp[i][j] -= mod;
		}
	}
	::n = n - 1;
	if (L == 0) {
		can0 = 1;
		L = 1;
	}
	for (int i = 0; i <= 60; i++) {
		if ((1ll << i) >= L) {
			L = i;
			break;
		}
	}
	for (int i = 60; i >= -1; i--) {
		if (i == -1 || (1ll << i) <= R) {
			R = i;
			break;
		}
	}
	mint ansl = 0, ansr = 0;
	for (int i = 1; i <= n; i++) {
		cin >> p[i];
	}
	for (int i = 1; i < n; i++) {
		if (p[i] != i) {
			prev_permutation(p + 1, p + n + 1);
			if (can0) ansl += solve0();
			if (p[n] != n) {
				for (int i = 1; i < n; i++) {
					if (p[i] == n) {
						swap(p[i], p[n]);
						sort(p + i, p + n, greater<int>());
					}
				}
			}
			ansl += solve();
			break;
		}
	}
	for (int i = 1; i <= n; i++) {
		cin >> p[i];
	}
	if (can0) ansr += solve0();
	if (p[n] != n) {
		for (int i = 1; i < n; i++) {
			if (p[i] == n) {
				swap(p[i], p[n]);
				sort(p + i, p + n, greater<int>());
			}
		}
	}
	ansr += solve();
	cout << ansr - ansl << endl;
	return 0;
}
```
:::
