这题用到了一点中途相遇的思想。设对于某一位 $i$，三个 $s$ 第 $i$ 位全部相同的 $i$ 有 $cnt_0$ 个，只有 $s_1$ 不同的 $i$ 有 $cnt_1$ 个，类似地定义 $cnt_2, cnt_3$。因此我们可以枚举 $cnt_i$ 的个数，组合数计算，复杂度 $O(n^4)$。

接着我们知道一个四元组 $\{cnt_0, cnt_1, cnt_2, cnt_3\}$ 合法的条件是一组不等式，枚举其中的两个元素，不等式就可以简化为对剩下两个数和或者差的两组限制，相当于让我们手动计算两条斜率为 $1$ 或 $-1$ 线的半平面交。这是可以用二维前缀和解决的。

```cpp
 /* NE_Cat 4.1 */
#include <bits/stdc++.h>
#define lowbit(x) ((x) & (-(x)))
using namespace std;

const int N = 10010, mod = 1e9 + 7;
inline void Plus(int &now, int add) {now += add; while(now >= mod) now -= mod; while(now < 0) now += mod;}
inline void Plus(long long &now, long long add) {now += add; while(now >= mod) now -= mod; while(now < 0) now += mod;}
long long fac[N], inv[N];
inline long long qpow(long long a, long long b)
{
	long long res = 1;
	while(b) {if(b & 1) res = res * a % mod; b >>= 1, a = a * a % mod;}
	return res;
}
inline long long C(int n, int m)
{
	if(n < m) return 0;
	return fac[n] * inv[m] % mod * inv[n - m] % mod;
}
inline void init_math()
{
	fac[0] = inv[0] = 1;
	for(int i = 1; i <= 10000; ++i) fac[i] = fac[i - 1] * i % mod;
	inv[10000] = qpow(fac[10000], mod - 2);
	for(int i = 9999; i >= 1; --i) inv[i] = inv[i + 1] * (i + 1) % mod;
}
int n, r[4], s[5], a[5], res, all; string str[4];
vector < int > f[N], g[3][N];

int main()
{
//	freopen("text.in", "r", stdin);
//	freopen("prog.out", "w", stdout);
	ios::sync_with_stdio(false);
	cin.tie(0), cout.tie(0);
	init_math();
	cin >> n;
	for(int i = 1; i <= 3; ++i)
		cin >> r[i] >> str[i], str[i] = ' ' + str[i];
	for(int i = 1; i <= n; ++i)
	{
		if(str[1][i] == str[2][i] && str[1][i] == str[3][i]) ++s[4];
		else if(str[1][i] != str[2][i] && str[1][i] != str[3][i]) ++s[1];
		else if(str[2][i] != str[1][i] && str[2][i] != str[3][i]) ++s[2];
		else if(str[3][i] != str[1][i] && str[3][i] != str[1][i]) ++s[3];
	}
	for(int i = 0; i <= s[4] + 1; ++i)
	{
		f[i].resize(s[1] + 2);
		for(int j = 0; j <= 2; ++j) g[j][i].resize(s[1] + 2);
	}
//	cerr << "S : " << s[1] << " " << s[2] << " " << s[3] << " " << s[4] << '\n';
//	for(a[2] = 0; a[2] <= s[2]; ++a[2])
//		for(a[3] = 0; a[3] <= s[3]; ++a[3])
//			for(a[4] = 0; a[4] <= s[4]; ++a[4])
//				for(a[1] = 0; a[1] <= s[1]; ++a[1])
//					if(a[1] + a[4] > r[1] - s[2] - s[3] + a[2] + a[3] && a[4] - a[1] > max(r[2] - s[1] - s[3] - a[2] + a[3], r[3] - s[1] - s[2] + a[2] - a[3]))
//						cerr << "OK " << a[2] << " " << a[3] << " " << a[4] << " " << a[1] << '\n';
	for(a[2] = 0; a[2] <= s[2]; ++a[2])
	{
		for(a[3] = 0; a[3] <= s[3]; ++a[3])
		{
			int lim[2] = {r[1] - s[2] - s[3] + a[2] + a[3], max(r[2] - s[1] - s[3] - a[2] + a[3], r[3] - s[1] - s[2] + a[2] - a[3])};
			int val = 1ll * C(s[2], a[2]) * C(s[3], a[3]) % mod;
			lim[0] = max(lim[0] + 1, 0);
			lim[1] = min(-lim[1] - 1, s[1]);
			if(lim[0] < lim[1])
			{
				Plus(g[0][0][lim[0]], val); Plus(g[1][0][lim[1]], val);
				Plus(g[2][0][lim[0] + 1], val), Plus(g[2][0][lim[1]], -val);
			}
			else
			{
				int d = (lim[0] - lim[1] + 1) / 2;
				d = max(d, lim[0] - s[1]), d = max(d, 0 - lim[1]);
				lim[0] -= d, lim[1] += d;
				lim[0] = max(0, lim[0]), lim[1] = min(lim[1], s[1]);
				if(d > s[4]) continue;
				if(lim[0] > lim[1]) continue;
				if(lim[0] == lim[1])
				{
					Plus(g[0][d][lim[0]], val);
					if(d + 1 <= s[4] && lim[1] + 1 <= s[1]) Plus(g[1][d + 1][lim[1] + 1], val);
				}
				else
				{
					Plus(g[0][d][lim[0]], val);
					Plus(g[1][d][lim[1]], val);
				}
			}
		}
	}
	for(int i = 0; i <= s[4]; ++i)
	{
		for(int j = 0; j <= s[1]; ++j)
		{
			f[i][j] = ((g[0][i][j] + g[1][i][j]) % mod + g[2][i][j]) % mod;
			if(i < s[4] && j > 0) Plus(g[0][i + 1][j - 1], g[0][i][j]);
			if(i < s[4] && j < s[1]) Plus(g[1][i + 1][j + 1], g[1][i][j]);
			if(j < s[1]) Plus(g[2][i][j + 1], g[2][i][j]);
		}
	}
	for(int i = 0; i < s[4]; ++i)
		for(int j = 0; j <= s[1]; ++j)
			Plus(f[i + 1][j], f[i][j]);
	for(int i = 0; i <= s[4]; ++i)
		for(int j = 0; j <= s[1]; ++j)
			Plus(res, 1ll * f[i][j] * C(s[4], i) % mod * C(s[1], j) % mod);
	all = 1; for(int i = 1; i <= n; ++i) all = all * 2 % mod;
	cout << (all - res + mod) % mod << '\n';
	return 0;
}
/*

*/
```
