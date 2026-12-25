宝宝题。

### 思路：

什么 lcm-gcd 容斥，不会不会。

考虑拆贡献，因为 $\operatorname{lcm}(a_1, \cdots, a_m) = \prod p_i^{\max_{x} h_{i, x}}$，这里 $h_{i, x} = v_{p_i}(a_i)$，于是 $\varphi(\operatorname{lcm}(a_1, \cdots, a_m)) = \varphi(\prod p_i^{\max_{x} h_{i, x}}) = \prod \varphi(p_i^{\max_{x} h_{i, x}})$。

于是枚举 $i$ 和 $\max_{x} h_{i, x} = k$，考虑 $\varphi(p_i^k)$ 的贡献指数：

- 首先 $0 \le h_{i, x} \le k$（注意 $p_i^k \le n$）。

- 容斥一下，最大值是 $k$，等价于 $\le k$ 的方案数减去 $\le k - 1$ 的方案数，而 $\le k$ 的方案数，即 $v_p(a_x) \le k$，那么 $a_x$ 一定不能是 $p_i^{k + 1}$ 的倍数，于是 $a$ 序列的方案数是 $(n - \lfloor \frac{n}{p^{k + 1}} \rfloor)^m$。

- 可以得到 $\varphi(p_i^k)$ 的贡献指数是 $(n - \lfloor \frac{n}{p^{k + 1}} \rfloor)^m - (n - \lfloor \frac{n}{p^k} \rfloor)^m$；直接欧拉定理就行，快速幂算模 $mod - 1$ 的结果即可。

时间复杂度是 $O(\sum \log_p(n) \log m) = O(\frac{n}{\ln n} \log m)$。

### 完整代码：

```cpp
#include<bits/stdc++.h>
#define mkp(x, y) make_pair(x, y)
#define ls(k) k << 1
#define rs(k) k << 1 | 1
#define lowbit(x) x & (-x)
#define fi first
#define se second
#define popcnt(x) __builtin_popcount(x)
using namespace std;
typedef __int128 __;
typedef long double lb;
typedef double db;
typedef unsigned long long ull;
typedef long long ll;
bool Begin;
const int N = 1e6 + 10, mod = 1e9 + 7;
inline ll read(){
	ll x = 0, f = 1;
	char c = getchar();
	while(c < '0' || c > '9'){
		if(c == '-')
			f = -1;
		c = getchar();
	}
	while(c >= '0' && c <= '9'){
		x = (x << 1) + (x << 3) + (c ^ 48);
		c = getchar();
	}
	return x * f;
}
inline void write(ll x){
	if(x < 0){
		putchar('-');
		x = -x;
	}
	if(x > 9)
		write(x / 10);
	putchar(x % 10 + '0');
}
ll n, m;
int cnt, ans = 1;
bool vis[N];
int pri[N];
inline int qpow(int a, int b, int mod){
	int ans = 1;
	while(b){
		if(b & 1)
			ans = 1ll * ans * a % mod;
		a = 1ll * a * a % mod;
		b >>= 1;
	}
	return ans;
}
int main(){
	n = read(), m = read();
	for(int i = 2; i <= n; ++i){
		if(!vis[i]){
			pri[++cnt] = i;
			ll p = i, pk = p, phi = p - 1;
			for(int k = 1; pk <= n; ++k){
				ans = 1ll * ans * qpow(phi, (qpow(n - n / (pk * p), m, mod - 1) - qpow(n - n / pk, m, mod - 1) + (mod - 1)) % (mod - 1), mod) % mod;
				pk *= p;
				phi *= p;
			}
		}
		for(int j = 1; j <= cnt && i * pri[j] <= n; ++j){
			vis[i * pri[j]] = 1;
			if(i % pri[j] == 0)
			  break;
		}
	}
	write(ans);
	return 0;
}
```
