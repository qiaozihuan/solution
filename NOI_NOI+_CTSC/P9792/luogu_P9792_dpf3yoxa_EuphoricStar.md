将问题这样复述一遍：

> 给定一张由 $n$ 个左部点和 $m$ 个右部点组成的，包含 $k$ 条边的简单二分图。\
> 定义一组匹配为点对 $(l_1, l_2, r)$ 满足 $l_1$ 和 $l_2$ 是左部点，$r$ 是右部点，且 $l_1$ 和 $l_2$ 均与 $r$ 有边相连。\
> 求图的最大匹配大小。换句话说，找到尽量多组匹配，满足任意两组匹配不共用顶点。无需输出方案。

如果所有右部点的度数均为 $2$，设右部点连接的两个左部点为 $x, y$，在新图上连边 $(x, y)$，所求即为这个一般图的最大匹配。

对于一般的情况，考虑拆点，将每个右部点拆成两个点 $u, u'$，连边 $(u, u')$，若左部点 $v$ 和右部点 $u$ 在原图上有连边则在新图连边 $(v, u), (v, u')$，答案是这个一般图的最大匹配减去 $m$。

考虑用 [Tutte 矩阵](https://oi-wiki.org/graph/graph-matching/general-match/#%E5%9F%BA%E4%BA%8E%E9%AB%98%E6%96%AF%E6%B6%88%E5%85%83%E7%9A%84%E4%B8%80%E8%88%AC%E5%9B%BE%E5%8C%B9%E9%85%8D%E7%AE%97%E6%B3%95) 求出一般图最大匹配，即构造一个 $|V| \times |V|$ 的矩阵，若 $u, v$（$u < v$）有连边则令 $a_{u, v}$ 为随机权值，$a_{v, u} = -a_{u, v}$，答案是 $\frac{\operatorname{rank}(a)}{2}$。时间复杂度 $O((n + m)^3)$，但是还能做到更好。

考虑把左部点编号 $1 \sim n$，右部点拆的两个点分别编号 $n + 1 \sim n + m$ 和 $n + m + 1 \sim n + 2m$。那么可以看出我们的矩阵长这样：

$$
M = \begin{bmatrix}
0 & A \\ -A^T & B
\end{bmatrix}
$$

其中 $A$ 为 $n \times 2m$ 矩阵，$B$ 为 $2m \times 2m$ 矩阵且满足 $B_{i, i + m} = -B_{i + m, i} = w_i$，其他位置为 $0$。

显然 $B$ 是可逆的，那么我们可以消元成这样：

$$
M = \begin{bmatrix}
0 - AB^{-1}(-A^T) & 0 \\ B^{-1}A^T & I
\end{bmatrix}
$$

所以有如下结论：
$$
\operatorname{rank}(M) = \operatorname{rank}(B) + \operatorname{rank}(0 - AB^{-1}(-A^T)) = 2m + \operatorname{rank}(AB^{-1}A^T)
$$

于是问题变成求 $\operatorname{rank}(AB^{-1}A^T)$。设 $C = AB^{-1}A^T$，那么 $C_{i, j} = \sum\limits_{k = 1}^m \dfrac{A_{i, k + m} A_{j, k} - A_{i, k} A_{j, k + m}}{w_k}$。因为都是随机变量，所以除 $w_k$ 没有意义，可以直接去掉，变成 $C_{i, j} = \sum\limits_{k = 1}^m A_{i, k + m} A_{j, k} - A_{i, k} A_{j, k + m}$。

直接计算 $C_{i, j}$ 就是 $O(nk)$ 的复杂度（因为 $A$ 矩阵有值的位置数量是 $O(k)$ 的）。所以总时间复杂度 $O(nk + n^3)$。

:::info[代码]
```cpp
#include <bits/stdc++.h>
#define pb emplace_back
#define fst first
#define scd second
#define mkp make_pair
#define mems(a, x) memset((a), (x), sizeof(a))

using namespace std;
using ll = long long;
using ull = unsigned long long;
using db = double;
using ldb = long double;
using pii = pair<int, int>;
using pll = pair<ll, ll>;

namespace IO {
	const int maxn = 1 << 20;
	
	char ibuf[maxn], *iS, *iT, obuf[maxn], *oS = obuf;

	inline char gc() {
		return (iS == iT ? iT = (iS = ibuf) + fread(ibuf, 1, maxn, stdin), (iS == iT ? EOF : *iS++) : *iS++);
	}

	template<typename T = int>
	inline T read() {
		char c = gc();
		T x = 0;
		bool f = 0;
		while (c < '0' || c > '9') {
			f |= (c == '-');
			c = gc();
		}
		while (c >= '0' && c <= '9') {
			x = (x << 1) + (x << 3) + (c ^ 48);
			c = gc();
		}
		return f ? ~(x - 1) : x;
	}
	
	inline int reads(char *s) {
		char c = gc();
		int len = 0;
		while (isspace(c)) {
			c = gc();
		}
		while (!isspace(c) && c != EOF) {
			s[len++] = c;
			c = gc();
		}
		s[len] = '\0';
		return len;
	}
	
	inline string reads() {
		char c = gc();
		string s;
		while (isspace(c)) {
			c = gc();
		}
		while (!isspace(c) && c != EOF) {
			s += c;
			c = gc();
		}
		return s;
	}

	inline void flush() {
		fwrite(obuf, 1, oS - obuf, stdout);
		oS = obuf;
	}
	
	struct Flusher {
		~Flusher() {
			flush();
		}
	} AutoFlush;

	inline void pc(char ch) {
		if (oS == obuf + maxn) {
			flush();
		}
		*oS++ = ch;
	}
	
	inline void write(char *s) {
		for (int i = 0; s[i]; ++i) {
			pc(s[i]);
		}
	}
	
	inline void write(const char *s) {
		for (int i = 0; s[i]; ++i) {
			pc(s[i]);
		}
	}

	template<typename T>
	inline void write(T x) {
		static char stk[64], *tp = stk;
		if (x < 0) {
			x = ~(x - 1);
			pc('-');
		}
		do {
			*tp++ = x % 10;
			x /= 10;
		} while (x);
		while (tp != stk) {
			pc((*--tp) | 48);
		}
	}
	
	template<typename T>
	inline void writesp(T x) {
		write(x);
		pc(' ');
	}
	
	template<typename T>
	inline void writeln(T x) {
		write(x);
		pc('\n');
	}
}

using IO::read;
using IO::reads;
using IO::write;
using IO::pc;
using IO::writesp;
using IO::writeln;

const int maxn = 510;
const int maxm = 100100;
const int mod = 1000000007;

inline void fix(int &x) {
	x += ((x >> 31) & mod);
}

inline int qpow(int b, int p) {
	int res = 1;
	while (p) {
		if (p & 1) {
			res = 1ULL * res * b % mod;
		}
		b = 1ULL * b * b % mod;
		p >>= 1;
	}
	return res;
}

int n, m, K, a[maxn][maxn], b[maxn], c[maxn];
char s[maxn];
mt19937 rnd(chrono::steady_clock::now().time_since_epoch().count());

inline int myrank(int a[maxn][maxn]) {
	int p = 0;
	for (int i = 1; i <= n; ++i) {
		for (int j = i; j <= n; ++j) {
			if (a[j][i]) {
				swap(a[i], a[j]);
				break;
			}
		}
		if (!a[i][i]) {
			continue;
		}
		++p;
		int x = qpow(a[i][i], mod - 2);
		for (int j = i; j <= n; ++j) {
			a[i][j] = 1ULL * a[i][j] * x % mod;
		}
		for (int j = 1; j <= n; ++j) {
			if (i == j) {
				continue;
			}
			for (int k = i + 1; k <= n; ++k) {
				fix(a[j][k] -= 1ULL * a[j][i] * a[i][k] % mod);
			}
		}
	}
	return p;
}

void solve() {
	m = read();
	n = read();
	for (int i = 1; i <= n; ++i) {
		for (int j = 1; j <= n; ++j) {
			a[i][j] = 0;
		}
	}
	for (int i = 1; i <= m; ++i) {
		reads(s + 1);
		for (int j = 1; j <= n; ++j) {
			if (s[j] == '1') {
				b[j] = rnd() % (mod - 1) + 1;
				c[j] = rnd() % (mod - 1) + 1;
			}
		}
		for (int j = 1; j <= n; ++j) {
			if (s[j] == '0') {
				continue;
			}
			for (int k = 1; k <= n; ++k) {
				if (s[k] == '0') {
					continue;
				}
				fix(a[j][k] += 1ULL * c[j] * b[k] % mod - mod);
				fix(a[j][k] -= 1ULL * b[j] * c[k] % mod);
			}
		}
	}
	printf("%d\n", myrank(a) >> 1);
}

int main() {
	int T = read();
	while (T--) {
		solve();
	}
	return 0;
}
```
:::info
