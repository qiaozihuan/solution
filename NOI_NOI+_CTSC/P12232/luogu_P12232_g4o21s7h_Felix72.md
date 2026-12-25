注意此题解中 $F, G$ 的定义不同于题面。

给定集合幂级数 $G(x)$，求 $F(x)$ 使得 $F(x)G(x) = 1$。

对于空集，有 $[x^\emptyset]F(x) \times [x^\emptyset]G(x) = 1$；

对于非空集合 $S$，有 $\sum_{T \subseteq S} [x^T]F(x) [x^{S - T}]G(x) = 0$。

对上式移项得 $\sum_{T \subset S} [x^T]F(x) [x^{S - T}]G(x) = -[x^S]F(x)[x^\emptyset]G(x)$。

这是半在线卷积的形式，按照 $|S| : 0 \to n$ 枚举 $|S|$ 依次贡献到后面即可。

注意有一步乘 $-[x^\emptyset]F(x)$ 的操作可以直接在 FMT 之后的 $F(x)$ 上面进行。这是因为 FMT 后的 $[x^S]FMT(F(x))$ 是原来 $T \sub S$ 的 $[x^T]F(T)$ 经过一些加加减减得到的结果，这是满足乘法分配律的。这个优化可以减小不少常数。

```cpp
/* 省选：2026.3.7 */
/* Hatsune Miku x Kasane Teto */
#include <bits/stdc++.h>
#define lowbit(x) ((x) & (-(x)))
using namespace std;

const int N = 20, mod = 998244353;
inline void Plus(long long &now, long long add)
{now = (now + add) % mod;}
inline long long qpow(long long a, long long b)
{
	long long ans = 1;
	while(b)
	{
		if(b & 1) ans = ans * a % mod;
		b >>= 1, a = a * a % mod;
	}
	return ans;
}
int n, pcnt[1 << N]; long long f[N + 1][1 << N], g[N + 1][1 << N];
inline void FMT(long long *f, int n, int type)
{
    type = (type + mod) % mod;
	for(int i = 1; i <= n; ++i)
		for(int j = 0; j < (1 << n); j += (1 << i))
			for(int k = j; k < j + (1 << (i - 1)); ++k)
				Plus(f[k + (1 << (i - 1))], f[k] * type % mod);
}

int main()
{
//	freopen("text.in", "r", stdin);
//	freopen("prog.out", "w", stdout);
	ios::sync_with_stdio(false);
	cin.tie(0), cout.tie(0);
	cin >> n;
	for(int i = 1; i < (1 << n); ++i) pcnt[i] = pcnt[i - lowbit(i)] + 1;
	for(int i = 0; i < (1 << n); ++i) cin >> g[pcnt[i]][i];
	
	// 预先做 FMT 
	for(int i = 0; i <= n; ++i) FMT(g[i], n, 1);
	// 赋初始值 f[0] = 1 / g[0]
	f[0][0] = qpow(g[0][0], mod - 2); FMT(f[0], n, 1);
	long long neg_f0 = mod - f[0][0];
	for(int i = 0; i <= n; ++i)
	{
		// 求解 |S| = i 的 f[S] 
		if(i)
		{
			for(int j = 0; j < (1 << n); ++j)
				f[i][j] = f[i][j] * neg_f0 % mod;
		}
		for(int j = i + 1; j <= n; ++j)
			for(int k = 0; k < (1 << n); ++k)
				Plus(f[j][k], f[i][k] * g[j - i][k] % mod);
	}
	// IFMT 计算真实 f 值 
	for(int i = 0; i <= n; ++i) FMT(f[i], n, -1);
	
	for(int i = 0; i < (1 << n); ++i) cout << f[pcnt[i]][i] << " "; cout << '\n';
	return 0;
}
/*

*/
```
