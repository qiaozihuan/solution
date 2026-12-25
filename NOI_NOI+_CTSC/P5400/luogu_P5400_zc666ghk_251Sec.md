肯定要先容斥，钦定 $i$ 个位置极大。如果要求一个点比另一个点大，就称它管辖这个点。

然后发现不会算方案数了，因为被钦定的点的管辖范围有交，这就很难搞。接下来是本题关键的一步：考虑有序地钦定这 $i$ 个位置，并规定每个位置的值比上一个大，这样每个位置的管辖范围是，和它某一维相同的点里**不在上一个点管辖范围内的部分**，拼上上一个点的管辖范围。这样一个点向它管辖的点连边之后就形成了森林，只需要对它的拓扑序计数，这个很简单啊，只有被钦定的点的子树大小不是 $1$，推一下式子就是 $(nml)!\prod_{j=1}^i \frac{1}{nml-(n-j)(m-j)(l-j)}$。那么概率就是 $n^{\underline i}m^{\underline i}l^{\underline i}\prod_{j=1}^i \frac{1}{nml-(n-j)(m-j)(l-j)}$，直接算就好了，需要离线线性求逆元。

```cpp
#include <bits/stdc++.h>
using namespace std;
typedef long long ll;
const int P = 998244353, N = 5e6;
int T, n, m, l, k;
ll fac[N + 5], ifac[N + 5], f[N + 5], g[N + 5], h[N + 5];
ll QPow(ll a, ll b) {
	ll res = 1;
	for (; b; b >>= 1, a = a * a % P) if (b & 1) res = res * a % P;
	return res;
}
ll A(int n, int m) { return fac[n] * ifac[n - m] % P; }
ll C(int n, int m) { return A(n, m) * ifac[m] % P; }
int main() {
	fac[0] = 1;
	for (int i = 1; i <= N; i++) fac[i] = fac[i - 1] * i % P;
	ifac[N] = QPow(fac[N], P - 2);
	for (int i = N; i; i--) ifac[i - 1] = ifac[i] * i % P;
	scanf("%d", &T);
	while (T--) {
		scanf("%d%d%d%d", &n, &m, &l, &k);
		ll ans = 0, pr = 1;
		int L = min({ n, m, l });
		for (int i = 1; i <= L; i++) f[i] = 1ll * n * m % P * l % P - 1ll * (n - i) % P * (m - i) % P * (l - i) % P;
		g[0] = 1;
		for (int i = 1; i <= L; i++) g[i] = g[i - 1] * f[i] % P;
		h[L] = QPow(g[L], P - 2);
		for (int i = L; i; i--) h[i - 1] = h[i] * f[i] % P;
		for (int i = 1; i <= L; i++) h[i] = h[i] * g[i - 1] % P;
		for (int i = 1; i <= L; i++) {
			pr = pr * h[i] % P;
			if (i >= k) ans += (((i - k) & 1) ? P - 1 : 1) * A(n, i) % P * A(m, i) % P * A(l, i) % P * C(i, k) % P * pr % P;
		}
		printf("%lld\n", (ans % P + P) % P);
	}
	return 0;
}
```
