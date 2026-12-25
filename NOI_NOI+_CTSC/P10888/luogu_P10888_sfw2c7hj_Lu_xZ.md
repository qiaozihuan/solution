### 醒餞の鳥 (feat. Feryquitous)  

枚举性质 $k$，如果 $i, j$ 满足 $a_{i, k} > a_{i, k}$，那么 $k$ 分配的系数 $X$ 必须保证 $i, j$ 最坏也只能排名相同（不能 $j$ 在 $i$ 前面）。

贪心的把 $1 - X$ 分配给与 $k$ 不同且 $a_{j, l} - a_{i,l}$ 最大的性质 $l$，则
$$
X \ge \dfrac{a_{j, l} - a_{i,l}}{a_{j, l} - a_{i,l} + a_{i, k} - a_{j, k}}
$$

1. $O(nm^2)$

   将所有人按照性质 $k$ 排序，$a_{i, k}$ 相同的 $i$ 划分到类 $\{a_{i, k}\}$。

   如果 $\{s_1\}, \{s_2\}, \{s_3\}$ 是按序排好的三类人。

   使 $\{s_3\} > \{s_2\}$  的系数为 $X_3$，使 $\{s_2\} > \{s_1\}$  的系数为 $X_2$。

   由于不等号的传递性，我们不再需要考虑 $\{s_1\},\{s_3\}$，需要考虑的偏序对数降到 $O(n)$。

   考虑相邻的两类人 $j, i$，现在要最大化 $X$：
   $$
   X \ge \dfrac{1}{1 + \dfrac{a_{i, k} - a_{j, k}}{\max a_{j, l} - \min a_{i,l}}}
   $$

2. $O(n^2m)$

   考虑枚举 $i, j, k$，$l$ 为等于 $k$ 且满足 $a_{j, l} - a_{i, l}$ 最大。

   预处理每对 $i, j$ 最大和次大 $a_{j, l} - a_{i, l}$ 对应的编号。（$k$ 为最大值时用最大值转移）

   这样预处理和转移都是 $O(n^2m)$ 的。

最后根据数据分治一下，$m < n$ 用算法1，否则用算法2，可以做到 $O(nm\sqrt {nm})$。

```cpp
#include<bits/stdc++.h>
#define eb emplace_back
#define ep emplace
using namespace std;

using ll = long long;
constexpr int P = 998244353;

ll qpow(ll a, int b = P - 2) {
	ll c = 1;
	while(b) {
		if(b & 1) c = c * a % P;
		b >>= 1;
		a = a * a % P;
	}
	return c;
}
struct Q {
	ll a, b;
	Q(ll a = 0, ll b = 1) : a(a), b(b) {}
	ll get() {
		return a * qpow(b) % P;
	}
	bool operator < (const Q& o) const {
		return a * o.b < o.a * b;
	}
};
void solve() {
	int n, m; cin >> n >> m;
	
	vector a(n + 5, vector<int>(m + 5));
	for(int i = 1; i <= n; ++ i) {
		for(int j = 1; j <= m; ++ j) {
			cin >> a[i][j];
		}
	}
	if(m <= n) {
		for(int k = 1; k <= m; ++ k) {
			Q res;
			vector<int> r(n);
			iota(r.begin(), r.end(), 1);
			sort(r.begin(), r.end(), [&](int i, int j) {
				return a[i][k] < a[j][k]; 
			});
			vector b(n + 5, vector<int>(m + 5)); 
			vector c(n + 5, vector<int>(m + 5, 1e9));
			
			int tt = 0;
			vector<int> vec;
			for(int i = 0; i < n; ++ i) {
				int v = a[r[i]][k];
				for(int j = 1; j <= m; ++ j) {
					b[tt][j] = max(b[tt][j], a[r[i]][j]);
					c[tt][j] = min(c[tt][j], a[r[i]][j]);
				}
				while(i + 1 < n && a[r[i + 1]][k] == v) {
					++ i;
					for(int j = 1; j <= m; ++ j) {
						b[tt][j] = max(b[tt][j], a[r[i]][j]);
						c[tt][j] = min(c[tt][j], a[r[i]][j]);
					}
				}
				++ tt;
			}
			for(int i = 1; i < tt; ++ i) {
				int o = 1 + (k == 1);
				for(int t = 1; t <= m; ++ t) {
					if(t == k) continue;
					if(b[i - 1][t] - c[i][t] > b[i - 1][o] - c[i][o]) o = t;
				}
				int d = b[i - 1][o] - c[i][o];
				if(d <= 0) continue;
				res = max(res, Q(d, d + b[i][k] - b[i - 1][k]));
			}
			cout << res.get() << '\n';
		}
	}
	else {
		vector b(n + 5, vector<int>(n + 5)); 
		vector c(n + 5, vector<int>(n + 5));
		
		for(int i = 1; i <= n; ++ i) {
			for(int j = 1; j <= n; ++ j) {
				int x = 1, y = 1;
				for(int t = 1; t <= m; ++ t) {
					if(a[j][t] - a[i][t] >= a[j][x] - a[i][x]) {
						y = x;
						x = t;
					}
					else if(a[j][t] - a[i][t] >= a[j][y] - a[i][y]) y = t;
				}
				b[i][j] = x, c[i][j] = y; 
			}
		}
		for(int k = 1; k <= m; ++ k) {
			Q res;
			for(int i = 1; i <= n; ++ i) {
				Q tmp;
				for(int j = 1; j <= n; ++ j) {
					if(a[i][k] > a[j][k]) {
						int x = b[i][j];
						if(x == k) x = c[i][j];
						int d = a[j][x] - a[i][x];
						if(d <= 0) continue;
						tmp = max(tmp, Q(d, d + a[i][k] - a[j][k]));
					}
				}
				res = max(res, tmp);
			}
			cout << res.get() << '\n';
		}
	}
}

int main() {
	cin.tie(0)->sync_with_stdio(0);
	
	int T;
	cin >> T;
	
	while(T --) {
		solve();
	}
	return 0;
}
```
