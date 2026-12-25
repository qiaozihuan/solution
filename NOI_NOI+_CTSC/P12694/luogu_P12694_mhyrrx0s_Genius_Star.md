### 思路：

首先将 $p$ 质因数分解：

$$p = \prod_{i = 1}^c p_i^{\alpha_i}$$

于是可以转化为求方程：

$$x^a \equiv b \pmod {p_i^{\alpha_i}}$$

的解的数量；根据中国剩余定理，将所有拆开的方程的解的乘起来就是原方程解的数量。

假设我们现在在求 $x^a \equiv b \pmod {p^k}$ 的解的数量，分讨一下：

### $\gcd(b, p^k) = 1$

显然根据裴蜀定理 $\gcd(x, p^k) = 1$。

因为 $p$ 是奇数，所以 $p_i$ 都是奇质数；那么由原根存在性定理 $p^k$ 至少存在一个原根 $g$（左转[模版](https://www.luogu.com.cn/problem/P6091)，[相关讲解](https://www.luogu.com.cn/article/b04n3yl7)）；那么 $x, b$ 都能用 $g$ 的幂次来表示。

设 $x \equiv g^{x'}, b \equiv g^{b'}$，那么：

$$g^{ax'} \equiv g^{b'} \pmod {p^k}$$

$$ax' \equiv b' \pmod {\varphi(p^k)}$$

那么设 $d = \gcd(a, \varphi(p^k))$，那么裴蜀定理必然要有 $d \mid b'$（不然无解）：

$$\frac{a}{d} x' \equiv \frac{b'}{d} \pmod {\frac{\varphi(p^k)}{d}}$$

$$x' \equiv \frac{b'}{d}(\frac{a}{d})^{-1} \pmod {\frac{\varphi(p^k)}{d}}$$

那么 $x'$ 在 $[0, \varphi(p^k))$ 内的解的数量是 $\frac{\varphi(p^k)}{\frac{\varphi(p^k)}{d}} = d = \gcd(a, \varphi(p^k))$。

### $v_p(b) \ge k$

即 $p^k \mid b$，此时只需要满足：

$$x^a \equiv 0 \pmod {p^k}$$

于是可以设 $v_p(x) = i$，那么要满足 $ia \ge k$，即 $i \ge \lceil \frac{k}{a} \rceil$，所以 $x$ 只要满足 $p^{\lceil \frac{k}{a} \rceil} \mid x$ 即可，那么 $x$ 的解的数量是 $p^{k - \lceil \frac{k}{a} \rceil}$ 个。

### $v_p(b) < k$

考虑有 $\gcd(x^a, p^k) = \gcd(b, p^k) = p^{v_p(b)}$，即 $v_p(x) = \frac{v_p(b)}{a}$，那么显然要满足 $a \mid v_p(b)$，于是：

$$\frac{x^a}{p^{v_p(b)}} \equiv \frac{b}{p^{v_p(b)}} \pmod {p^{k - v_p(b)}}$$

$$\left( \frac{x}{p^{\frac{v_p(b)}{a}}}\right)^a \equiv \frac{b}{p^{v_p(b)}} \pmod {p^{k - v_p(b)}}$$

此时显然 $\gcd(\frac{x}{p^{\frac{v_p(b)}{a}}}, p^{k - v_p(b)}) = \gcd(\frac{b}{p^{v_p(b)}}, p^{k - v_p(b)}) = 1$，这就是第一种情况；然后这里算出来的解是 $x' < p^{k - v_p(b)}$，真实解是 $x' < p^{k - v_p(x)}$，于是还要乘上 $p^{v_p(b) -  \frac{v_p(b)}{a}}$。

时间复杂度为 $O(T (p^{\frac{1}{4}} \log^2 p + \sqrt p \log p))$，瓶颈在于找原根与求 BSGS 离散对数。

### 完整代码：

```cpp
#include<bits/stdc++.h>
#include <ext/pb_ds/assoc_container.hpp>
#include <ext/pb_ds/hash_policy.hpp>
#define lowbit(x) x & (-x)
#define pi pair<ll, ll>
#define ls(k) k << 1
#define rs(k) k << 1 | 1
#define fi first
#define se second
using namespace std;
using namespace __gnu_pbds;
typedef __int128 __;
typedef long double lb;
typedef double db;
typedef unsigned long long ull;
typedef long long ll;
const int N = 105, inf = 2e9;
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
int T, a, b, k;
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
unordered_map<int, int> mp;
inline int solve(int a, int b, int p){
	if(b == 1 || p == 1)
		return 0;
	mp.clear();
	int m = sqrt(p) + 1, now = 1;
	for(int i = 0; i < m; ++i){
		mp[1ll * b * now % p] = i;
		now = 1ll * now * a % p;
	}
	int x = now;
	now = 1;
	for(int i = 1; i <= m; ++i){
		now = 1ll * now * x % p;
		if(mp.count(now))
			return i * m - mp[now];
	}
	return -1;
}
inline vector<pair<int, int>> init(int n){
	vector<pair<int, int>> V;
	for(int i = 2; i * i <= n; ++i){
		if(n % i == 0){
			int num = 0;
			while(n % i == 0){
				n /= i;
				++num;
			}
			V.push_back({i, num});
		}
	}
	if(n > 1)
	  V.push_back({n, 1});
	return V;
}
inline int findrt(int p, int phi){
	auto V = init(phi);
	for(int g = 1; ; ++g){
		if(__gcd(g, p) != 1)
		  continue;
		bool flag = 1;
		for(auto t : V){
			if(qpow(g, phi / t.fi, p) == 1){
				flag = 0;
				break;
			}
		}
		if(flag == 1)
		  return g;
	}
	return -1;
}
inline int get(int a, int b, int p, int k){
	int phi = (p - 1) * qpow(p, k - 1, inf), d = __gcd(a, phi);
	int pk = qpow(p, k, inf), g = findrt(pk, phi);
	b = solve(g, b, pk);
	if(b % d == 0)
	  return d;
	return 0;
}
inline int solve(int p, int k, int a, int b){
	if(__gcd(b, p) == 1)
	  return get(a, b, p, k);
	int pk = qpow(p, k, inf);
	if(b % pk == 0)
	  return qpow(p, k - (k + a - 1) / a, inf);
	int vpb = 0;
	while(b % p == 0){
		b /= p;
		++vpb;
	}
	if(vpb % a != 0)
	  return 0;
	return get(a, b, p, k - vpb) * qpow(p, vpb - vpb / a, inf);
}
inline void solve(){
	a = read(), b = read(), k = read();
	k = (k << 1 | 1);
	auto V = init(k);
	int ans = 1;
	for(auto t : V){
		ans *= solve(t.fi, t.se, a, b);
		if(!ans)
		  break;
	}
	write(ans);
	putchar('\n');
}
int main(){
	T = read();
	while(T--)
	  solve();
	return 0;
}
```
