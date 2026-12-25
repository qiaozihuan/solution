奶龙题，为什么是紫。

根据我们丰富的小学奥数知识，$a \mid b$ 等价于 $9a \mid 9b$。所以我们可以把连续的 $1$ 转化成 $10^k-1$，于是原题等价于找到最大的 $k$，使得 $(10^k-1) \mid 9N$。以下令 $N \gets 9N$。

再次根据我们丰富的小学奥数知识，$(10^k-1) \mid N$ 当且仅当将 $N$ 从个位起 $k$ 位分一段，最高的位不足则补上，组成的数加在一起是 $10^k-1$ 的倍数。

于是从大到小枚举 $k$，但是发现 $k$ 的位数太多，直接算会爆炸。于是考虑用极低的正确性损失换复杂度优化，使用哈希。然后就可以做了。

统计出分段和 $S$ 之后，你会发现 $S$ 至多是 $\left\lceil\dfrac{n}{k}\right\rceil(10^k-1)$，于是枚举倍数，有就符合条件并 break；没有就继续往小枚举。时间复杂度 $O(n \ln n)$。

***qoj 卡 hash，只好找两个超大素数了。

```cpp
#include <iostream>
#define M 600005
using namespace std;

typedef __int128 ll;
typedef long long lll;

const ll mod = 10000000000002083, inv10 = 3000000000000625;
const ll mdd = 10000000000002137, ivv10 = 7000000000001496;

ll len, f[M], g[M], hsh[M], pow10[M], invpow[M];

ll ff[M], gg[M], hh[M], pp[M], ip[M];

string N;

ll query(ll l, ll r) {
	return (hsh[r] - hsh[l - 1] + mod) % mod * invpow[l] % mod;
}

ll qurry(ll l, ll r) {
	return (hh[r] - hh[l - 1] + mdd) % mdd * ip[l] % mdd; 
}

int main() {
//	freopen("1.in", "r", stdin);
//	freopen("1.out", "w", stdout);
	lll T; cin >> T;
	while(T--) {
		cin >> N;
		len = N.size();
		N = ' ' + N;
		for(ll i = 1; i <= len + 3; i++) f[i] = g[i] = hsh[i] = ff[i] = gg[i] = hh[i] = 0;
		for(ll i = 1; i <= len; i++) {
			f[i] = N[len - i + 1] - '0';
			ll t = f[i] * 9;
			g[i] += t;
		}
		for(ll i = 1; i <= len; i++) if(g[i] >= 10) g[i + 1] += g[i] / 10, g[i] %= 10;
		if(g[len + 1]) len++;
		invpow[0] = pow10[0] = 1;
		pp[0] = ip[0] = 1;
		for(ll i = 1; i <= len; i++) {
			invpow[i] = invpow[i - 1] * inv10 % mod;
			pow10[i] = pow10[i - 1] * 10 % mod;
			hsh[i] = (hsh[i - 1] + pow10[i] * g[i] % mod) % mod;
//			cout << hsh[i] << " ";
			ip[i] = ip[i - 1] * ivv10 % mdd;
			pp[i] = pp[i - 1] * 10 % mdd;
			hh[i] = (hh[i - 1] + pp[i] * g[i] % mdd) % mdd;
		}
//		cout << "\n";
		ll ans = -1;
		for(ll i = len; i >= 1; i--) {
			ll st = 0, tt = 0;
			for(ll j = 1; j <= len; j += i) {
				if(j + i - 1 <= len) st = (st + query(j, j + i - 1)) % mod;
				else st = (st + query(j, len)) % mod;
				if(j + i - 1 <= len) tt = (tt + qurry(j, j + i - 1)) % mdd;
				else tt = (tt + qurry(j, len)) % mdd;
			}
//			cout << st << " ";
			ll tp = pow10[i] - 1, pt = pp[i] - 1;
//			cout << tp << "\n";
			ll flag = 0;
			for(ll j = 0; j <= len / i + 1; j++) {
				if(tp * j % mod == st && pt * j % mdd == tt) {
					ans = i;
					flag = 1;
					break;
				}
			}
			if(flag) break;
		}
		cout << (lll)ans << "\n";
	}
}
```
