这个题的难点在于钦定第 $k$ 次删除特定点。考虑到这个 $k$ 的限制，我们或许就会想到把操作分为 $k$ 前面和 $k$ 后面两类。如果这样背包就会变为多维的，将难以优化。

换个思路，使用延迟钦定的方法，先不管一个点做的操作是在那一步，而是用组合数的思想把他们插入操作序列，这样转移将变得方便。而对于茎上的点需要做点特殊处理：

- 如果这个点不操作，那么操作序列无需做任何变化；
- 如果这个点操作，那么相当于先在操作序列上插入一个点，再连同这个点一起删掉后面的部分。这是因为它的后代操作时间一定早于它。
- 注意，根节点和 $x$ 必须操作。

这类插入思想（或者叫延迟钦定）常用于对排列计数、连续段 DP、$\operatorname{mex}$ 相关计数等等。

这样，通过设 $f_i$ 表示当前操作序列长度为 $i$ 的方案数，我们可以如上方法 $O(n^2)$ 转移。

```cpp
/* Good Game, Well Play. */
#include <bits/stdc++.h>
#define lowbit(x) ((x) & (-(x)))
using namespace std;

const int N = 510, mod = 1e9 + 7;
long long fac[N], inv[N];
inline long long C(int n, int m)
{
	if(n < 0 || n < m) return 0;
	return fac[n] * inv[m] % mod * inv[n - m] % mod;
}
inline long long qpow(long long a, long long b)
{
	long long res = 1;
	while(b)
	{
		if(b & 1) res = res * a % mod;
		b >>= 1, a = a * a % mod;
	}
	return res;
}
inline void init_math()
{
	fac[0] = inv[0] = 1;
	for(int i = 1; i <= 500; ++i) fac[i] = fac[i - 1] * i % mod;
	inv[500] = qpow(fac[500], mod - 2);
	for(int i = 499; i >= 1; --i) inv[i] = inv[i + 1] * (i + 1) % mod;
}

int n, m, k; vector < int > tr[N];
long long f[N], g[N][N]; int fa[N], siz[N], son[N];
inline bool init(int now, int prt)
{
	bool flag = (now == k);
	fa[now] = prt; g[now][0] = 1;
	for(int to : tr[now])
	{
		if(to == prt) continue;
		if(init(to, now)) son[now] = to, flag = true;
		long long tmp[N] = {0};
		for(int n_sz = 0; n_sz <= siz[now]; ++n_sz)
			for(int t_sz = 0; t_sz <= siz[to]; ++t_sz)
				tmp[n_sz + t_sz] = (tmp[n_sz + t_sz] + g[now][n_sz] * g[to][t_sz] % mod * C(n_sz + t_sz, n_sz)) % mod;
		siz[now] += siz[to];
		for(int i = 0; i <= siz[now]; ++i) g[now][i] = tmp[i];
	}
	++siz[now];
	for(int i = siz[now]; i >= 1; --i) g[now][i] = (g[now][i] + g[now][i - 1]) % mod;
	return flag;
}

int main()
{
//	freopen("text.in", "r", stdin);
//	freopen("prog.out", "w", stdout);
	ios::sync_with_stdio(false);
	cin.tie(0), cout.tie(0);
	init_math(); cin >> n >> m >> k;
	for(int i = 1, x, y; i < n; ++i)
	{
		cin >> x >> y;
		tr[x].push_back(y);
		tr[y].push_back(x);
	}
	init(1, 0);
	int p = 1, len = 0; f[0] = 1;
	while(p)
	{
		long long tmp[N] = {0}; ++len;
		for(int i = 0; i <= len; ++i) tmp[i] = f[i] % mod;
		for(int i = len - 1; i >= 0; --i) tmp[i] = (tmp[i] + tmp[i + 1]) % mod;
//		cerr << p << " tmp : "; for(int i = 0; i <= len; ++i) cerr << tmp[i] << " "; cerr << '\n';
		for(int i = 0; i <= len; ++i) f[i] = (f[i] * (p != 1 && p != k) + tmp[i]) % mod;
//		cerr << p << " current : "; for(int i = 0; i <= len; ++i) cerr << f[i] << " "; cerr << '\n';
		for(int to : tr[p])
		{
			if(to == fa[p] || to == son[p]) continue;
			long long tmp[N] = {0};
			for(int n_sz = 0; n_sz <= len; ++n_sz)
				for(int t_sz = 0; t_sz <= siz[to]; ++t_sz)
					tmp[n_sz + t_sz] = (tmp[n_sz + t_sz] + f[n_sz] * g[to][t_sz] % mod * C(n_sz + t_sz, n_sz)) % mod;
			len += siz[to];
			for(int i = 0; i <= len; ++i) f[i] = tmp[i];
		}
//		cerr << p << " final : "; for(int i = 0; i <= len; ++i) cerr << f[i] << " "; cerr << '\n';
		p = son[p];
	}
	cout << f[m - 1] << '\n';
	return 0;
}
/*

*/
```
