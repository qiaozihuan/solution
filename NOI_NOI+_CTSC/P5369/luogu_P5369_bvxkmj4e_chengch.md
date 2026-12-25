其他题解似乎都在花功夫算最大前缀和用到所有数的方案数，实际上根本不需要算这个。  

考虑一个位置 $p$ 是**第一个**最大前缀和的条件是，以 $p$ 结尾的所有后缀和（不包括 $[1,p]$）都 $>0$，以 $p+1$ 开头的所有前缀和都 $\le 0$。  

设 $f_S$ 表示集合 $S$ 有多少种排列满足前缀和（显然这与后缀和的方案数是一样的）都 $>0$，设 $g_S$ 表示集合 $S$ 有多少种排列满足前缀和都 $\le 0$，记 $sum_S$ 表示 $S$ 的和。

转移是容易的，对于 $f_S$，如果 $sum_S \le 0$ 则 $f_S=0$，否则枚举最后一位放了什么，即 $f_S=\sum_{i\in S}f_{S\setminus \{i\}}$。$g$ 的转移同理。  

求出 $f,g$ 后，我们枚举答案中**第一位填了 $i$**，$[2,p]$ 填了集合 $S$，那么对答案的贡献就是 $sum_{S\cup \{i\}}f_{S}g_{\overline{S\cup \{i\}}}$。时间复杂度 $O(n2^n)$。  

代码很好写。
```cpp
#include <bits/stdc++.h>
using namespace std;
typedef long long ll;
const int N = 25, M = (1 << 20) + 5, mod = 998244353;
int n, a[N], f[M], g[M], sum[M];
int main() {
	cin >> n;
	for (int i = 0; i < n; i++)
		cin >> a[i];
	for (int S = 0; S < (1 << n); S++) {
		for (int i = 0; i < n; i++)
			if (S >> i & 1)
				sum[S] += a[i];
	}	
	f[0] = 1;	
	for (int S = 1; S < (1 << n); S++) {
		if (sum[S] <= 0) continue;
		for (int i = 0; i < n; i++)
			if (S >> i & 1)
				(f[S] += f[S ^ (1 << i)]) %= mod;
	}
	g[0] = 1;
	for (int S = 1; S < (1 << n); S++) {
		if (sum[S] > 0) continue;
		for (int i = 0; i < n; i++)
			if (S >> i & 1)
				(g[S] += g[S ^ (1 << i)]) %= mod;
	}
	int ans = 0;
	for (int S = 0; S < (1 << n); S++) {
		for (int i = 0; i < n; i++) {
			if (S >> i & 1) continue;
			(ans += (ll) (a[i] + sum[S]) % mod * f[S] % mod * g[((1 << n) - 1) ^ S ^ (1 << i)] % mod) %= mod;
			if (ans < 0) ans += mod;
		}
	}
	cout << (ans % mod + mod) % mod << '\n';
	return 0;
}
```
