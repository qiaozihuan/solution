题目中保证了 $m$ 是一个奇质数 $p$ 的正整数次幂，已就意味着 $m$ 一定存在原根。设这个原根为 $g$。

众所周知，乘法可以通过原根转化为加法。这里我们再设 $a,b$ 分别为最小的正整数满足 $g^a \equiv x \pmod m, g^b \equiv y \pmod m$。

题目中的条件也就化为了存在正整数 $q$，满足 $pa \equiv b \pmod {\varphi(m)}$。根据裴蜀定理，等价于 $(a,\varphi(m)) \mid b$，显然可化为 $(a,\varphi(m)) \mid (b,\varphi(m))$。

又众所周知的是，$\delta_m(x)=\varphi(m)/(a,\varphi(m)),\delta_m(y)=\varphi(m)/(b,\varphi(m))$，所以我们只需要判断是否有 $\delta_m(y) \mid \delta_m(x)$ 即可。

关于快速求阶，用 Pollard-Rho 分解 $\varphi(m)$ 的质因数，然后依次确定每一个质因数上的指数即可。

```cpp
#include <bits/stdc++.h>
#define ll long long
using namespace std;
int c[15];
ll maxn;
const __int128 ONE = 1;
inline ll ksm(ll p, ll q, ll mod) {
	if (q == 1) return p;
	if (q == 0) return 1;
	if (q & 1) return ONE * p * ksm(ONE * p * p % mod, q >> 1, mod) % mod;
	return ksm(ONE * p * p % mod, q >> 1, mod);
}
bool check(ll p, ll u, ll s, ll q) {
	ll get = ksm(q, u, p);
	if (get == 1) return 1;
	int t = 1;
	while (t <= s) {
		if ((get == p - 1)) break;
		get = ONE * get * get % p;
		t++;
	}
	if (t > s) return 0;
	return 1;
}
ll gcd(ll p, ll q) {
	if (!q) return p;
	return gcd(q, p % q);
}
bool miller_rabin(ll p) {
	if (p < 3 || !(p & 1)) return (p == 2);
	if (p <= 40) {
		for (int i = 0; i <= 11; i++) if (c[i] == p) return 1;
		return 0;
	}
	ll u = p - 1, s = 0;
	while (!(u & 1)) {
		u >>= 1;
		s++;
	}
	for (int i = 0; i <= 11; i++) {
		if (!check(p, u, s, c[i])) return 0;
	}
	return 1;
}
inline ll f(ll p, ll q, ll mod) {
	return (ONE * p * p + q) % mod;
}
inline ll aabs(ll p) {
	if (p < 0) return -p;
	return p;
}
inline ll PR(ll p) {
	if (p == 4) return 2;
	ll t = 0, c = rand() % (p - 3) + 3, s = rand() % (p - 3) + 3;
	t = s;
	int step = 0, goal = 1;
	ll val = 1;
	s = f(s, c, p), t = f(f(t, c, p), c, p);
	for (goal = 1; s != t; goal = min(goal << 1, 128)) {
		val = 1;
		for (step = 1; step <= goal; ++step) {
			val = ONE * val * aabs(t - s) % p;
			if (!val) break;
			s = f(s, c, p), t = f(f(t, c, p), c, p);
		}
		ll d = __gcd(val, p);
		if (d != 1) return d;
	}
	return p;
}
ll a[1005], cnt, b[1005];
void fac(ll p) {
	if (miller_rabin(p) || p == 1) {
		a[++cnt] = p;
		return;
	}
	ll q = PR(p);
	while (q >= p) {
		q = PR(p);
	}
	while (!(p % q)) {
		p /= q;
	}
	fac(p), fac(q);
}
ll n, t;
signed main() {
	ios::sync_with_stdio(0);
	cin.tie(0);
	cout.tie(0);
	srand((unsigned int)time(0));
	c[0] = 2;
	c[1] = 3;
	c[2] = 5;
	c[3] = 7;
	c[4] = 11;
	c[5] = 13;
	c[6] = 17;
	c[7] = 19;
	c[8] = 23;
	c[9] = 29;
	c[10] = 31;
	c[11] = 37;
	ll p, q;
	cin >> n >> t;
	fac(n);
	sort(a + 1, a + cnt + 1);
	ll m = n / a[cnt] * (a[cnt] - 1);
	cnt = 0;
	fac(m);
	sort(a + 1, a + cnt + 1);
	cnt = unique(a + 1, a + cnt + 1) - a - 1;
	ll op = m;
	for (int i = 1; i <= cnt; i++) {
		if (a[i] == 1) continue;
		while (op % a[i] == 0) {
			b[i]++, op /= a[i];
		}
	}
	while (t--) {
		cin >> p >> q;
		ll ans = 1, aans = 1;
		for (int i = 1; i <= cnt; i++) {
			ll op = m / a[i];
			for (int j = b[i] - 1; j >= 0; j--, op /= a[i]) {
				if (ksm(p, op, n) != 1) {
					for (int k = 1; k <= j + 1; k++) ans *= a[i];
					break;
				}
			}
		}
		for (int i = 1; i <= cnt; i++) {
			ll op = m / a[i];
			for (int j = b[i] - 1; j >= 0; j--, op /= a[i]) {
				if (ksm(q, op, n) != 1) {
					for (int k = 1; k <= j + 1; k++) aans *= a[i];
					break;
				}
			}
		}
		if (ans % aans == 0) {
			cout << "Yes\n";
		} else {
			cout << "No\n";
		}
	}
}
```
