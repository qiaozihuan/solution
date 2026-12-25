节选自我的 [[字符串] Border 和回文前后缀的性质、维护和运用](https://www.luogu.com.cn/article/96hy0bja)。里面有这篇题解所用性质的证明，建议阅读。

> 求 $n \ (\leq 2 \times 10^5)$ 长度随机生成的字符串包含给定字符串 $s$ 的概率。

### Part A

令 $f_i$ 表示 $[i - |s| + 1, i]$ 这些字符恰好是 $s$，且前面从来没有出现 $s$ 的方案数，不难容斥做到 $O(n^2)$。

### Part B

你把代码写出来就能知道，刚刚容斥的瓶颈是枚举 $border$，但是它们构成了 $O(\log |s|)$ 个等差数列，因此记 $O(\log |s|)$ 份前缀和就能优化了。

### Part C

```cpp
/* Good Game, Well Play. */
#include <bits/stdc++.h>
#define lowbit(x) ((x) & (-(x)))
using namespace std;

const int N = 200010, mod = 998244353;
inline long long qpow(long long a, long long b)
{long long res = 1; while(b) {if(b & 1) res = res * a % mod; b >>= 1, a = a * a % mod;} return res;}
int n, k, m, s[N], nxt[N], w[N], wn; long long f[N], pw[N], pwi[N];
inline void get(int len) {if(!len) return ; w[++wn] = m - len, get(nxt[len]);}

long long p[110][N];
struct Seq {int x, d, lim;} seq[110]; int sn;
inline long long S(int id, int l, int r)
{if(r <= 0) return 0; l = max(l, 0); return (p[id][r] - p[id][l] + mod) % mod;}

int main()
{
//	freopen("text.in", "r", stdin);
//	freopen("prog.out", "w", stdout);
	ios::sync_with_stdio(false);
	cin.tie(0), cout.tie(0);
	cin >> n >> k >> m;
	for(int i = 1; i <= m; ++i) cin >> s[i];
	pw[0] = 1; for(int i = 1; i <= n; ++i) pw[i] = pw[i - 1] * k % mod;
	pwi[0] = 1; for(int i = 1, iv = qpow(k, mod - 2); i <= n; ++i) pwi[i] = pwi[i - 1] * iv % mod;
	for(int i = 2; i <= m; ++i)
	{
		nxt[i] = nxt[i - 1];
		while(nxt[i] && s[nxt[i] + 1] != s[i]) nxt[i] = nxt[nxt[i]];
		if(s[nxt[i] + 1] == s[i]) ++nxt[i];
	}
	get(nxt[m]);
	for(int l = 1; l <= wn; ++l)
	{
		int r = l + 1;
		if(l == wn) seq[++sn] = {w[l], 1, 0};
		else
		{
			while(r < wn && w[r + 1] - w[r] == w[r] - w[r - 1]) ++r;
			seq[++sn] = {w[l], w[l + 1] - w[l], r - l}; l = r;
		}
	}
	for(int i = m; i <= n; ++i)
	{
		f[i] = pw[i - m];
		f[i] = (f[i] - p[0][i - m] * pw[i - m] % mod + mod) % mod;
		for(int j = 1; j <= sn; ++j)
			f[i] = (f[i] - S(j, i - seq[j].x - seq[j].d * (seq[j].lim + 1), i - seq[j].x) + mod) % mod;
			
		p[0][i] = (p[0][i - 1] + f[i] * pwi[i]) % mod;
		for(int j = 1; j <= sn; ++j) p[j][i] = (p[j][max(0, i - seq[j].d)] + f[i]) % mod;
	}
	long long res = 0;
	for(int i = m; i <= n; ++i) res = (res + f[i] * pw[n - i]) % mod;
	cout << res * qpow(pwi[1], n) % mod << '\n';
	return 0;
}
/*

*/
```
