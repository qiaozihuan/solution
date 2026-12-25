# Description
给定序列 $a_{1\sim n}$，维护一个序列 $b_{1\sim n}$，初始时 $b$ 为全 $0$。

$q$ 次操作 $(l_j,r_j,x_j)$，对每个 $l_j\le k\le r_j$，将 $b_{x_j+k-l_j}$ 加上 $a_k$，求最后的 $b$。

# Limitations
$1\le n\le 10^5$

$1\le q\le 10^6$

$0\le a_i\le 1000$

$2\text{s},512\text{MB}$

# Solution
对 $a$ 做序列分块，对于修改，先将两边的散块暴力做掉。

考虑整块操作，对每块 $[L,R]$ 维护序列 $c_i$，对每个修改将 $c_{x_j-l_j+L}$ 加 $1$，那么该块对 $b$ 的贡献是一个卷积形式，FFT 或 NTT 做即可。

懒得算块长了，直接取 $\sqrt n$ 复杂度即为 $O(q\sqrt n+n\sqrt n\log n)$，由于卷积的常数问题，实现时 $B$ 要开大。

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

namespace Fastio {}
using Fastio::qin;
using Fastio::qout;

namespace fft {
	struct complex {
		f8 x, y;
		complex(f8 _x = 0.0, f8 _y = 0.0) : x(_x), y(_y) {}
		complex operator + (const complex& b) const {
			return complex(x + b.x, y + b.y);
		}
		complex operator - (const complex& b) const {
			return complex(x - b.x, y - b.y);
		}
		complex operator * (const complex& b) const {
			return complex(x * b.x - y * b.y, x * b.y + y * b.x);
		}
	};
	
	constexpr double pi = acos(-1.0);
	void fft(vector<complex>& a, int inv, const vector<int>& rev) {
		int n = a.size(), bit = 0;
		while ((1 << bit) < n) bit++;
		for (int i = 0; i < n; i++) if (i < rev[i]) swap(a[i], a[rev[i]]);
		
		for (int mid = 1; mid < n; mid <<= 1) {
			complex wn(cos(pi / mid), inv * sin(pi / mid));
			for (int i = 0; i < n; i += mid * 2) {
				complex w(1, 0);
				for (int j = 0; j < mid; j++, w = w * wn) {
					complex x = a[i + j], y = w * a[i + j + mid];
					a[i + j] = x + y;
					a[i + j + mid] = x - y;
				}
			}
		}
		
		if (inv == -1) for (int i = 0; i < n; i++) a[i].x /= n;
	}
	
	template<class T>
	void convolution(const vector<T>& a, const vector<T>& b, vector<T>& c) {
		int n = a.size(), m = b.size(), len = 1, bit = 0;
		while (len < n + m) len <<= 1, bit++;
		
		vector<int> rev(len);
		for (int i = 0; i < len; i++) rev[i] = (rev[i >> 1] >> 1) | ((i & 1) << (bit - 1));
		
		vector<complex> ta(len), tb(len);
		for (int i = 0; i < n; i++) ta[i] = complex(a[i], 0);
		for (int i = 0; i < m; i++) tb[i] = complex(b[i], 0);
		
		fft(ta, 1, rev), fft(tb, 1, rev);
		for (int i = 0; i < len; i++) ta[i] = ta[i] * tb[i];
		fft(ta, -1, rev);
		
		if (c.empty()) c.resize(n + m - 1);
		for (int i = 0; i < (int)c.size(); i++) c[i] = T(ta[i].x + 0.5);
	}
}
using fft::convolution;

constexpr int B = 2048;
struct query {
	int l, r, x;
	query() {}
	query(int _l, int _r, int _x) : l(_l), r(_r), x(_x) {}
};

signed main() {
	int n; qin >> n;
	vector<int> a(n), b(n);
	for (int i = 0; i < n; i++) qin >> a[i];
	
	int m; qin >> m;
	vector<query> qry(m);
	for (auto & [l, r, x] : qry) {
		qin >> l >> r >> x;
		l--, r--, x--;
	}
	
	vector<int> p, q, r;
	auto modify = [&](int ql, int l, int r, int x) {
		for (int i = l; i <= r; i++) b[x + i - ql] += a[i];
	};
	
	auto solve = [&](int bl, int br) {
		p.assign(br - bl + 1, 0), q.assign(n - br + bl, 0);
		for (int i = bl; i <= br; i++) p[i - bl] = a[i];
		for (auto & [ql, qr, qx] : qry) {
			if (ql <= bl && br <= qr) q[qx - ql + bl]++;
			else modify(ql, max(ql, bl), min(qr, br), qx);
		}
		convolution(p, q, r);
		for (int i = 0; i < n; i++) b[i] += r[i];
	};
	
	const int blocks = (n - 1) / B + 1;
	for (int i = 0; i < blocks; i++) {
		const int bl = i * B, br = min(bl + B, n) - 1;
		solve(bl, br);
	}
	for (int i = 0; i < n; i++) qout << b[i] << '\n';
	
	return 0;
}
```
::::
