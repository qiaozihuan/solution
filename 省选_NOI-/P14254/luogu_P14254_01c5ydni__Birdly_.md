这篇题解请大家会 $O(n^2)$ 做法以后再看。

### 做法

记 $a_i$ 表示与点 $i$ 深度相同且高度相同点数，记 $b_i$ 表示与点 $i$ 深度相同且高度比 $i$ 大的点数。这两个数组可以 $O(n\log n)$ 预处理。
 
观察 $O(n^2)$ 代码流程：枚举第一个点 $i$，然后枚举与自己深度相同且高度相同点数的个数，直接用组合数计算。注意这里有一个 corner case，直接选走所有的深度相同且高度比 $i$ 大的点，有可能也可以合法，这个只需要特判一下。

我们会发现，如果两个点 $u$ 和 $v$ 的深度和高度都相同，那么二者对答案的贡献是一样的，即本质相同。

那我们就在枚举第一个点的时候看看和它本质相同的其他点的贡献是否被计算过，如果被计算过就直接使用那个贡献。

### 复杂度分析

组合数可以 $O(n)$ 预处理，$O(1)$ 查询。

预处理 $a$ 和 $b$ 的部分要用到排序，因此复杂度是 $O(n\log n)$。

对于算答案部分，考虑本质相同的点为一组。假设这一组对应的 $a$ 数组的值为 $x$，那么单次这一组单次计算复杂度为 $O(x)$，而一次计算可以覆盖给 $x$ 个点，均摊到每个点复杂度 $O(1)$，因此复杂度为 $O(n)$。

```cpp
#include<vector>
#include<iostream>
#include<algorithm>
#include<fstream>
#include<stack>
#include <chrono>
using namespace std;
const int MAXN = 1e6 + 10, mod = 998244353;
#define MOD 998244353
typedef long long ll;

inline ll read() {
	ll x = 0, f = 1; char c = getchar();
	while (c < '0' || c > '9') { if (c == '-') f = -1; c = getchar(); }
	while (c >= '0' && c <= '9') x = x * 10 + c - '0', c = getchar();
	return x * f;
}

ll n, k, fa[MAXN], dep[MAXN], h[MAXN], c1[MAXN], c2[MAXN], jc[MAXN], md, tmp[MAXN];
vector <int> b[MAXN], tr[MAXN];

ll qpow(int x, int y) {
	if (y == 0) return 1;
	if (y == 1) return x;
	ll res = qpow(x, y >> 1) % mod;
	if (y & 1) return res * res % mod * x % mod;
	return res * res % mod;
}

void dfs1(int u) {
	dep[u] = dep[fa[u]] + 1;
	md = max(md, dep[u]);
	b[dep[u]].push_back(u);
	int len = tr[u].size();
	for (int i = 0; i < len; i++) {
		int v = tr[u][i];
		if (v == fa[u]) continue;
		dfs1(v);
		h[u] = max(h[u], h[v] + 1);
	}
}

bool cmp(int x, int y) {
	return h[x] < h[y];
}

int fact[1000005], inv[1000005], infact[1000005];

void init() {
	// 计算阶乘
	fact[0] = 1;
	for (int i = 1; i < 1000005; ++i) {
		fact[i] = (ll)fact[i - 1] * i % MOD;
	}

	// 计算逆元
	inv[1] = 1;
	for (int i = 2; i < 1000005; ++i) {
		inv[i] = (ll)(MOD - MOD / i) * inv[MOD % i] % MOD;
	}

	// 计算阶乘的逆元
	infact[0] = 1;
	for (int i = 1; i < 1000005; ++i) {
		infact[i] = (ll)infact[i - 1] * inv[i] % MOD;
	}
}

ll C(ll a, ll b) { // a 下 b上
	//cout << a << " " << b << endl;
	if (a < 0 || b < 0 || a < b) return 0;
	return (ll)fact[a] * infact[a - b] % MOD * infact[b] % MOD;
}
int main() {
	jc[0] = 1;
	for (int i = 1; i <= 1e6; i++)
		jc[i] = jc[i - 1] * i % mod;
	n = read(), k = read();
	for (int i = 2; i <= n; i++) {
		fa[i] = read();
		tr[fa[i]].push_back(i);
	}

	init();
	dfs1(1);

	h[0] = 0x3f3f3f3f;
	
	// c1 即题解描述 a 数组，c2 即题解描述 b 数组 
	
	for (int i = 1; i <= md; i++) {
		sort(b[i].begin(), b[i].end(), cmp);
		b[i].push_back(0);
		int len = b[i].size();
		for (int l = 0, r = 0; r < len; r++) {
			if (h[b[i][l]] != h[b[i][r]]) {
				for (int j = l; j < r; j++) {
					if (h[b[i][l]] != h[b[i][j]]) break;
					c1[b[i][j]] = r - l;
					c2[b[i][j]] = len - r;
				}
				l = r;
			}
		}
	}
	for (int i = 1; i <= n; i++)
		c2[i]--;
	ll ans = 0;
	for (int i = 1; i <= md; i++) {
		int len = b[i].size();
		for (int j = 0; j < len; j++) {
			int u = b[i][j];

			if (c1[u] + c2[u] <= k) continue;
			if (j != 0 && h[b[i][j - 1]] == h[u]) {
				tmp[u] = tmp[b[i][j - 1]];
			}
			else {
				if (c2[u] == k - 1) {
					tmp[u] += 1;
				}
				ll l = max(1ll, k - 1 - c2[u]), r = min(c1[u] - 1, k - 1);
				for (int p = l; p <= r; p++) {
					ll t = k - 1 - p;
					tmp[u] += C(c1[u] - 1, p) * C(c2[u], t) % mod; tmp[u] %= mod;
				}
			}
			ans += tmp[u]; ans %= mod;

		}
	}
	ans *= fact[k - 1]; ans %= mod;
	cout << ans;

	return 0;
}

```
