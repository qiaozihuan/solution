有一个很自然的想法，就是去二分斜率，然后数直线下整点个数即可。如果这个直线的斜率是有理数，相当于一个类欧问题，可以 $\mathcal{O}(\log n)$ 做掉。

所以问题变为在有理数上做二分。改为在 Stern-Brocot Tree 上二分即可。具体地，假设当前区间是 $[a/b,c/d]$，我们取 $(a+c)/(b+d)$ 进行 check。如果小了，说明要往右边靠，再二分一个 $t$ 跳到 $(a+tc)/(b+td)$。往左的话同理。总时间复杂度 $\mathcal{O}(q\log^3 n)$。

还可以可以做到 $\mathcal{O}(q\log^2 n)$。具体地，我们的思路是搞出一个全局平衡的东西。可以发现，如果走 $k$ 步能用 $\mathcal{O}(\log k)$ 的复杂度搞出来，那么总复杂度就变成了 $\mathcal{O}(\sum\log k)=\mathcal{O}(\log\prod k)$，根据分子分母走 $t$ 步翻 $t$ 倍的性质，这是 $\mathcal{O}(\log n)$ 的。于是考虑倍增，先找到 $k$ 的二进制下最高位，再把所有位确定出来，总复杂度即为 $\mathcal{O}(q\log^2n)$。

```cpp
#include <bits/stdc++.h>

using namespace std;

typedef long long ll;

const int inf = 1e9;

ll floor_sum(ll n, ll a, ll b, ll c) {
	if (n < 0) return 0; 
	if (!a) return b / c * (n + 1);
	if (a >= c || b >= c) {
		ll x = a / c * n * (n + 1) >> 1;
		ll y = b / c * (n + 1);
		return x + y + floor_sum(n, a % c, b % c, c);
	}
	ll m = (a * n + b) / c;
	return n * m - floor_sum(m - 1, c, c - b - 1, a);
}

int n, m, q; ll tot;

inline 
ll calc(ll a, ll b) {
	if (a * m > n * b) {
		ll t = n * b / a;
		return floor_sum(t, a, 0, b) + (m - t) * n + m + 1;
	}
	return floor_sum(m, a, 0, b) + m + 1;
}

int main() {
	scanf("%d%d%d", &n, &m, &q);
	tot = (ll)n * m, --n, --m;
	for (ll x; q--; ) {
		scanf("%lld", &x), ++x;
		if (x <= m + 1) { printf("1 %lld\n", x); continue; }
		if (x + n > tot) { printf("%lld 1\n", n + 1 - (tot - x)); continue; }
		int a = 0, b = 1, c = 1, d = 0;
		for (; ; ) {
			int p = a + c, q = b + d;
			if (p > n || q > m) break;
			if (calc(p, q) < x) {
				int k = 1;
				for (; ; ) {
					if (a + k * c * 2 > n || b + k * d * 2 > m) break;
					if (calc(a + k * c * 2, b + k * d * 2) >= x) break;
					k <<= 1;
				}
				a += k * c, b += k * d;
				for (; k >>= 1; ) {
					if (a + k * c > n || b + k * d > m) continue;
					if (calc(a + k * c, b + k * d) < x) a += k * c, b += k * d;
				}
			} else {
				int k = 1;
				for (; ; ) {
					if (c + k * a * 2 > n || d + k * b * 2 > m) break;
					if (calc(c + k * a * 2, d + k * b * 2) < x) break;
					k <<= 1;
				}
				c += k * a, d += k * b;
				for (; k >>= 1; ) {
					if (c + k * a > n || d + k * b > m) continue;
					if (calc(c + k * a, d + k * b) >= x) c += k * a, d += k * b;
				}
			}
		}
		int cnt = calc(c, d) - x, t = min(n / c, m / d);
		printf("%d %d\n", c * (t - cnt) + 1, d * (t - cnt) + 1);
	}
}
```
