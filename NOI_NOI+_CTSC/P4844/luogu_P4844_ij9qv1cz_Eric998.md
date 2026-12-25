若 $a^{-1}+b^{-1}=c^{-1}$，则 $bc+ac+c^2-ab=c^2$。因此 $(a-c)(b-c)=c^2$。

提尽 $a-c,b-c$ 的平方因子，设 $a-c=kp^2,b-c=kq^2$，则 $c=kpq$。因为 $\gcd(a,b,c)=1$，所以 $\gcd(c,a-c,b-c)=1$，所以 $k=1$。

不妨设 $p\geq q$，枚举 $p$，则答案为 $\displaystyle\sum_p^{\sqrt n}\sum_{q=p}^{\frac n {p}}[\gcd(p,q)=1][q^2+pq\leq n]$。

枚举 $\gcd$，原式 $=\displaystyle\sum_d^{\sqrt n}\mu(d)\sum_p^{\frac {\sqrt n}d}\sum_{q\geq p}[q^2+pq\leq\frac{n}{d^2}]$。

枚举 $d,p$ 即可。$O(\sqrt n\log n)$。

```cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long
#define N 1000010
int mu[N], prm[N], ans, n, lim;

main() {
	mu[1] = prm[1] = 1, cin >> n, lim = sqrt(n) + 5;
	for (int i = 1; i * i <= n; i++)
		mu[i] = 1;
	for (int i = 1; i * i <= n; i++) {
		if (!prm[i]) {
			for (int j = i; j <= lim; j += i)
				mu[j] = -mu[j], prm[j] = 1;
			for (int j = i * i; j <= lim; j += i * i)
				mu[j] = 0;
		}
		if (!mu[i])
			continue;
		int c = 0;
		for (int x = 1; x * x <= n / i / i; x++) {
			int z = x * x + 4.0 * n / i / i;
			if (z <= 0)
				break;
			ans += mu[i] * max(0ll, (int)(0.5 * (sqrt(z) - x)) - x + 1);
		}
	}
	cout << ans * 2 - 1;
}
```
