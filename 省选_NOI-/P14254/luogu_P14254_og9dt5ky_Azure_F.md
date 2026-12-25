首先容易发现选择的 $b$ 的深度一定全部相同，否则一定无法达到要求。

考虑枚举深度 $d$，对于每一个 $d$ 单独处理，最后加起来。记 $h _ u$ 表示以 $u$ 为根的子树中结点深度的最大值。特别的，记 $h _ r$ 表示剩下的那个树中的结点深度的最大值。

每个子树的深度集合为 $[d, h _ {b _ i}]$，剩下的那个树的深度集合为 $[1, h _ r]$。于是

$$\bigcap _ {i = 2} ^ {k + 1} S _ i = \bigcap _ {i = 2} ^ k [d, h _ {b _ i}] \cap [1, h _ r] = \left[ d, \min\left( h _ r, \min _ {i \ge 2} h _ {b _ i} \right) \right]$$

由于 $S _ 1 = [d, h _ {b _ 1}]$，要使它们相等，则必然有

$$h _ {b _ 1} = \min\left( h _ r, \min _ {i \ge 2} h _ {b _ i} \right)$$

于是我们对于每个深度 $d$，我们把 $h _ u$ 排序并去重，对于每一个可能的 $h _ {b _ 1}$（以下记作 $h$）计算。不妨记 $a$ 表示深度为 $d$ 的结点 $u$ 中 $h _ u = h$ 的个数，$b$ 是大于的，$c = a + b$ 是大于等于的。

由上式可知 $h _ r \ge h$ 且 $\min _ {i \ge 2} h _ {b _ i} \ge h$，且至少有一个取等。

不妨先不考虑取等，直接考虑这两个 $\ge$ 该如何实现。显然条件为 $c \ge k + 1$，只有这样才可以满足，此时答案为

$$a \times \mathrm{A} _ {c - 1} ^ {k - 1}$$

可以这么理解，先选择一个 $b _ 1$，有 $a$ 种可能，再在 $\ge h$ 的 $c - 1$ 个点中选择 $k - 1$ 个。

但是当 $b \ge k$ 时，会出现两边都 $> h$ 的情况，此时显然是要减掉的。其实就是在 $b$ 个 $> h$ 中挑 $k - 1$ 个，即要减去

$$a \times \mathrm{A} _ {b} ^ {k - 1}$$

之所以上文说要先排序，是因为这样可以很方便地 $O(1)$ 求出 $a, b, c$。要去重是因为对于同一个 $h$ 不能计算多次。

预处理排列数、深度和 $h$，然后对于每个 $d$ 按上述计算即可。时间复杂度 $O(n \log n)$。

```cpp
// Author: Azure_F.
#include<iostream>
#include<vector>
#include<algorithm>
#include<map>

typedef long long ll;
typedef unsigned long long ull;

constexpr int N = 1e6 + 6;
constexpr int MOD = 998244353;

int n, k, p[N], dep[N], h[N];
std::vector<int> G[N];
int fac[N], invfac[N], ans = 0;

int fpow(int a, int b) {
	if(!a || !b) return !b;
	int ret = fpow(a, b >> 1);
	ret = (1ll * ret * ret) % MOD;
	if(b & 1) ret = (1ll * ret * a) % MOD;
	return ret;
}

inline void init() {
	fac[0] = 1;
	for(int i = 1; i <= n; ++i) fac[i] = (1ll * i * fac[i - 1]) % MOD;
	invfac[n] = fpow(fac[n], MOD - 2);
	for(int i = n - 1; ~i; --i) invfac[i] = (1ll * (i + 1) * invfac[i + 1]) % MOD;
}

inline int A(int n, int m) {
	if(n < m || m < 0) return 0;
	return (1ll * fac[n] * invfac[n - m]) % MOD;
}

void dfs(int u, int fa) {
	h[u] = dep[u] = dep[fa] + 1;
	for(const auto& v : G[u]) if(v ^ fa) {
		dfs(v, u); h[u] = std::max(h[u], h[v]);
	}
}

int main() {
	std::ios::sync_with_stdio(false);
	std::cin.tie(nullptr);
	
	std::cin >> n >> k;
	for(int i = 2; i <= n; ++i) {
		std::cin >> p[i];
		G[i].push_back(p[i]), G[p[i]].push_back(i);
	}
	init(); dfs(1, 0);
	std::map<int, std::vector<int> > mp;
	for(int i = 2; i <= n; ++i) mp[dep[i]].push_back(h[i]);
	for(auto& i : mp) {
		auto& v = i.second; std::sort(v.begin(), v.end());
		for(int i = 0; i < v.size(); ) {
			int j = i; while(j < v.size() && v[j] == v[i]) ++j; --j;
			int a = j - i + 1, c = v.size() - i, b = c - a;
			if(c >= k + 1) {
				ans = (ans + 1ll * a * A(c - 1, k - 1)) % MOD;
				if(b >= k) ans = (ans + MOD - (1ll * a * A(b, k - 1)) % MOD) % MOD;
			}
			i = j + 1;
		}
	}
	
	std::cout << ans;
	
	return 0;
}
```
