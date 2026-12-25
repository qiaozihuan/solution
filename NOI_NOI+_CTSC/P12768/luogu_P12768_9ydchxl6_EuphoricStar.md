建图，若在三项赛事中至少两项选手 $i$ 的名次优于 $j$，则连有向边 $i \to j$，询问就是求 $x$ 能否到达 $y$。

发现这是个竞赛图。竞赛图缩点是一条链，所以我们只用找强连通分量即可。

考虑兰道定理，求出所有点的出度序列 $s_i$，将 $s$ 从小到大排序，那么所有 $\sum\limits_{j = 1}^i s_j = \frac{i(i - 1)}{2}$ 的位置 $i$ 把序列分成若干段，每段是一个强连通分量。

于是问题变成求所有点的出度。做三次二维数点，此时若三项赛事 $i$ 名次都优于 $j$ 那么 $j$ 被多算了 $2$ 遍，有 $-2$ 的贡献，再做一次三维数点即可。

时间复杂度 $O(n \log^2 n)$，不过跑得比大部分 $O(n \log n)$ 快。

:::info[代码]
```cpp
// Problem: P12768 [POI 2018 R3] 三人编程锦标赛 Triinformathlon
// Contest: Luogu
// URL: https://www.luogu.com.cn/problem/P12768
// Memory Limit: 128 MB
// Time Limit: 3500 ms
// 
// Powered by CP Editor (https://cpeditor.org)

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

const int maxn = 500100;

int n, m, a[maxn], b[maxn], c[maxn], ord[maxn], f[maxn], ia[maxn], ib[maxn], ic[maxn];
pii p[maxn];

struct node {
	int x, y, i;
	node(int _x = 0, int _y = 0, int _i = 0) : x(_x), y(_y), i(_i) {}
} d[maxn], e[maxn];

namespace BIT {
	int c[maxn];
	
	inline void init() {
		mems(c, 0);
	}
	
	inline void update(int x, int d) {
		for (int i = x; i; i -= (i & (-i))) {
			c[i] += d;
		}
	}
	
	inline void clear(int x) {
		for (int i = x; i; i -= (i & (-i))) {
			c[i] = 0;
		}
	}
	
	inline int query(int x) {
		int res = 0;
		for (int i = x; i <= n; i += (i & (-i))) {
			res += c[i];
		}
		return res;
	}
}

void cdq(int l, int r) {
	if (l == r) {
		return;
	}
	int mid = (l + r) >> 1;
	cdq(l, mid);
	cdq(mid + 1, r);
	int i = l, j = mid + 1, k = 0;
	while (i <= mid && j <= r) {
		if (d[i].x > d[j].x) {
			BIT::update(d[i].y, 2);
			e[++k] = d[i++];
		} else {
			p[d[j].i].fst -= BIT::query(d[j].y + 1);
			e[++k] = d[j++];
		}
	}
	while (j <= r) {
		p[d[j].i].fst -= BIT::query(d[j].y + 1);
		e[++k] = d[j++];
	}
	for (int p = l; p < i; ++p) {
		BIT::clear(d[p].y);
	}
	while (i <= mid) {
		e[++k] = d[i++];
	}
	for (int i = 1; i <= k; ++i) {
		d[l + i - 1] = e[i];
	}
}

void solve() {
	n = read();
	for (int i = 1; i <= n; ++i) {
		a[i] = read();
		ia[a[i]] = i;
	}
	for (int i = 1; i <= n; ++i) {
		b[i] = read();
		ib[b[i]] = i;
	}
	for (int i = 1; i <= n; ++i) {
		c[i] = read();
		ic[c[i]] = i;
		p[i].scd = i;
	}
	for (int i = n; i; --i) {
		int j = ia[i];
		p[j].fst += BIT::query(b[j] + 1);
		BIT::update(b[j], 1);
	}
	BIT::init();
	for (int i = n; i; --i) {
		int j = ia[i];
		p[j].fst += BIT::query(c[j] + 1);
		BIT::update(c[j], 1);
	}
	BIT::init();
	for (int i = n; i; --i) {
		int j = ib[i];
		p[j].fst += BIT::query(c[j] + 1);
		BIT::update(c[j], 1);
	}
	BIT::init();
	for (int i = 1; i <= n; ++i) {
		d[n - a[i] + 1] = node(b[i], c[i], i);
	}
	cdq(1, n);
	sort(p + 1, p + n + 1, [&](const pii &a, const pii &b) {
		return a.fst < b.fst;
	});
	ll s = 0;
	int lst = 1;
	for (int i = 1; i <= n; ++i) {
		ord[p[i].scd] = i;
		s += p[i].fst;
		if (s == 1LL * i * (i - 1) / 2) {
			for (int j = lst; j <= i; ++j) {
				f[p[j].scd] = i;
			}
			lst = i + 1;
		}
	}
	m = read();
	while (m--) {
		int x = read();
		int y = read();
		writeln(ord[y] <= f[x] ? "TAK" : "NIE");
	}
}

int main() {
	int T = 1;
	// scanf("%d", &T);
	while (T--) {
		solve();
	}
	return 0;
}
```
:::
