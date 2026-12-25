以下认定 $n, V$ 同阶。

首先把 $a_i$ 变成后缀 $\min$，这样 $a_i$ 单调不降，且对答案没有影响。

考虑一个暴力 DP，$f_{i, j}$ 表示考虑了前 $i$ 个位置，$b_i = j$ 的方案数。每次枚举 $b_i$ 的约数转移。

考虑按值域倍增分块。把 $a_i \in [2^k, 2^{k+1}-1]$ 的 $i$ 放入一个块。这样的好处是什么呢？我们在决策 $b_x$ 的时候，对于同个块中的位置 $y<x$，不满足限制只可能是 $b_y = b_x > a_y$，不会出现 $b_y < b_x$ 且 $b_y > a_y$ 的情况。

设 $f_{i, j}$ 表示考虑了前 $i$ 个块，第 $i$ 个块的最后一个元素是 $j$ 的方案数。

考虑枚举 $f_{i-1,k}, k|j$ 进行转移。

转移的时候，如果 $j < 2^i$，这个块中所有的 $a$ 就没有任何影响。

枚举这个块中有 $m$ 个本质不同的数（显然 $m$ 的范围是 $O(\log n)$ 的）。假设已经知道了这 $m$ 种数分别是什么，就只需要将 $len_i$ 个数从左往右划分为不为空的 $m$ 段，由插板法有 ${len_i - 1 \choose m - 1}$ 种。

还需要给每种数分配一个值。现在的问题等价于：在一个长度为 $m$ 的**相邻项不同**的序列 $c_1,\cdots, c_m$ 中，每个位置放 $1 \sim j/k$ 的数，满足 $c_i | c_{i+1}$，且最后一个数是 $(j/k)$ 的方案数。记这个系数是 $h(m, j/k)$，可以简单 DP 预处理。

综上，$j< 2^i$ 时，有转移

$$f_{i, j} \gets f_{i-1, k} \times \sum_m {len_i - 1 \choose m - 1} \times h(m, j/k)$$

否则 $j \in [2^i, 2^{i+1}-1]$。依然考虑这个块内每种本质不同的数，只有 $j$ 受到上界的限制。我们知道 $j$ 这个数在这个块内出现的位置一定是一个后缀，且出现的次数在 $[1, p]$ 之间，其中 $p$ 是和 $a$ 数组有关的一个值，是好算的。

容斥，先按之前的方法算总的答案，再减去 $j$ 出现次数 $>p$ 的。对于后者，直接让后 $p$ 个位置是 $j$，前面只要求最后一个位置是 $j$，其他的不管。这样就是和前面形式相同的式子了。

综上，$j \ge 2^i$ 时，有

$$f_{i, j} \gets f_{i-1, k} \times  \sum_m  \left\{{len_i - 1 \choose m - 1} \times h(m, j/k) - {len_i - p - 1 \choose m - 1} \times h(m, j/k) \right\}$$

直接做是 $O(n \log^3 n)$ 的。可以前缀和优化做到 $O(n \log^2 n)$，但懒了没写。

```cpp
#include <bits/stdc++.h>
using namespace std;

#define int long long
const int N = 2e5 + 5, mod = 998244353;

int n, a[N], f[22][N], l[N], r[N], len[N], h[22][N], fac[N], ifac[N], ans;
vector<int> g[N];

inline void cadd(int &x, int y)
{
	x = (x + y) % mod;
}

inline int ksm(int x, int y)
{
	int res = 1;
	while(y)
	{
		if(y & 1) res = res * x % mod;
		y >>= 1, x = x * x % mod;
	}
	return res;
}

inline int C(int n, int m)
{
	if(n < 0 || m < 0 || n < m) return 0;
	return fac[n] * ifac[m] % mod * ifac[n - m] % mod;
}

void init()
{
	fac[0] = 1;
	for(int i = 1; i <= N - 5; i++) fac[i] = fac[i - 1] * i % mod;
	ifac[N - 5] = ksm(fac[N - 5], mod - 2);
	for(int i = N - 5; i >= 1; i--) ifac[i - 1] = ifac[i] * i % mod;
	return;
}

signed main()
{
	ios :: sync_with_stdio(false);
	cin.tie(0), cout.tie(0);
	init(); cin >> n;
	for(int i = 1; i <= n; i++) cin >> a[i];
	for(int i = n - 1; i >= 1; i--) a[i] = min(a[i], a[i + 1]);
	
	for(int i = 1; i <= 20; i++)
	{
		int liml = 1 << (i - 1), limr = (1 << i) - 1;
		for(int j = 1; j <= n; j++)
			if(a[j] >= liml && a[j] <= limr) {l[i] = j; break;}
		for(int j = n; j >= 1; j--)
			if(a[j] >= liml && a[j] <= limr) {r[i] = j; break;}
		if(l[i] && r[i]) len[i] = r[i] - l[i] + 1;
	}
	
	for(int i = 1; i <= 2e5; i++)
	for(int j = i; j <= 2e5; j += i)
		g[j].push_back(i);
	
	h[0][1] = 1;
	for(int j = 1; j <= 2e5; j++) h[1][j] = 1;
	for(int i = 2; i <= 20; i++)
	for(int j = 1; j <= 2e5; j++)
		for(auto k : g[j])
			if(k != j) cadd(h[i][j], h[i - 1][k]);
	
	f[0][1] = 1;
	for(int i = 1; i <= 20; i++)
	{
		if(!len[i])
		{
			for(int j = 1; j <= 2e5; j++) f[i][j] = f[i - 1][j];
			continue;
		}
		int p = 1;
		for(int j = a[r[i]]; j >= 1; j--)
		{
			while(p < len[i] && a[r[i] - (p + 1) + 1] >= j) p++;
			for(auto k : g[j])
			{
				if(!f[i - 1][k]) continue;
				for(int m = 1; m <= 20; m++)
				{
					int cg = C(len[i] - 1, m - 1) * h[m][j / k] % mod - C(len[i] - p - 1, m - 1) * h[m][j / k] % mod;
					cg = (cg + mod) % mod;
					cadd(f[i][j], f[i - 1][k] * cg % mod);
				}
			}
			
		}
	}
	for(int i = 1; i <= 2e5; i++) cadd(ans, f[20][i]);
	cout << ans;
	return 0;
}
```
