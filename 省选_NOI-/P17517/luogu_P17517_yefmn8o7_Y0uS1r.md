喜报：赛时第一步就错了。

先化成 $\sum\limits_{b=1}^{\sqrt{n}}\sum\limits_{a=1}^{\lfloor\frac{n}{b^2}\rfloor} a\lvert \mu(a)\rvert$。

我们先研究 $\lvert\mu(a)\rvert$。令 $a=x^2y$，其中 $y$ 不含平方因子。那么

$$\begin{aligned}
\lvert\mu(a)\rvert &= [x=1]\\
&= \sum\limits_{d\mid x}\mu(d)\\
&= \sum\limits_{d^2\mid a}\mu(d)
\end{aligned}$$

所以：
$$\begin{aligned}
\sum\limits_{a=1}^x a\lvert \mu(a)\rvert&=\sum\limits_{a=1}^x \sum\limits_{d^2\mid a}a\mu(d)\\
&= \sum\limits_{d=1}^{\sqrt{x}}\mu(d)\sum\limits_{i=1}^{\lfloor x/d^2\rfloor}id^2\\
&= \sum\limits_{d=1}^{\sqrt{x}}\mu(d)d^2\frac{(\lfloor \frac{x}{d^2}\rfloor+1)\lfloor \frac{x}{d^2}\rfloor}{2}
\end{aligned}$$

所以原式变成了：
$$\begin{aligned}
\sum\limits_{b=1}^{\sqrt{n}}\sum\limits_{d=1}^{\sqrt{\lfloor\frac{n}{b^2}\rfloor}}\mu(d)d^2\frac{(\lfloor\frac{n}{b^2d^2}\rfloor+1)\lfloor\frac{n}{b^2d^2}\rfloor}{2} &= \sum\limits_{bd=c=1}^{\sqrt{n}}(\sum\limits_{d\mid c} d^2\mu(d))\frac{(\lfloor\frac{n}{c^2}\rfloor+1)\lfloor\frac{n}{c^2}\rfloor}{2}
\end{aligned}$$

令 $H(c)=\sum\limits_{d\mid c} d^2\mu(d)$。这是一个积性函数。由于我们只需要知道 $c\leq \sqrt{n}$ 时的 $H(c)$，直接线性筛即可。

最后，再对 $\lfloor\frac{n}{c^2}\rfloor$ 进行数论分块即可，时间复杂度是 $\mathcal O(n^{\frac{1}{3}})$：
* 设阈值 $B$。
* 若 $c\leq B$，则最多有 $\mathcal O(B)$ 个这样的 $c$。
* 若 $c>B$，则 $\frac{n}{c^2}\leq \frac{n}{B^2}$，此时最多有 $\mathcal O(\frac{n}{B^2})$ 个不同的 $\lfloor\frac{n}{c^2}\rfloor$。
* 所以复杂度为 $\mathcal O(B+\frac{n}{B^2})$，平衡得 $\mathcal O(n^{\frac{1}{3}})$。

写的时候直接按照整除分块的样子写就行。

```cpp
#include <bits/stdc++.h>
using namespace std;
const int N = 2e6 + 5, mod = 998244353, inv = (mod + 1) / 2;
typedef long long ll;
bool vis[N]; int n, h[N], s[N], cnt, prime[N];
void Init() {
	vis[1] = true, h[1] = 1;
	for(int i = 2; i <= N - 5; i++) {
		if(!vis[i]) prime[++cnt] = i, h[i] = (1 - 1ll * i * 1ll * i % mod) % mod;
		for(int j = 1; j <= cnt && i * prime[j] <= N - 5; j++) {
			int p = prime[j]; vis[i*p] = 1;
			if(i % p == 0) { h[i*p] = h[i]; break; } h[i*p] = h[i] * 1ll * h[p] % mod;
		}
	}
	for(int i = 1; i <= N - 5; i++) s[i] = (s[i-1] + h[i]) % mod;
}
int calc(ll n) {
	ll ans = 0;
	for(ll l = 1, r; l * l <= n; l = r + 1) {
		ll x = n / (l * l); r = (ll)(sqrt(n / x)); x %= mod;
		(ans += (x * x + x) % mod * (s[r] - s[l-1])) %= mod;
	}
	return ans * inv % mod;
}
int main() {
	Init(); int q; scanf("%d", &q);
	while(q--) {
		ll l, r; scanf("%lld%lld", &l, &r);
		printf("%d\n", ((calc(r) - calc(l-1)) % mod + mod) % mod);
	}
	return 0;
}
```

题外话：我一开始想的是 $\sum\limits_a \lfloor \sqrt{\frac{n}{a}}\rfloor a \lvert \mu(a)\rvert$，然后直接对 $\lfloor \sqrt{\frac{n}{a}}\rfloor$ 整除分块，然后再对 $\lvert \mu(a)\rvert$ 拆开并进行整除分块，最后发现复杂度不是严格的 $\mathcal O(n^{\frac{1}{3}})$。
