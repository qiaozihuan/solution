设 $m$ 表示值域。

若尝试按照原数组的下标做，只能导出这么一个状态：$f_{i, b, j}$ 表示考虑到第 $i$ 个元素，前缀线性基为 $b$，当前最小异或值为 $j$ 的方案数。这个能做直接吃。

因此考虑按照值域做。考虑对已经确定并且**从大到小**排完序的 $a'$ 数组计数，每个 $a'$ 数组对应着 $\sum_{i = 1}^{n} (su_{a_i} - i + 1)$ 个 $a$ 数组，其中 $su_i$ 表示 $l_j \geq i$ 的 $j$ 个数。这部分可以由简单的组合意义得到。

但是这样一来最小异或值就不好求了。尝试推导性质，得到以下引理：一个数组选两个数的最小异或值在其排序过后相邻两个数的异或值中间。对于证明，思考 $\text{Trie}$ 找最小异或值的过程就可以了。

现在导出状态：$f_{i, j, k}$ 表示考虑到了第 $i$ 个元素，且这个元素 $=j$，当前最小异或值为 $k$ 的方案数。枚举下一个元素的值转移。

小优化：考虑到两个数的异或和不可能比它们差的两倍还大，$k$ 维度和 $i$ 维度的大小相乘是 $O(m)$ 的，这样的复杂度已经是 $O(m^3)$ 了。

接下来再通过整体转移优化一个 $m$。我们考虑枚举 $k$ 维度，对于 $x : 0 \to \lfloor \frac{2m}{n - 1} \rfloor$ 计算最小异或 $>x$ 的数组数量。

$x$ 固定后，对于 $i : 1 \to n$，设在 $O(m^3)$ 做法的转移里，存在从当前数字 $j$ 转移到 $j'$ 的转移方式，则我们考虑 $k = j \oplus j'$，只要 $k$ 某一位大于 $x$，则后面是什么都不重要了。枚举 $k$ 的这一位，则 $f_i \to f_{i + 1}$ 有一个形如 $f_{i + 1}$ 的区间加 $f_{i}$ 的某个区间和的转移，这个加以及求和是静态的，可以用差分和前缀和解决。

```cpp
/* K_crane x N_cat */
#include <bits/stdc++.h>
#define lowbit(x) ((x) & (-(x)))
using namespace std;

const int N = 8010, mod = 998244353;
int n, m, a[N], su[N]; long long f[N * 2], g[N], pr_g[N], h[N], res;
inline long long S(int l, int r)
{
	if(l > r) return 0;
	if(l == 0) return pr_g[r];
	return (pr_g[r] - pr_g[l - 1] + mod) % mod;
}
inline long long work(int k)
{
//	cerr << "work " << k << '\n';
	for(int i = 0; i <= m; ++i) g[i] = su[i];
	for(int i = 2; i <= n; ++i)
	{
//		cerr << i << " ++++++++++++++++++++++++\n";
		memset(h, 0, sizeof(h));
		for(int j = 0; j <= m; ++j) pr_g[j] = ((j ? pr_g[j - 1] : 0) + g[j]) % mod;
		for(int j = 13; j >= 0; --j)
		{
			if(k & (1 << j)) continue;
			int dt = (k >> j) + 1;
			for(int mask = 0; mask < (1 << (13 - j) + 1); ++mask)
			{
				if((mask ^ dt) >= mask) continue;
				int ln = (mask << j), rn = (mask << j) + (1 << j) - 1;
				long long ways = S(ln, min(rn, m));
//				if(rn <= m) cerr << "-> " << ln << " " << rn << " " << ways << "  ";
				ln = ((mask ^ dt) << j), rn = ((mask ^ dt) << j) + (1 << j) - 1;
//				if(rn <= m) cerr << ln << " " << rn << '\n';
				rn = min(rn, m);
				if(ln <= rn)
				{
					h[ln] = (h[ln] + ways) % mod;
					h[rn + 1] = (h[rn + 1] + (mod - ways)) % mod;
				}
			}
		}
		for(int j = 1; j <= m; ++j) h[j] = (h[j] + h[j - 1]) % mod;
		for(int j = 0; j <= m; ++j)
		{
			if(i <= su[j]) g[j] = h[j] * (su[j] - (i - 1)) % mod;
			else g[j] = 0;
		}
//		cerr << "g : "; for(int j = 0; j <= m; ++j) cerr << g[j] << " "; cerr << '\n';
	}
	long long res = 0;
	for(int j = 0; j <= m; ++j) res = (res + g[j]) % mod;
	return res;
}

int main()
{
//	freopen("text.in", "r", stdin);
//	freopen("prog.out", "w", stdout);
	ios::sync_with_stdio(false);
	cin.tie(0), cout.tie(0);
	cin >> n;
	for(int i = 1; i <= n; ++i) cin >> a[i];
	sort(a + 1, a + n + 1); m = a[n];
	for(int i = 1; i <= n; ++i) ++su[a[i]];
	for(int i = m; i >= 0; --i) su[i] += su[i + 1];
	f[0] = 1; for(int i = 1; i <= n; ++i) f[0] = f[0] * (a[i] + 1) % mod;
	for(int i = 1; i <= m / (n - 1) * 2; ++i) f[i] = work(i - 1);
//	cerr << "f : "; for(int i = 1; i <= m / (n - 1) * 2; ++i) cerr << f[i] << " "; cerr << '\n';
	for(int i = 1; i <= m / (n - 1) * 2; ++i)
		res = (res + (f[i] - f[i + 1] + mod) % mod * i % mod) % mod;
	cout << res << '\n';
	return 0;
}
/*

*/
```
