没打这场比赛，赛后看了眼这个题，欸我怎么秒了。现在 S T4 都这么简单了吗。

也许是双倍经验：ARC160F。

---

考虑如何刻画一个数列是否能被排序。不妨取一个阈值 $x$，判断是否最终所有 $> x$ 的数都在 $\le x$ 的数右边。只要对于所有 $x \in [0,V]$ 都满足条件，那么这个序列就是排好序的。

我们对于所有 $x$，令 $>x$ 的数为 $1$，$\le x$ 的数为 $0$，这样就把一个数列映射到了若干 $01$ 串 $s_{0..V}$。其中 $s_0$ 为 $n$ 个 $1$，$s_V$ 为 $n$ 个 $0$，且 $s_{i}$ 由 $s_{i-1}$ 把若干（可能零个） $1$ 修改成 $0$ 得到。可以发现满足这几个条件的 $s_{0..V}$ 都可以映射回唯一的原数列。一个数列能被排序当且仅当所有这些 $01$ 串都能被排序。

我们可以暴力 $O(2^nm)$ 求出每个 $01$ 串是否能被排序。现在问题变成了对合法的 $s_{0..V}$ 计数。因为 $s_0$ 是固定的，所以方便起见下面直接对 $s_{1..V}$ 计数。

发现对于一个 $s_{1..V}$，其中不同的 $01$ 串只有不超过 $n$ 个。想到设 DP $f(i,j)$ 为，钦定 $s$ 序列互不相同，当前序列末尾的 $01$ 串为 $i$，目前序列里有 $j$ 个 $01$ 串的方案数。只要求出这个就容易用组合数计算最终答案。

暴力求 $f$ 是 $O(3^nn)$ 的。发现瓶颈实际上在于求子集和，于是直接上高维前缀和就变成 $O(2^nn^2)$ 了。总复杂度 $O(2^nm+2^nn^2)$。

```cpp
#include <bits/stdc++.h>
using namespace std;
typedef long long ll;
const int P = 1e9 + 7;
int n, m, V, g[300005];
ll f[20][300005], tf[300005];
void FWT(ll *a, int tp) {
	for (int w = 1; w < (1 << n); w <<= 1) {
		for (int i = 0; i < (1 << n); i += (w << 1)) {
			for (int j = 0; j < w; j++) {
				ll x = a[i + j], y = a[i + j + w];
				a[i + j + w] = (x * tp + y + P) % P;
			}
		}
	}
}
bool IsSorted(int i) {
	int c = n - __builtin_popcount(i);
	for (int j = 0; j < c; j++) if (g[i] >> j & 1) return false;
	return true;
}
ll QPow(ll a, ll b) {
	ll res = 1;
	for (; b; b >>= 1, a = a * a % P) if (b & 1) res = res * a % P;
	return res;
}
ll iv[20];
ll C(int x) {
	ll res = 1;
	for (int i = V; i >= V - x + 1; i--) res = res * i % P;
	return res * iv[x] % P;
}
int main() {
	scanf("%d%d%d", &n, &V, &m);
	iv[0] = 1;
	for (int i = 1; i <= n; i++) iv[i] = iv[i - 1] * QPow(i, P - 2) % P;
	for (int i = 0; i < (1 << n); i++) g[i] = i;
	while (m--) {
		int p, q; scanf("%d%d", &p, &q);
		p--, q--;
		for (int i = 0; i < (1 << n); i++) {
			if ((g[i] >> p & 1) && !(g[i] >> q & 1)) g[i] ^= (1 << p) | (1 << q);
		}
	}
	f[0][0] = 1;
	for (int i = 1; i <= n; i++) {
		memcpy(tf, f[i - 1], sizeof(tf));
		FWT(tf, 1);
		for (int j = 0; j < (1 << n); j++) {
			if (!IsSorted(j)) continue;
			f[i][j] = (tf[j] - f[i - 1][j] + P) % P;
		}
	}
	ll ans = 0;
	for (int i = 1; i <= n; i++) ans += C(i) * f[i][(1 << n) - 1] % P;
	printf("%lld\n", ans % P);
	return 0;
}
```
