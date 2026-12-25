给出一种可能不是正解但跑得很快而且是赛时想到的一个做法。

一开始要理解这个 $p_k$ 代表着什么。贪心的思想，为了把 $p_k$ 卡到上界，一定是把除了 $p_k$ 另一个 $p_l$ 写成 $1-p_k$（因为这样可以一个学科分数差最大的发挥最大的权值）。于是，$p_k = \max_{1 \le i,j,l \le n,a_{i,k}<a_{j,k},a_{j,l}<a_{i,l}}\{\frac{a_{i,l} - a_{j,l}}{a_{j,k} - a_{i,k} + a_{i,l} - a_{j,l}},0\}$。直接做是 $\Theta(n^2m^2)$ 的。

首先注意到 $\Theta(n^2m)$ 的方法。枚举 $i,j$，注意到原来这个式子中 $a_{j,l} - a_{i,l}$ 是越大越好，那么直接枚举出来最大值，再和其他 $k$ 算一次答案即可。

这样可以通过 $n$ 较小的点。那么考虑 $n$ 较大的时候，也就是 $m$ 较小的时候。

给出一个 $\Theta(nm^2\log_{2}m)$ 的方法。注意到把 $\frac{a_{i,l} - a_{j,l}}{a_{j,k} - a_{i,k} + a_{i,l} - a_{j,l}}$ 写成 $\frac{1}{1 - \frac{a_{i,k} - a_{j,k}}{a_{i,l} - a_{j,l}}}$。那么注意到了底下的式子这其实是两个点 $(a_{i,k},a_{j,k})$ 和 $(a_{i,l}, a_{j,l})$ 之间的斜率。算一个斜率的最值，直接对其按 $x$ 坐标排序即可。

结合上述两种做法，直接分类讨论一些即可。没有可以卡时间就过了。

```cpp
#include <bits/stdc++.h>
using namespace std;

struct FastIO
{
    inline FastIO& operator >> (int& x) {
        x = 0; char f = 0, ch = getchar();
        while(ch > '9' || ch < '0') f |= (ch == '-'), ch = getchar();
        while(ch <= '9' && ch >= '0') x = x * 10 + ch - 48, ch = getchar();
        return x = (f ? -x : x), *this;
    }
    inline FastIO& operator >> (long long& x) {
        x = 0; char f = 0, ch = getchar();
        while(ch > '9' || ch < '0') f |= (ch == '-'), ch = getchar();
        while(ch <= '9' && ch >= '0') x = x * 10 + ch - 48, ch = getchar();
        return x = (f ? -x : x), *this;
    }
    inline FastIO& operator >> (double& x) {
        x = 0; char f = 0, ch = getchar();
        double d = 0.1;
        while(ch > '9' || ch < '0') f |= (ch == '-'), ch = getchar();
        while(ch <= '9' && ch >= '0') x=x * 10 + ch - 48, ch = getchar();
        if(ch == '.')
        {
            ch = getchar();
            while(ch <= '9' && ch >= '0') x += d * (ch ^ 48), d *= 0.1, ch = getchar();
        }
        return x = (f ? -x : x), *this;
    }
}rin;

#define ll long long
#define uint unsigned int
#define reg register
#define ld long double
#define uint unsigned int
#define ull unsigned long long
#define qint const int&
#define qll const ll&
#define quint cosnt uint&
#define qull const ull&
#define endl "\n"

inline void qmod(int& x, const int& mod) {
	x = x >= mod? x - mod : x;
}

const int N = 2e5 + 10, mod = 998244353;
int T, n, m;
vector<vector<int> > a;
struct Node {
	int x, y;
} ans[N];
pair<int, int> point[N];
inline bool operator <(Node x, Node y) {
	return 1ll * x.x * y.y < 1ll * y.x * x.y;
}

inline int qpow(int a, int b) {
	int ret = 1;
	while (b) {
		if (b & 1) ret = 1ll * ret * a % mod;
		a = 1ll * a * a % mod, b >>= 1;
	}
	return ret;
}

inline int inv(int a) {
	return qpow(a, mod - 2);
}

inline void init(int n, int m) {
	vector<int> row;
	row.assign(m + 1, 0);
	a.assign(n + 1, row);
	for (int i = 1; i <= m; ++i) ans[i].x = 0, ans[i].y = 1;
}

signed main() {
	rin >> T;
	while (T--) {
		rin >> n >> m;
		init(n, m);
		for (int i = 1; i <= n; ++i)
			for (int j = 1; j <= m; ++j)
				rin >> a[i][j];
		if (n < m * log2(m)) {
			for (int i = 1; i <= n; ++i)
				for (int j = 1; j <= n; ++j) if (i != j) {
					int maxx = -0x3f3f3f;
					for (int k = 1; k <= m; ++k)
						if (a[i][k] >= a[j][k]) maxx = max(maxx, a[i][k] - a[j][k]);
					if (maxx >= 0) {
						for (int k = 1; k <= m; ++k)
							if (a[i][k] < a[j][k]) {
								Node ret;
								ret.x = maxx;
								ret.y = maxx + a[j][k] - a[i][k];
								if (ans[k] < ret) ans[k] = ret;
							}
					}
				}
		}
		else {
			for (int k = 1; k <= m; ++k)
				for (int l = 1; l <= m; ++l) if (k != l) {
					for (int i = 1; i <= n; ++i) point[i] = make_pair(a[i][k], a[i][l]);
					sort(point + 1, point + n + 1);
					for (int i = 1; i < n; ++i) {
						if (point[i].second < point[i + 1].second) continue;
						Node ret;
						ret.x = point[i].second - point[i + 1].second;
						ret.y = point[i + 1].first - point[i].first + ret.x;
						if (ans[k] < ret) ans[k] = ret;
					}
				}
		}
		for (int i = 1; i <= m; ++i)
			cout << 1ll * ans[i].x * inv(ans[i].y) % mod << endl;
	}
	return 0;
}
```
