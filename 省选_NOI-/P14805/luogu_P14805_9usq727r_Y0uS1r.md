这道题的意思就是有 $n$ 个数 $a_i$，长度为 $m$ 的序列，序列里每个位置 $i$ 等概率变成 $\frac{a_j}{d_i},\forall 1\leq j\leq n$，求中位数的期望。

我们考虑对所有的 $\frac{a_j}{d_i}$ **排序**，然后**枚举**中位数。设该中位数 $=\frac{a_j}{d_i}$。那么我们需要有 $\frac{m-1}{2}$ 个位置 $\leq \frac{a_j}{d_i}$。我们可以轻易的统计出每个位置 $k\neq i$ 使得 $\frac{a_l}{d_k}\leq \frac{a_j}{d_i}$ 的 $l$ 个数，设其为 $b_k$。这样我们就可以做一个背包，每一个位置选的方案数是 $b_k$，不选的方案数是 $n-b_k$，总方案数是 $[x^{\frac{m-1}{2}}]\prod\limits_{k\neq i}(n-b_k+b_kx)$。直接做显然是四次方的，但是我们考虑由于我们排序了，每次至多有一个位置的 $b$ 增加 $1$，所以我们直接退掉这个位置原来的二项式，再卷上新的，这样就是 $O(nm^2)$ 的了。
:::success[code]
```cpp
#include <bits/stdc++.h>
using namespace std;
const int N = 505, p = 1e9 + 7;
typedef long long ll; int n, m; ll b[N], a[N], d[N], fac[N], inv[N], pw[N][N], f[N], g[N];
ll qpow(ll a, ll b) { ll ret = 1; for(; b; b >>= 1, a = a * a % p) if(b&1) ret = ret * a % p; return ret; }
ll C(int n, int m) { return fac[n] * inv[m] % p * inv[n-m] % p; }
struct Node { int i, j; } ;
bool cmp(Node x, Node y) { return a[x.i] * d[y.j] < a[y.i] * d[x.j]; }
int main() {
	scanf("%d%d", &n, &m); for(int i = 1; i <= n; i++) scanf("%lld", &a[i]), a[i] = abs(a[i]);
	for(int i = 1; i <= m; i++) scanf("%lld", &d[i]);
	fac[0] = 1; for(int i = 1; i <= m; i++) fac[i] = fac[i-1] * i % p;
	pw[0][0] = 1; for(int i = 1; i <= n; i++) { pw[i][0] = 1; for(int j = 1; j <= m; j++) pw[i][j] = pw[i][j-1] * i % p; }
	inv[m] = qpow(fac[m], p - 2); for(int i = m - 1; i >= 0; i--) inv[i] = inv[i+1] * (i + 1) % p;
	vector <Node> v; for(int i = 1; i <= n; i++) for(int j = 1; j <= m; j++) v.push_back({i, j}); sort(v.begin(), v.end(), cmp);
	ll ans = 0; f[0] = qpow(n, m);
	for(int x = 0; x < v.size(); x++) {
		auto o = v[x]; int i = o.j; ll r = f[m], inv = qpow(b[i], p - 2);
		if (b[i] == 0) {
            ll inv_n = qpow(n, p - 2);
            for(int j = 0; j <= m; j++) g[j] = f[j] * inv_n % p;
        }
		else {
			for(int j = m - 1; j >= 0; j--)
				g[j] = inv * r % p, r = (f[j] - (n - b[i]) * g[j] % p) % p;
		}
		b[i]++;
		for(int j = 0; j <= m; j++) f[j] = 0;
		for(int j = 0; j < m; j++) (f[j+1] += g[j] * b[i] % p) %= p, (f[j] += g[j] * (n - b[i]) % p) %= p;
		(ans += a[o.i] * qpow(d[i], p - 2) % p * g[m/2] % p) %= p;
	}
	printf("%lld\n", (ans + p) % p * qpow(qpow(n, m), p - 2) % p);
	return 0;
}
```
