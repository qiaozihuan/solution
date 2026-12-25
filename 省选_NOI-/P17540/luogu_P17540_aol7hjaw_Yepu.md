# P17540 发迹 题解

## 前言

本题解使用 Deepseek 辅助扩充、润色，思路及代码来自赛时代码（和注释）。

:::info[比赛经过]
前两题很快过掉了，后两题没思路然后去吃饭。

可能因为饭菜太难吃，边吃边想吃出了尤里卡回来写 T3（本题）。

然后在写半天调试半天，第三个样例一直没过，提交上去每个捆绑测试都有 WA，于是开始摸鱼写题解 + 优化代码。直到最后想起那个说明发现漏判 `c = 1` 的情况了。然后 TLE 68pts。

TLE 后很快想到优化，打上去仍然 WA 一个点，没调出来然后比赛结束了，喜提 88pts。

赛后发现是一处溢出没注意到…

总结发现我还是太菜了，一道题 4 小时没写出来。
:::

## 题目大意

给定 $k$ 种元素，第 $i$ 种元素出现 $c_i$ 次，总长度 $n=\sum c_i$。
定义一个重排的权值为：最长的满足 $L\ne 1$ 且 $\forall i\in[0,R-L],a_{i+1}=a_{i+L}$ 的子区间 $[L,R]$ 的长度。

特别地，若不存在这样的子区间，权值为 $0$。

求所有重排中，权值最小的重排数量，对 $998244353$ 取模。

## 思路

### 权值的人话翻译

条件 $a_{i+1}=a_{i+L}$ 实际上是在说：从位置 $L$ 开始的子串与从位置 $1$ 开始的子串逐位相等。

因此，权值就是一个重排的所有前缀中，最长“非自身共同前后缀”的长度，再取最大值。

这正是 KMP 算法中失配指针的最大值。

### 观察得到

最小权值只可能是 $0$、$1$ 或 $n-1$。

- **若存在某个类型只出现 $1$ 次**，则最小权值为 $0$。

  证明：把这个唯一元素放在序列首位，那么后面不会出现这个元素，因此不存在长度 $\ge 1$ 的共同前后缀，权值为 $0$。

- **若只有一种类型**（即 $k=1$），则最小权值为 $n-1$。

  此时整个序列全部相同，前缀 $[1,n-1]$ 与后缀 $[2,n]$ 完全匹配，权值为 $n-1$，且方案唯一。


- **否则**，所有类型出现次数都 $\ge 2$，此时最小权值为 $1$。

  下界：因为每个元素都至少出现两次，所以第一个元素必然在后面出现，至少存在长度为 $1$ 的共同前后缀。

  构造：$a, b, b, b \cdots b, a, a, a \cdots a, c, d \cdots$（后面排列任意），显然其权值为 1。

## 分类计数

先给出多重集排列公式，后面会多次出现：

$$
\frac{n!}{\prod_{i=1}^k c_i!} = n! \cdot \prod_{i=1}^k \text{invfact}(c_i)
$$

右式第二项可以预处理出来，便于重复使用：

令 $invfacts = \prod_{i=1}^k \text{invfact}(c_i)$。

### 1. $k=1$

答案显然为 $1$。

### 2. 存在 $c_i=1$

设出现次数为 $1$ 的类型个数为 $\text{cnt}_1$。

要使权值为 $0$，必须把某个出现一次的元素放在首位。

选择哪个类型有 $\text{cnt}_1$ 种。

剩余 $n-1$ 个元素任意排列，多重集排列数为：

$$
\frac{(n-1)!}{\prod_{i=1}^k c_i!}
$$

（$1!$ 对贡献没有影响，可以忽略。）

所以答案为：

$$
\text{cnt}_1 \cdot (n-1)! \cdot invfacts \pmod{998244353}
$$

### 3. 所有 $c_i\ge 2$

此时最小权值为 $1$。我们枚举序列的前两个元素类型 $a, b$。

#### 情况 A：$a = b$

要求 $c_a \ge 2$。

序列开头为 $a\,a$。为了不让最长共同前后缀超过 $1$，后面不能再出现连续的 $a$。

设其他元素的个数为 $m = n - c_{a}$。

将所有其他元素排成一列，它们之间形成 $m+1$ 个空隙。

由于开头已经有两个 $a$，剩下的 $c_a - 2$ 个 $a$ 必须插入到其他元素之间的空隙中，且每个空隙最多插入一个 $a$，并且第一个空隙（最前面）不能插入。

因此可选的空隙有 $m$ 个，从中选 $c_a - 2$ 个位置放入 $a$。

方案数：

$$
\binom{m}{c_{a}-2}
$$

其他元素的多重集排列数为：

$$
\frac{m!}{\prod_{i\ne a} c_i!}
$$

所以对于固定的 $a$，贡献为：

$$
\binom{n-c_{a}}{c_{a}-2} \cdot (n-c_{a})! \cdot invfacts \cdot c_a!
$$

#### 情况 B：$a\ne b$

设其他元素个数 $m = n - c_{a} - c_{b}$。

将所有其他元素排成一列，形成 $m + 1$ 个空隙（包括最前和最后）。

剩余的 $c_{a}-1$ 个 $a$ 和 $c_{b}-1$ 个 $b$ 需要分配到这些空隙中。

在每个空隙内部，为了不产生更长的共同前后缀，排列顺序唯一：先放所有 $b$，再放所有 $a$（即形如 $b\,b\cdots b\,a\,a\cdots a$）。

因此，分配 $a$ 的方案数为：将 $c_{a}-1$ 个相同球放入 $m+1$ 个不同盒子，允许空盒，方案数：

$$
\binom{(c_{a}-1)+m}{m}
$$

同理，分配 $b$ 的方案数为：

$$
\binom{(c_{b}-1)+m}{m}
$$

其他元素的多重集排列数为：

$$
\frac{m!}{\prod_{i\ne a,b} c_i!}
$$

由于 $(a,b)$ 是有序的，若我们枚举的是无序对，需要乘以 $2$。
所以对于固定的有序对 $(a,b)$，贡献为：

$$
\binom{(c_{a}-1)+m}{m} \binom{(c_{b}-1)+m}{m} \cdot m! \cdot invfacts \cdot c_a! \cdot c_b!
$$

## 优化

直接枚举所有 $(a,b)$ 对是 $O(k^2)$，无法通过 $k\le 2\times 10^5$。

注意到组合数只依赖于 $c_{a}$ 和 $c_{b}$ 的具体数值和全局量（$n, invfacts$），而与具体是哪个类型无关。

因此我们可以按不同的 $c$ 值分组，统计每个值出现的次数。

设不同 $c$ 值的个数为 $d$，则有经典结论 $d=O(\sqrt{n})$（因为 $\sum c_i = n$，不同正整数之和最小为 $1+2+\cdots+d = O(d^2)$）。

于是我们只需要枚举不同的 $c$ 值对，复杂度降为 $O(d^2)$，总复杂度 $O(T(k + d^2)) = O(Tn)$，可以轻松通过。

## 实现要点

1. 预处理阶乘和阶乘逆元，最大需要到 $n_{\max}=10^7$，数组开到 $10^7+9$。
2. 计算多重集排列时，统一使用逆元相乘。
3. **注意溢出**：乘法的各个时候，都有可能会溢出，注意转 `long long` 然后取模，否则会 WA。
4. 对于 $a = b$ 的情况，在枚举不同 $c$ 值时，若该 $c$ 值对应的类型个数为 `cnt`，则贡献需要乘以 $cnt$。
5. 对于 $a \neq b$ 的情况，对于相同的 $c$ 值，贡献乘以 $\binom{cnt}{2}$，若 $c$ 值不同，则乘以 $cnt1 * cnt2$。

具体实现可参考优化后的代码。

## 代码

代码用了组合数模板，所以有些屎长，勿介意。

:::info[优化前代码]
```cpp
#include <iostream>
#include <algorithm>
#include <cstdint>
#include <vector>

#define repm(i, begin, end) for (indice i = (begin); i < indice(end); i += 1)
#define repi(i, begin, end) for (indice i = (begin); i <= indice(end); i += 1)
#define rep(i, n) repm(i, 0, n)
#define rep1(i, n) repi(i, 1, n)

#define all(vec) (vec).begin(), (vec).end()

using namespace std;

using lld = int64_t;
using llu = uint64_t;
using indice = int32_t;

using IdxVec = vector<indice>;
using BoolVec = vector<uint8_t>;
using ConStr = const char*;

template<typename T>
using CR = const T&;

template<typename... Args>
void rprint(ostream& os, CR<Args>... arg) {
	int _[] { (os << arg << ' ', 0)... };
	os << '\n';
}

template<typename... Args>
void print(CR<Args>... arg) {
	rprint(cout, arg...);
}

//#undef MDEBUG

#ifdef MDEBUG
template<typename... Args>
void debug(CR<Args>... arg) {
	rprint(cerr, arg...);
}

[[noreturn]] inline void mfail(ConStr expr, indice line, ConStr func) {
	debug("Assertion failed:", expr);
	debug("   at [file]:", line, "in", func);
	abort();
}

#define MASSERT(cond) \
    do { if (!(cond)) mfail(#cond, __LINE__, __func__); } while (0)

#else
#define debug(...) ((void)0)
#define MASSERT(cond) ((void)0)
#endif

constexpr lld MOD = 998244353;

lld qpow(lld base, lld exp, lld mod) {
	lld res = 1;
	
	while (exp != 0) {
		if (exp & 1) {
			res = (res * base) % mod;
		}
		
		base = (base * base) % mod;
		exp >>= 1;
	}
	
	return res;
}

struct Combinatorics {
	vector<lld> fac, ifac, inv;
	
	Combinatorics(indice n) : fac(n), ifac(n), inv(n) {
		init(n);
	}
	
	void init(indice n) {
		fac[0] = 1;
		
		// 阶乘
		repm(i, 1, n) {
			fac[i] = fac[i - 1] * i % MOD;
		}
		
		// 阶乘逆元
		ifac[n - 1] = qpow(fac[n - 1], MOD - 2, MOD);
		
		for (int i = n - 1; i > 0; i -= 1) {
			ifac[i - 1] = ifac[i] * i % MOD;
		}
		
		// 单个数的逆元：inv[i] = ifac[i] * fac[i - 1]
		repm(i, 1, n) {
			inv[i] = ifac[i] * fac[i - 1] % MOD;
		}
	}
	
	// 排列数 P(n, k)
	lld P(indice n, indice k) const {
		// 异常
		if (n < 0 || k < 0 || n >= (int)fac.size())
			return 0;
		
		if (n < k) 
			return 0;
		
		return fac[n] * ifac[n - k] % MOD;
	}
	
	// 组合数 C(n, k)
	lld C(indice n, indice k) const {
		// 异常
		if (n < 0 || k < 0 || n >= (int)fac.size())
			return 0;
		
		if (n < k) 
			return 0;
		
		return P(n, k) * ifac[k] % MOD;
	}
	
	lld factorial(indice n) const { return fac[n]; }
	lld inv_factorial(indice n) const { return ifac[n]; }
	lld inverse(indice n) const { return inv[n]; }
};

const Combinatorics C(1e7);

void TCase() {
	indice k;
	cin >> k;
	
	vector<indice> c(k);
	indice n = 0;
	
	lld invfacts = 1;
	indice cnt1 = 0;
	
	rep(i, k) {
		cin >> c[i];
		
		if (c[i] == 1)
			cnt1 += 1;
		
		n += c[i];
		
		invfacts *= C.inv_factorial(c[i]);
		invfacts %= MOD;
	}
	
	if (k == 1) {
		print(1);
		return;
	}
	
	if (cnt1 != 0) {
		lld mfact = C.factorial(n - 1);
		
		lld res = mfact * invfacts % MOD;
		
		res = res * cnt1 % MOD;
		
		print(res);
		return;
	}
	
	lld ans = 0;
	
	auto add_ans = [&](lld add) {
		ans += add;
		
		if (ans >= MOD)
			ans -= MOD;
		
		return;
	};
	
	rep(i, k) {
		{
			debug("-------calc double", c[i]);
			
			// other
			indice m = n - c[i];
			
			lld res = C.C(m, c[i] - 2);
			debug("res", res);
			
			lld mfact = C.factorial(m);
			debug("fact", mfact);
			
			lld invr = invfacts * C.factorial(c[i]) % MOD;
			debug("invr", invr);
			
			lld otherp = mfact * invr % MOD;
			debug("otherp", otherp);
			
			res = res * otherp % MOD;
			debug("double res", res);
			
			add_ans(res);
		}
		
		rep(j, i) {
			debug("--------calc pair", c[j], c[i]);
			
			// other
			indice m = n - c[i] - c[j];
			
			lld res = C.C((c[i] - 1) + m, m) * C.C((c[j] - 1) + m, m) % MOD;
			
			lld mfact = C.factorial(m);
			debug("fact", mfact);
			
			lld invr = invfacts;
			
			invr = invr * C.factorial(c[i]) % MOD;
			invr = invr * C.factorial(c[j]) % MOD;
			
			debug("invr", invr);
			
			lld otherp = mfact * invr % MOD;
			debug("otherp", otherp);
			
			res = res * otherp % MOD;
			
			res *= 2;
			
			if (res >= MOD)
				res -= MOD;
			
			debug("pair res", res);
			add_ans(res);
		}
	}
	
	print(ans);
	return;
}

int main() {
	ios::sync_with_stdio(false);
	cin.tie(nullptr);
	
	indice T;
	cin >> T;
	
	rep(i, T) TCase();
	
	return 0;
}
```
:::

:::info[优化后代码]
```cpp
#include <iostream>
#include <algorithm>
#include <cstdint>
#include <vector>
#include <unordered_map>

#define repm(i, begin, end) for (indice i = (begin); i < indice(end); i += 1)
#define repi(i, begin, end) for (indice i = (begin); i <= indice(end); i += 1)
#define rep(i, n) repm(i, 0, n)
#define rep1(i, n) repi(i, 1, n)

#define all(vec) (vec).begin(), (vec).end()

using namespace std;

using lld = int64_t;
using llu = uint64_t;
using indice = int32_t;

using IdxVec = vector<indice>;
using BoolVec = vector<uint8_t>;
using ConStr = const char*;

template<typename T>
using CR = const T&;

template<typename... Args>
void rprint(ostream& os, CR<Args>... arg) {
	int _[] { (os << arg << ' ', 0)... };
	os << '\n';
}

template<typename... Args>
void print(CR<Args>... arg) {
	rprint(cout, arg...);
}

//#undef MDEBUG

#ifdef MDEBUG
template<typename... Args>
void debug(CR<Args>... arg) {
	rprint(cerr, arg...);
}

[[noreturn]] inline void mfail(ConStr expr, indice line, ConStr func) {
	debug("Assertion failed:", expr);
	debug("   at [file]:", line, "in", func);
	abort();
}

#define MASSERT(cond) \
    do { if (!(cond)) mfail(#cond, __LINE__, __func__); } while (0)

#else
#define debug(...) ((void)0)
#define MASSERT(cond) ((void)0)
#endif

constexpr lld MOD = 998244353;

lld qpow(lld base, lld exp, lld mod) {
	lld res = 1;
	
	while (exp != 0) {
		if (exp & 1) {
			res = (res * base) % mod;
		}
		
		base = (base * base) % mod;
		exp >>= 1;
	}
	
	return res;
}

struct Combinatorics {
	vector<lld> fac, ifac, inv;
	
	Combinatorics(indice n) : fac(n), ifac(n), inv(n) {
		init(n);
	}
	
	void init(indice n) {
		fac[0] = 1;
		
		// 阶乘
		repm(i, 1, n) {
			fac[i] = fac[i - 1] * i % MOD;
		}
		
		// 阶乘逆元
		ifac[n - 1] = qpow(fac[n - 1], MOD - 2, MOD);
		
		for (int i = n - 1; i > 0; i -= 1) {
			ifac[i - 1] = ifac[i] * i % MOD;
		}
		
		// 单个数的逆元：inv[i] = ifac[i] * fac[i - 1]
		repm(i, 1, n) {
			inv[i] = ifac[i] * fac[i - 1] % MOD;
		}
	}
	
	// 排列数 P(n, k)
	lld P(indice n, indice k) const {
		// 异常
		if (n < 0 || k < 0 || n >= (int)fac.size())
			return 0;
		
		if (n < k) 
			return 0;
		
		return fac[n] * ifac[n - k] % MOD;
	}
	
	// 组合数 C(n, k)
	lld C(indice n, indice k) const {
		// 异常
		if (n < 0 || k < 0 || n >= (int)fac.size())
			return 0;
		
		if (n < k) 
			return 0;
		
		return P(n, k) * ifac[k] % MOD;
	}
	
	lld factorial(indice n) const { return fac[n]; }
	lld inv_factorial(indice n) const { return ifac[n]; }
	lld inverse(indice n) const { return inv[n]; }
};

const Combinatorics C(1e7+9);

void TCase() {
	indice k;
	cin >> k;
	
	vector<indice> c(k);
	indice n = 0;
	
	lld invfacts = 1;
	indice cnt1 = 0;
	
	rep(i, k) {
		cin >> c[i];
		
		if (c[i] == 1)
			cnt1 += 1;
		
		n += c[i];
		
		invfacts *= C.inv_factorial(c[i]);
		invfacts %= MOD;
	}
	
	if (k == 1) {
		print(1);
		return;
	}
	
	if (cnt1 != 0) {
		lld mfact = C.factorial(n - 1);
		
		lld res = mfact * invfacts % MOD;
		
		res = res * cnt1 % MOD;
		
		print(res);
		return;
	}
	
	lld ans = 0;
	
	auto add_ans = [&](lld add, indice cnt) {
		debug("add", add, cnt);
		add = add * cnt % MOD;
		
		ans += add;
		
		if (ans >= MOD)
			ans -= MOD;
		
		return;
	};
	
	unordered_map<indice, indice> cntc;
	rep(i, k) cntc[c[i]] += 1;
	
	sort(all(c));
	
	c.erase(unique(all(c)), c.end());
	
	rep(i, c.size()) {
		debug(c[i], cntc[c[i]]);
		
		{
			debug("-------calc double", c[i]);
			
			// other
			indice m = n - c[i];
			
			lld res = C.C(m, c[i] - 2);
			debug("res", res);
			
			lld mfact = C.factorial(m);
			debug("fact", mfact);
			
			lld invr = invfacts * C.factorial(c[i]) % MOD;
			debug("invr", invr);
			
			lld otherp = mfact * invr % MOD;
			debug("otherp", otherp);
			
			res = res * otherp % MOD;
			debug("double res", res);
			
			add_ans(res, cntc[c[i]]);
		}
		
		repi(j, 0, i) {
			debug("--------calc pair", c[j], c[i]);
			
			// other
			indice m = n - c[i] - c[j];
			
			lld res = C.C((c[i] - 1) + m, m) * C.C((c[j] - 1) + m, m) % MOD;
			
			lld mfact = C.factorial(m);
			debug("fact", mfact);
			
			lld invr = invfacts;
			
			invr = invr * C.factorial(c[i]) % MOD;
			invr = invr * C.factorial(c[j]) % MOD;
			
			debug("invr", invr);
			
			lld otherp = mfact * invr % MOD;
			debug("otherp", otherp);
			
			res = res * otherp % MOD;
			
			res *= 2;
			
			if (res >= MOD)
				res -= MOD;
			
			indice c1 = cntc[c[j]], c2 = cntc[c[i]];
			
			debug("pair res", res, c1, c2);
			
			// 离谱，这里可能会整数溢出，没考虑到
			if (i == j)
				add_ans(res, ((lld)c1 * (c2 - 1) / 2) % MOD);
			else
				add_ans(res, ((lld)c1 * c2) % MOD);
		}
	}
	
	print(ans);
	return;
}

int main() {
	ios::sync_with_stdio(false);
	cin.tie(nullptr);
	
	indice T;
	cin >> T;
	
	rep(i, T) TCase();
	
	return 0;
}
```
:::

## End

感谢阅读，希望对你有所帮助。

再次注明：本题解使用 Deepseek 辅助扩充、润色，思路及代码来自赛时代码（和注释）。
