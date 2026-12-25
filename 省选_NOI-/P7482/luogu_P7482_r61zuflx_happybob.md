题意：给定 $n$ 个数，定义 $f(l,r)$ 为在区间 $[l,r]$ 选若干个任意两个不相邻的数的和的最大值。求 $\sum \limits_{i=1}^n \sum \limits_{j=i}^n f(i,j)$ 对 $10^9+7$ 取模的结果。

范围：$n \leq 10^5, 0 \leq a_i \leq 10^9$。

考虑如果只需要求 $f(1,n)$，是很朴素的 DP。$f_{i,0/1}$ 表示到 $i$，$i$ 没选或选了的最大值，朴素转移即可。

现在考虑分治，要处理的是跨过中点的贡献。我们考虑区间 $[i,j]$ 对答案的贡献，其中 $i \in [mid,l], j \in (mid,r]$。

考虑到最终选的只有三种：

1. $mid$ 选了，$mid + 1$ 没选。
2. $mid$ 没选，$mid+1$ 选了。
3. $mid$ 没选，$mid+1$ 没选。

于是我们可以在每次分治时求出四个数组 $a_i,b_i,c_i,d_i$，分别表示从 $i \sim mid$，$mid$ 必须选以及必须不选的最大值。从 $mid + 1 \sim i$，$mid+1$ 必须选和不选的最大值。这时可以知道 $[i,j]$ 的贡献为 $\max\{a_i + d_j,b_i+c_j,b_i+d_j\}=\max\{\max\{a_i,b_i\}+d_j,b_i+c_j\}$。

分类讨论，当 $\max\{a_i,b_i\}+d_j \geq b_i+c_j$ 时，移项得 $\max\{a_i,b_i\}-b_i \geq c_j-d_j$。于是对 $c_j-d_j$ 排序之后维护前缀和，对于每个 $i$ 二分即可。复杂度 $O(n \log^2 n)$。

```cpp
#include <iostream>
#include <cstdio>
#include <algorithm>
#include <cmath>
#include <cstring>
#include <string>
#include <vector>
#include <array>
#include <queue>
using namespace std;

using ll = long long;
constexpr int N = 1e5 + 5;
constexpr ll MOD = 1e9 + 7;

int n;
ll ans = 0LL;
array<int, N> s;

array<ll, N> a, b, c, d;
array<array<ll, 2>, N> dp;

void add(auto& x, auto y)
{
	y %= MOD;
	x += y;
	x %= MOD;
}

struct Node
{
	ll c, d, m, sumc, sumd;
	Node(ll c, ll d, ll m) :c(c), d(d), m(m), sumc(0), sumd(0) {}
	Node() = default;
};

int main()
{
	ios::sync_with_stdio(0), cin.tie(0);
	cin >> n;
	for (int i = 1; i <= n; i++) cin >> s[i];
	auto solve = [&](auto self, int l, int r)
		{
			if (l == r)
			{
				add(ans, s[l]);
				return;
			}
			int mid = l + r >> 1;
			self(self, l, mid);
			self(self, mid + 1, r);
			for (int i = l - 1; i <= mid + 1; i++) a[i] = b[i] = c[i] = d[i] = dp[i][0] = dp[i][1] = 0;
			for (int i = mid; i <= r + 1; i++) a[i] = b[i] = c[i] = d[i] = dp[i][0] = dp[i][1] = 0;
			// solve a: mid 必选
			dp[mid][0] = (ll)-2e18;
			dp[mid][1] = s[mid];
			a[mid] = s[mid];
			for (int i = mid - 1; i >= l; i--)
			{
				dp[i][0] = max(dp[i + 1][0], dp[i + 1][1]);
				dp[i][1] = dp[i + 1][0] + s[i];
				a[i] = max(dp[i][0], dp[i][1]);
			}
 			// solve b: mid 不能选
			for (int i = l - 1; i <= mid + 1; i++) dp[i][0] = dp[i][1] = 0;
			dp[mid][1] = (ll)-2e18;
			b[mid] = 0;
			for (int i = mid - 1; i >= l; i--)
			{
				dp[i][0] = max(dp[i + 1][0], dp[i + 1][1]);
				dp[i][1] = dp[i + 1][0] + s[i];
				b[i] = max(dp[i][0], dp[i][1]);
			}
			// solve c: mid + 1 必选
			for (int i = mid; i <= r + 1; i++) dp[i][0] = dp[i][1] = 0;
			dp[mid + 1][0] = (ll)-2e18;
			c[mid + 1] = s[mid + 1];
			dp[mid + 1][1] = s[mid + 1];
			for (int i = mid + 2; i <= r; i++)
			{
				dp[i][0] = max(dp[i - 1][0], dp[i - 1][1]);
				dp[i][1] = dp[i - 1][0] + s[i];
				c[i] = max(dp[i][0], dp[i][1]);
			}
			// solve d: mid + 1 不能选
			for (int i = mid; i <= r + 1; i++) dp[i][0] = dp[i][1] = 0;
			dp[mid + 1][1] = (ll)-2e18;
			for (int i = mid + 2; i <= r; i++)
			{
				dp[i][0] = max(dp[i - 1][0], dp[i - 1][1]);
				dp[i][1] = dp[i - 1][0] + s[i];
				d[i] = max(dp[i][0], dp[i][1]);
			}
			vector<Node> v;
			for (int i = mid + 1; i <= r; i++) v.emplace_back(Node(c[i], d[i], c[i] - d[i]));
			sort(v.begin(), v.end(), [&](const auto& x, const auto& y) {return x.m < y.m; });
			v[0].sumc = v[0].c, v[0].sumd = v[0].d;
			for (int i = 1; i < v.size(); i++) v[i].sumc = v[i - 1].sumc + v[i].c, v[i].sumd = v[i - 1].sumd + v[i].d;
			for (int i = l; i <= mid; i++)
			{
				// sum of max(b_i + c_j, max(a_i, b_i) + d_j) (mid + 1 <= j <= r)
				// 1. max(a_i, b_i) + d_j >= b_i + c_j
				// max(a_i, b_i) - b_i >= c_j - d_j
				ll maxn = max(a[i], b[i]) - b[i];
				auto it = upper_bound(v.begin(), v.end(), Node(0, 0, maxn), [&](const auto& x, const auto& y) {return x.m < y.m; });
				if (it != v.begin())
				{
					--it;
					// a_i + d_j
					ll cnt = it - v.begin() + 1;
					add(ans, cnt * max(a[i], b[i]) % MOD + (*it).sumd);
					++it;
					
				}
				// a_i - b_i < c_j - d_j
				if (it != v.end())
				{
					ll cnt = v.end() - it;
					add(ans, cnt * b[i] % MOD + (v.back()).sumc - (*it).sumc + (*it).c);
				}
			}
		};
	solve(solve, 1, n);
	cout << ans % MOD << "\n";
	return 0;
}
```
