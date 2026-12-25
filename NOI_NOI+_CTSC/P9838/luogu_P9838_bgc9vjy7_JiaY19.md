什么神秘暴搜题，考场上已经可以跑 $20$ 了，加个记忆化就过了。

### 思路

#### Subtask1 

考虑一个序列的权值是多少。

对每一个位置分别进行考虑。

容易得知包含第 $i$ 个位置的区间有 $i\times (n-i+1)$ 个。

那么只需要在乘上每个位置的权值。

那么对于 $n\le 10$，可以直接枚举全排列。

#### Subtask2

考虑 $k=2$ 怎么做。

容易发现，由于答案相同的排列很多，在 $n\ge 2$ 时，$k=2$ 与 $k=1$ 答案相同。

那么问题可以变为考虑 $k=1$ 怎么做。

由于要求的是最小的。

那么我们贪心的把权值更大的放在出现次数少的位置上去。

只需要一次排序即可。

#### Subtask3

考虑一个排列会有那些与它完全相同的排列。

由于 $f(x)$ 有很多相同的值，那么对于所有 $f(x)=i$ 的都可以随意调换位置。

可以计算出，在 $n\ge 30$ 时，最小的排列的次数已经远超过了 $10^{18}$。

所以对于 $n\in[10^5,10^6]$，答案必然与 $k=1$ 相同。

所以只需要套上 $\text{subtask2}$ 的做法即可。

#### Subtask3.5

考虑 $n\in[10,30]$ 怎么做。

有一种我考场上的做法。

由于对于所有 $f(x)=i$ 的都可以随意调换位置。

那么我们搜索每个位置的出现次数放入 $f(x)=i$ 所开的桶里。

搜出所有情况，并算出方案数。

这样就可以跑 $n\in[10,20]$。

但还是暴力分。

#### Subtask4

考虑上面的做法还能如何优化。

由于 $n$ 只有 $30$，那么对于一些尽管拥有略微不同的方案，答案也同样可能相同。

那么我们只要对于上面的做法对答案一维加个记忆化。

记 $dp_{i,j,k,l,r,s}$ 为 $f(x)=1$ 放了 $i$ 个位置的出现次数， $f(x)=1$ 放了 $i$ 个位置的出现次数， $f(x)=2$ 放了 $j$ 个位置的出现次数……最终的答案为 $s$。

这样就有节省了很多状态，可以跑 $n\in[10,30]$。

#### Subtask5

考虑优化 $\text{Subtask2}$ 的做法。

由于 $f(x)$ 的种类很少。

那么可以枚举 $f(x)$，算出 $f(x)=i$ 的方案数。

考虑每个位置的出现次数从小到大是多少。

两个 $1\times n$，两个 $2\times (n-1)$……

我们需要快速算出从 $l-r$ 的和。

可以转换为算前缀和。

对于两个的，我们先只算一个，最后再乘个 $2$，并对边界情况特殊处理。

那么我们现在变成了求 $\sum_{i=1}^l i\times (n-i+1)$。

有一个不需要思考的方法。

容易看出这个东西是一个低次多项式，通过尝试后发现是一个四次多项式。

那么直接拉插一下即可。

### Code

```cpp
#include <bits/stdc++.h>
using namespace std;

#define x first
#define y second
#define mp(x, y) make_pair(x, y)
#define fro(i, x, y) for(int i = (x);i <= (y);i++)
#define pre(i, x, y) for(int i = (x);i >= (y);i--)
#define dbg cerr << "Line " << __LINE__ << ": "
#define EVAL(x) #x " = " << (x)

typedef int64_t i64;
typedef uint32_t u32;
typedef uint64_t u64;
typedef __int128_t i128;
typedef __uint128_t u128;
typedef pair<int, int> PII;

bool ed;

const int N = 1000010;
const int mod = 998244353;

i64 n, m;

inline i64 lb(i64 x)
	{ return x&(-x); }
inline i64 f(i64 x)
	{ return 1+ __lg(lb(x)); }
inline i64 g(i64 x)
	{ return x * (n - x + 1); }
inline i64 gmod(i64 x)
	{ return x % mod * ((n - x + 1) % mod) % mod; }
inline void mo(i64 &x)
	{ x = (x % mod + mod) % mod; }
inline i64 pos(i64 x)
	{ i64 res = 1; while(x) res *= x, x--; return res; }

namespace subtask1
{
	i64 mx, q, s[N], dp[15][8][5][3][2][10000];
	inline void dfs(int a, int b, int c, int d, int e, int t)
	{
		int x = a + b + c + d + e + 1;
		if(x == n + 1 || !dp[a][b][c][d][e][t]) return;
		mx = max(mx, (i64)t);
		if(a != s[1]) dp[a + 1][b][c][d][e][t + g(x) * 1] += dp[a][b][c][d][e][t] * (s[1] - a);
		if(b != s[2]) dp[a][b + 1][c][d][e][t + g(x) * 2] += dp[a][b][c][d][e][t] * (s[2] - b);
		if(c != s[3]) dp[a][b][c + 1][d][e][t + g(x) * 3] += dp[a][b][c][d][e][t] * (s[3] - c);
		if(d != s[4]) dp[a][b][c][d + 1][e][t + g(x) * 4] += dp[a][b][c][d][e][t] * (s[4] - d);
		if(e != s[5]) dp[a][b][c][d][e + 1][t + g(x) * 5] += dp[a][b][c][d][e][t] * (s[5] - e);
	}
	inline void solve()
	{
		mx = 0;
		memset(dp, 0, sizeof dp);
		fro(i, 1, n) s[i] = 0;
		fro(i, 1, n) s[f(i)]++;
		dp[0][0][0][0][0][0] = 1;
		fro(i, 0, s[1]) fro(j, 0, s[2])
			fro(k, 0, s[3]) fro(l, 0, s[4])
				fro(r, 0, s[5]) fro(p, 0, 9999)
					dfs(i, j, k, l, r, p);
		fro(p, 0, 9999)
		{
			if(!dp[s[1]][s[2]][s[3]][s[4]][s[5]][p]) continue;
			if(m <= dp[s[1]][s[2]][s[3]][s[4]][s[5]][p])
				return cout << p << "\n", void();
			m -= dp[s[1]][s[2]][s[3]][s[4]][s[5]][p];
		}
	}
}
namespace subtask2
{
namespace Math
{
	i64 val[N], id[N], pw[N];
	inline i64 power(i64 x, i64 y = mod - 2, i64 z = mod)
	{
		i64 res = 1; x %= z;
		while(y)
		{
			if(y & 1) res = res * x % z;
			x = x * x % z, y /= 2;
		}
		return res;
	}
	inline i64 Largran(i64 *a, i64 *b, int n, i64 k)
	{
		i64 ans = 0;
		fro(i, 1, n)
		{
			i64 s1 = 1, s2 = 1;
			fro(j, 1, n) if(i != j)
				s1 = s1 * ((k - a[j]) % mod) % mod,
				s2 = s2 * ((a[i] - a[j]) % mod) % mod;
			ans = (ans + b[i] * s1 % mod * power(s2) % mod) % mod;
		}
		return (ans % mod + mod) % mod;
	}
	inline i64 ask(i64 l, i64 r)
	{
		if(l > r) return 0;
		i64 ls = (l + 1) / 2 - 1;
		i64 rs = (r + 0) / 2 - 0;
		i64 res = 0;
		if(l % 2 == 0) res -= gmod(ls + 1);
		if(r % 2 == 1) res += gmod(rs + 1);
		res += Largran(id, val, 10, rs) * 2;
		res -= Largran(id, val, 10, ls) * 2;
		return mo(res), res;
	}
	inline void solve()
	{
		pw[0] = 1;
		fro(i, 1, 10) val[i] = (gmod(i) + val[i - 1]) % mod;
		iota(id + 1, id + 11, 1);
		fro(i, 1, 61) pw[i] = pw[i - 1] * 2;
		i64 now = 0, ans = 0;
		pre(i, 61, 1)
		{
			i64 x = ((n - pw[i - 1])>>i) + 1;
			ans += ask(now + 1, now + x) * i, now += x, mo(ans);
		}
		cout << ans << "\n";
	}
}
	inline void solve() { Math::solve(); }
}

bool st;

signed main()
{
	ios::sync_with_stdio(0), cin.tie(0);
	double Mib = fabs((&ed-&st)/1048576.), Lim = 512;
	assert(Mib<=Lim), cerr << " Memory: " << Mib << "\n";
	int t; cin >> t;
	while(t--)
	{
		cin >> n >> m;
		if(n <= 28) subtask1::solve();
		else        subtask2::solve();
	}
	return 0;
}
```
