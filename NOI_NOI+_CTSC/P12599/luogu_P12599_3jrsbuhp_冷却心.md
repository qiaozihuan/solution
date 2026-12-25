简单题。

注意到 $\mu(ij) \ne 0$ 当且仅当 $\gcd(i,j)=1$。证明使 $k=\gcd(i,j)$，显然当 $k \ne 1$ 时 $ij=k^2 \cdot \frac{i}{k}\cdot \frac{j}{k}$，存在平方因子所以 $\mu$ 为 $0$。结合 $\mu$ 是积性函数得到当 $\gcd(i,j) \ne 1$ 时 $\mu(ij)=\mu(i)\mu(j)$。

所以原式转换为：

$$
\sum_{i=1}^n \mu(i)i \sum_{j=1}^n \mu(j)j [\gcd(i,j)=1].
$$

我们记

$$f(n)=\mu(n)n\sum_{j=1}^n \mu(j)j[\gcd(n,j)=1].$$

那么答案就等于 $2\sum_{i=1}^n f(i) -1$。然后考虑求解 $f(n)$。大力推式子。

$$
\begin{aligned}
f(n)&=\mu(n)n\sum_{i=1}^n \mu(i)i[\gcd(i,n)=1]\\
&= \mu(n)n\sum_{i=1}^n \mu(i)i \sum_{d \mid i \wedge d \mid n} \mu(d)\\
&= \mu(n)n\sum_{d \mid n}\mu(d)\sum_{d \mid i \wedge i \le n} \mu(i)i.
\end{aligned}
$$

于是先筛出 $\mu$，然后预处理出每个数的因数，最后求解 $f(n)$，在做的过程中维护上式末尾的倍数 $\mu(i)i$ 之和即可。询问就对 $f$ 前缀和。时间复杂度 $\mathcal O(n \log n+q)$。

```cpp
#include <bits/stdc++.h>
#define LL long long
using namespace std;
const int N = 1e6 + 10;
const LL MOD = 998244353;
int n = 1e6, cnt[N];
LL F[N], G[N];
vector<int> vec[N];

int prime[N], mu[N], m; bool is[N];
void Sieve() {
	mu[1] = 1;
	for (int i = 2; i <= n; i ++) {
		if (!is[i]) { prime[++ m] = i; mu[i] = -1; }
		for (int j = 1; j <= m && i * prime[j] <= n; j ++) {
			is[i * prime[j]] = 1; mu[i * prime[j]] = -mu[i];
			if (i % prime[j] == 0) { mu[i * prime[j]] = 0; break; }
		}
	} return ;
}

int main() {
	freopen(".in", "r", stdin); freopen(".out", "w", stdout);
	ios :: sync_with_stdio(0); cin.tie(0); cout.tie(0);
	for (int i = 1; i <= n; i ++) for (int j = i; j <= n; j += i) cnt[j] ++;
	for (int i = 1; i <= n; i ++) vec[i].resize(cnt[i]), cnt[i] = 0;
	for (int i = 1; i <= n; i ++) for (int j = i; j <= n; j += i)
		vec[j][cnt[j] ++] = i;
	Sieve();
	for (int i = 1; i <= n; i ++) {
		for (int d : vec[i]) {
			G[d] = (G[d] + MOD + mu[i] * i) % MOD;
			F[i] = (F[i] + mu[d] * G[d] + MOD) % MOD;
		} F[i] = (F[i - 1] + F[i] * mu[i] * i % MOD + MOD) % MOD;
	}
	int _, x; cin >> _;
	while (_ --) { cin >> x; cout << (F[x] * 2 + MOD - 1) % MOD << "\n"; }
	return 0;
}
```
