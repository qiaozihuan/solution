~~来发最劣解题解！~~

看到 $\gcd$ 考虑对每个素因子分别统计答案。直接莫队是 $\mathcal O(n\sqrt q\log V)$ 的，不太能过。

遂考虑根号分治。对于 $\le\sqrt V$ 的素数，一共有 $\mathcal O\left(\dfrac{\sqrt V}{\log V}\right)$ 个。对于每个素数 $p$，首先以 $\mathcal O(n\log V)$ 的代价预处理出 $\text{sum}_{i,j}$ 表示有多少个 $1\leq k\leq i$ 满足 $p^j\mid a_k$ 且 $p^{j+1}\nmid a_k$。每次询问可以通过后缀和 $\mathcal O(\log V)$ 求出 $p$ 对这次询问的贡献，然后快速幂即可，这一部分复杂度是 $\mathcal O((n+q)\sqrt V)$ 的。

对于 $>\sqrt V$ 的素数，每个 $a_i$ 最多只会有一个这样的因子，直接莫队即可。

$n,q,V$ 同级，总复杂度为 $\mathcal O(n\sqrt n)$。
```cpp
#include <bits/stdc++.h>
using namespace std;
#define il inline
typedef long long ll;
const int N = 100005, mod = 998244353, B = 320, len = 317;
int n, m, a[N], blk[N], tot, pri[N], fac[N], inv[N], ans[N], sum[N][17], son[N], tmp[N], itmp[N], now = 1;
struct query { int id, l, r; } q[N];
il bool cmp(const query &a, const query &b) { return blk[a.l] == blk[b.l] ? ((blk[a.l] & 1) ? a.r < b.r : a.r > b.r) : a.l < b.l; }
il int qpow(int a, ll b) {
	int c = 1;
	while (b) {
		if (b & 1) c = (ll)c * a % mod;
		a = (ll)a * a % mod, b >>= 1;
	}
	return c;
}
il void sieve(int n) {
	fac[1] = 1;
	for (int i = 2; i <= n; i++) {
		if (!fac[i]) pri[++tot] = i, fac[i] = i, inv[i] = qpow(i, mod - 2);
		for (int j = 1; j <= tot && i * pri[j] <= n; j++) {
			fac[i * pri[j]] = pri[j];
			if (!(i % pri[j])) break;
		}
	}
}
il void add(int x) { if (x) now = (ll)now * tmp[x] % mod, tmp[x] = (ll)tmp[x] * x % mod, itmp[x] = (ll)itmp[x] * inv[x] % mod; }
il void del(int x) { if (x) tmp[x] = (ll)tmp[x] * inv[x] % mod, itmp[x] = (ll)itmp[x] * x % mod, now = (ll)now * itmp[x] % mod; }
int main() {
//	freopen("qwq.in", "r", stdin);
//	freopen("qwq.out", "w", stdout);
	ios::sync_with_stdio(0);
	cin.tie(0), cout.tie(0);
	cin >> n >> m;
	for (int i = 1; i <= n; i++) cin >> a[i];
	for (int i = 1; i <= m; i++) cin >> q[i].l >> q[i].r, q[i].id = i, ans[i] = 1;
	sieve(1e5);
	ll ps;
	for (int i = 1, x, t, l, r, s; pri[i] <= B; i++) {
		const int p = pri[i];
		for (int j = 1; j <= n; j++) {
			memcpy(sum[j], sum[j - 1], sizeof(sum[j]));
			x = a[j], t = 0;
			while (!(x % p)) x /= p, t++;
			sum[j][t]++;
		}
		for (int j = 1; j <= m; j++) {
			l = q[j].l, r = q[j].r, ps = s = 0;
			for (int t = 16; t; t--) x = sum[r][t] - sum[l - 1][t], ps += ((ll)s * x + ((ll)x * (x - 1) >> 1)) * t, s += x;
			ans[j] = (ll)ans[j] * qpow(p, ps % (mod - 1)) % mod;
		}
	}
	for (int i = 1, x; i <= n; i++) {
		x = a[i];
		while (x != fac[x]) x /= fac[x];
		if (x > B) son[i] = x;
	}
	for (int i = 1; i <= tot; i++) tmp[pri[i]] = itmp[pri[i]] = 1;
	for (int i = 1; i <= n; i++) blk[i] = (i - 1) / len + 1;
	sort(q + 1, q + 1 + m, cmp);
	for (int i = 1, l = 1, r = 0; i <= m; i++) {
		while (l > q[i].l) add(son[--l]);
		while (r < q[i].r) add(son[++r]);
		while (l < q[i].l) del(son[l++]);
		while (r > q[i].r) del(son[r--]);
		ans[q[i].id] = (ll)ans[q[i].id] * now % mod;
	}
	for (int i = 1; i <= m; i++) cout << ans[i] << '\n';
}
```
