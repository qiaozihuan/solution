枚举每一个形如 $p^q$ 的数，如果一个 lcm 里面没有这个数的话，说明这 $k$ 个数内没有一个是 $p^q$ 的倍数，方案数就是 $(n-n/p^q)^k$，对答案的贡献就是反过来的，$(n^k-(n-n/p^q)^k)\times p$。

这个时候我们可以枚举每一个数然后计算快速幂求解了，用扩展欧拉定理降一下幂，时间复杂度是 $O(Tn\log mod)$。虽然远远跑不到就是了。

事实上，这个形式看着就非常的整除分块，直接上一个整除分块上去就好了。复杂度就是 $O(t\sqrt{n}\log mod)$。

```cpp
#include <bits/stdc++.h>
#define int long long
using namespace std;
int t, n, m, b[1000006], prime[1000006], f[1000006], cnt;
string s;
const int mod = 998244353;
inline int ksm(int p, int q, int mod = 998244353) {
	int base = 1;
	while (q) {
		if (q & 1) base = base * p % mod;
		q >>= 1;
		p = p * p % mod;
	}
	return base;
}
signed main() {
	ios::sync_with_stdio(0);
	cin.tie(0);
	cout.tie(0);
	for (int i = 2; i <= 1000000; i++) {
		if (!b[i]) {
			prime[++cnt] = i;
			f[i] = i;
		}
		for (int j = 1; j <= cnt && i * prime[j] <= 1000000; j++) {
			b[i * prime[j]] = 1;
			if (!(i % prime[j])) {
				f[i * prime[j]] = f[i];
				break;
			}
		}
	}
	f[0] = 1;
	for (int i = 1; i <= 1000000; i++) {
		if (!f[i]) f[i] = 1;
	}
	for (int i = 2; i <= 1000000; i++) {
		f[i] = (f[i] * f[i - 1]) % mod;
	}
	cin >> t;
	while (t--) {
		cin >> n >> s;
		m = 0;
		for (int i = 0; i < s.size(); i++) {
			m = m * 10 + s[i] - '0';
			if (m >= 402653184) m = m % 402653184 + 402653184;
		}
		int ans = 1, all = ksm(n, m, mod - 1 );
		for (int l = 1, r; l <= n; l = r + 1) {
			r = (n / (n / l));
			if (f[r] != f[l - 1]) {
				ans *= ksm((f[r] * ksm( f[l - 1], mod - 2)) % mod, (all - ksm(n - n / l, m, mod - 1) + (mod - 1)) % (mod - 1));
				ans %= mod;
			}
		}
		cout << ans << "\n";
	}
}
```
