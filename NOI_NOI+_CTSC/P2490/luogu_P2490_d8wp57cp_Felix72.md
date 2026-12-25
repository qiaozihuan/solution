考虑如下 k-nim 模型：

> 有 $n$ 堆石子，每次可以从**至多 $k$ 堆**石子中任意取出石子，无法操作者失败。

有 nim 游戏的扩展定理：

先手必败当且仅当把所有石子数量写为二进制数，每一位都恰好有 $x(k + 1)$ 个数满足该位是 $1$（$x \in \mathbb{Z}$）。

**为方便讨论 $k + 1$ 的倍数，以下讨论的数域均 $\bmod (k + 1)$**。证明如下：

当处于先手必败状态时，一个人做操作至少改变 $1$ 位，而对于每一位满足该位是 $1$ 的数量绝对值至多改变 $k$ ，不可能仍为 $0$，因此必然进入先手必胜状态。

反之，我们重复找数量不等于 $0$ 的最高位，设这个数量是 $x$。如果有 $r$ 个数在当前位可以随便改，且这 $r$ 个数足够把 $x \to 0$（减去 $x$ 或者加上 $k - x$），就直接操作；否则再找其他当前位是 $1$ 的数。这一定能找到，因为至少有 $x$ 个这样的数，其中一些在 $r$ 个数里，剩下的就在外面。这样 $r$ 的值也会增加，且不超过 $k$。转到下一位继续做即可。

因此我们定义状态 $f_{cnt，0/1}$ 表示 $cnt$ 个石子满足先手必败/必胜的状态数，逐位背包就行了，复杂度是 $O(nk\log n)$。

```cpp
 /* NE_Cat 4.1 */
#include <bits/stdc++.h>
#define lowbit(x) ((x) & (-(x)))
using namespace std;

const int N = 20010, K = 110, mod = 1e9 + 7;
inline void Plus(long long &now, long long add) {now += add; while(now >= mod) now -= mod;}
int n, k, d; long long f[N][2], g[N][2], res;

long long fac[N], inv[N];
inline long long C(int n, int m)
{return fac[n] * inv[m] % mod * inv[n - m] % mod;}
inline long long qpow(long long a, long long b)
{
	long long res = 1;
	while(b) {if(b & 1) res = res * a % mod; b >>= 1, a = a * a % mod;}
	return res;
}
inline void init_math()
{
	fac[0] = inv[0] = 1;
	for(int i = 1; i <= 20000; ++i) fac[i] = fac[i - 1] * i % mod;
	inv[20000] = qpow(fac[20000], mod - 2);
	for(int i = 19999; i >= 1; --i) inv[i] = inv[i + 1] * (i + 1) % mod;
}

int main()
{
//	freopen("text.in", "r", stdin);
//	freopen("prog.out", "w", stdout);
	ios::sync_with_stdio(false);
	cin.tie(0), cout.tie(0);
	init_math();
	cin >> n >> k >> d; k /= 2;
	f[0][0] = 1;
	for(int i = 0; (1 << i) <= n; ++i)
	{
		memcpy(g, f, sizeof(g));
		memset(f, 0, sizeof(f));
		for(int j = n; j >= 0; --j)
		{
			for(int cnt = 0; cnt <= k && cnt * (1 << i) <= j; ++cnt)
			{
				if(cnt % (d + 1) == 0)
				{
					Plus(f[j][0], g[j - cnt * (1 << i)][0] * C(k, cnt) % mod);
					Plus(f[j][1], g[j - cnt * (1 << i)][1] * C(k, cnt) % mod);
				}
				else
				{
					Plus(f[j][1], (g[j - cnt * (1 << i)][0] + g[j - cnt * (1 << i)][1]) * C(k, cnt) % mod);
				}
			}
		}
	}
	for(int i = 0; i + 2 * k <= n; ++i)
		Plus(res, C(n - (i + 2 * k) + k, k) * f[i][1] % mod);
	cout << res << '\n';
	return 0;
}
/*

*/
```
