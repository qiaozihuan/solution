题目链接：[$\texttt{Link}$](https://www.luogu.com.cn/problem/P10855)

比赛当天去数竞了没打，赛后写了 Trie 做法，个人认为和现有题解相比对位运算技巧的要求更低。

## $\textbf{Solution}$

首先答案为

$$\sum_{i=1}^n\sum_{j=1}^i\gcd(i,i\oplus j)^k$$

莫反部分比较简单，可以参考其他莫反的题解。推一下式子得到的结果是：

$$\sum_{T=1}^n\sum_{d|T}d^k\mu(T/d)\sum_{T|i,1\le i\le n}\sum_{j=i}^n[T\mid (i\oplus j)]$$

记

$$f(T)=\sum_{d|T}d^k\mu(T/d)\\g(T)=\sum_{T|i,1\le i\le n}\sum_{j=i}^n[T\mid (i\oplus j)]$$

则答案即为 $\sum_{T=1}^nf(T)g(T)$。

$f(T)$ 是容易的。线筛 $\mu$ 可以做到 $\mathcal O(\log n\log k)$，线筛自然数幂可以去掉 $\log k$。实际表现没有区别。

问题在于如何计算 $g(T)$。暴力算 $g(T)$ 只有暴力分，[Submission](https://www.luogu.com.cn/record/171885857)。

交换求和符号的条件和贡献（以下推导省略第一个 $\sum$ 的条件）：

$$\begin{aligned}g(T)&=\sum_{i}\sum_{T\mid (i\oplus j)}[i\le j\le n]\\&=\sum_{i}\sum_{k\ge 0}[i\le i\oplus kT\le n]\end{aligned}$$

暴力求这个式子可以拿比暴力高一点的分，[Submission](https://www.luogu.com.cn/record/171887876)。

枚举 $i$。把后面那个 $\sum$ 差分掉，写成普遍形式：给定 $T$、常数 $x$ 和上界 $y$，求 $\sum_{k\ge 0}[kT\oplus x\le y]$。

如果你对位运算技巧比较熟练，到这里就可以直接算了。对于位运算苦手的我来说，直接计算有点困难。

考虑对每个 $T$ 建一棵 Trie，因为 $kT$ 实质上是两个 $\le n$ 的正整数的异或和，所以要插入 $[0,2^{18}-1]$ 内的所有 $kT$。建 Trie 总时间复杂度 $\mathcal O(n\log^2 n)$。

则所求即为 Trie 内异或上 $x$ 后 $<y+1$ 的数的个数，可以 $\mathcal O(\log n)$ 直接算，具体实现参考代码。于是计算 $g(T)$ 的复杂度降至 $\mathcal O(\log^2n)$。

总时间复杂度 $\mathcal O(n\log^2n)$，可以通过本题。预处理比较慢，喜提最优解倒数，[Submission](https://www.luogu.com.cn/record/171917519)。

## $\textbf{AC Code}$

```cpp
#include <bits/stdc++.h>
#define gc() (iS == iT && (iT = (iS = buf) + fread(buf, 1, 1 << 20, stdin), iS == iT) ? EOF : *iS++)
char buf[1 << 20], *iS = buf, *iT = buf;
template <typename _Tp> inline void read(_Tp& x) {
	x = 0; char c = gc(); bool f = 0;
	for(; !std::isdigit(c); c = gc()) f |= c == '-';
	for(; std::isdigit(c); c = gc()) x = (x << 1) + (x << 3) + (c ^ 48);
	f ? x = ~x + 1 : 1;
}
template <> inline void read(std::string& x) {
	x.clear(); char c = gc();
	for(; !std::isgraph(c); c = gc());
	for(; std::isgraph(c); c = gc()) x += c;
}
template <typename _Tp, typename ...Args> 
inline void read(_Tp& x, Args& ...args) {
	read(x), read(args...);
}
typedef long long i64;
constexpr int mod = 1e9 + 7;
constexpr int N = 2e5 + 5;
constexpr int M = 36103793 + 5;
inline void inc(int& x, int y) { (x += y) >= mod && (x -= mod); }
inline void dec(int& x, int y) { (x += mod - y) >= mod && (x -= mod); }
inline int add(int x, int y) { inc(x, y); return x; }
inline int sub(int x, int y) { dec(x, y); return x; }
inline int qpow(int a, int b) { int res = 1; for(; b; b >>= 1, a = 1ll * a * a % mod) if(b & 1) res = 1ll * res * a % mod; return res; }
int T, n, k, mu[N], pr[N], pw[N];
std::bitset<N> isp;
std::vector<int> fac[N];

inline void sieve(int n) {
	isp.set();
	isp[0] = isp[1] = 0, mu[1] = 1;
	for(int i = 2; i <= n; i++) {
		if(isp[i]) pr[++*pr] = i, mu[i] = mod - 1;
		for(int j = 1; j <= *pr && 1ll * i * pr[j] <= n; j++) {
			isp[i * pr[j]] = 0;
			if(i % pr[j] == 0) {
				mu[i * pr[j]] = 0;
				break;
			} else mu[i * pr[j]] = mod - mu[i];
		}
	}
	for(int i = 1; i <= n; i++) {
		for(int j = i; j <= n; j += i) {
			fac[j].emplace_back(i);
		}
	}
}

inline void getpow(int n, int k) {
	isp.set();
	*pr = isp[0] = isp[1] = 0;
	pw[1] = 1;
	for(int i = 2; i <= n; i++) {
		if(isp[i]) pw[i] = qpow(i, k);
		for(int j = 1; j <= *pr && 1ll * i * pr[j] <= n; j++) {
			isp[i * pr[j]] = 0;
			pw[i * pr[j]] = 1ll * pw[i] * pw[pr[j]] % mod;
			if(i % pr[j] == 0) break;
		}
	}
}

int totT, son[M][2], siz[M];
struct Trie {
	int rt;
	inline void insert(int x) {
		int p = rt;
		siz[p]++;
		for(int i = 17; ~i; i--) {
			int c = x >> i & 1;
			if(!son[p][c]) son[p][c] = ++totT;
			siz[p = son[p][c]]++;
		}		
	}
	inline int query(int x, int y) {
		y++;
		int p = rt, res = 0;
		for(int i = 17; ~i; i--) {
			int c = x >> i & 1;
			if(y >> i & 1) {
				res += siz[son[p][c]];
				p = son[p][c ^ 1];
			} else p = son[p][c];
			if(!p) {
				res += siz[p];
				break;
			}
		}
		return res;
	} // sum [x xor _ <= y]
} tr[N];

inline void build(int n) {
	for(int i = 1; i <= n; i++) tr[i].rt = ++totT;
	for(int i = 1; i <= n; i++) {
		for(int j = 0; j < (1 << 18); j += i) {
			tr[i].insert(j);
		}
	}
}

inline void solve() {
	int ans = 0;
	read(n, k), getpow(n, k);
	for(int T = 1; T <= n; T++) {
		int fT = 0, gT = 0;
		for(auto& d : fac[T]) inc(fT, 1ll * pw[d] * mu[T / d] % mod);
		for(int i = T; i <= n; i += T) {
			inc(gT, tr[T].query(i, n));
			dec(gT, tr[T].query(i, i - 1));
		}
		inc(ans, 1ll * fT * gT % mod);
	}
	printf("%d\n", ans);
}

signed main() {
	sieve(N - 5), build(N - 5);
	for(read(T); T--; ) solve();	
	return 0;
}
```
