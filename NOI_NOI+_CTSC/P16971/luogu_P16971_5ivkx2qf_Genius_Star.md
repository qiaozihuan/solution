官方题解。

笑点解析：这题场上 80% >=60pts 的都是 ai 哥，给 ai 磕头了/bx

出题人水平不足，因此只能想到 ai 也会的做法，在此致歉。

### 思路：

首先考虑生成函数，对于一个位置 $i$，其的贡献是 $1 + z^i + z^{2i} + \cdots + z^{mi} = \frac{1 - z^{(m + 1)i}}{1 - z^i}$，于是可以得到：

$$F_n(z) = \prod_{i = 1}^n \frac{1 - z^{(m + 1)i}}{1 - z^i}$$

其第 $k$ 项的系数 $[z^k]F_n(z)$ 即 $\sum\limits_{i = 1}^n i \cdot a_i = k$ 的方案数。

设其展开后为：

$$F_n(z) = \sum_{i \ge 0} c_i z^i$$

我们要求的是 $n$ 的倍数项的系数，即：

$$ans = \sum_{k \ge 0} c_{kn}$$

考虑单位根反演：

$$\begin{aligned} ans &= \sum_{k \ge 0} c_{kn} \\ &= \sum_{i \ge 0} [n \mid i] c_i \\ &= \sum_{i \ge 0} c_i \left( \frac{1}{n} \sum_{j = 0}^{n - 1} \omega^{ij} \right) \\ &= \frac{1}{n} \sum_{j = 0}^{n - 1} \sum_{i \ge 0} c_i (\omega^j)^i \\ &= \frac{1}{n} \sum_{j = 0}^{n - 1} F_n(\omega^j)\end{aligned}$$

考虑如何求 $F_n(\omega^j)$，令 $\alpha = \omega^j$，即：

$$F_n(\alpha) = \prod_{i = 1}^n (1 + \alpha^i + \cdots + \alpha^{mi})$$

考虑 $\alpha$ 的性质，设 $d = \gcd(n, j)$，那么 $\alpha^{\frac{n}{d}} = \omega^{\frac{nj}{d}} = 1$，即 $h = \frac{n}{d}$ 是 $\alpha$ 的阶。

然后来考虑上面的式子：

- 当 $i \mid h$ 时：$\alpha^i = 1$，于是 $1 + \alpha^i + \cdots + \alpha^{im} = m + 1$。

- 否则：$1 + \alpha^i + \cdots + \alpha^{im} = \frac{1 - \alpha^{(m + 1)i}}{1 - \alpha^i}$。

考虑 $\alpha$ 以 $h$ 为周期，于是都出现 $d$ 次，得到：

$$F_n(\alpha) = \left( (m + 1) \prod_{i = 1}^{h - 1} \left( \frac{1 - \alpha^{(m + 1)i}}{1 - \alpha^i}\right) \right)^d$$

专门考虑：

$$\prod_{i = 1}^{h - 1} \left( \frac{1 - \alpha^{(m + 1)i}}{1 - \alpha^i}\right)$$

容易发现：

- 当 $\gcd(m + 1, h) = d' > 1$，于是考虑 $i = \frac{h}{d'}$，此时 $\alpha^{(m + 1)i} = \alpha^{h \frac{m + 1}{d'}} = 1$，于是整个式子值为 $0$。

- 否则 $\gcd(m + 1, h) = 1$，然后就是经典的 $\alpha^{(m + 1)i} = \alpha^j, 1 \le j < h$，必然可以和某一个位置约掉，于是整个式子为 $1$。

最后可以得到：

$$F_n(\omega^j) = \begin{cases} (m + 1)^{\gcd(j, n)}, & \gcd(m + 1, \frac{n}{\gcd(j, n)}) = 1 \\ 0, & \gcd(m + 1, \frac{n}{\gcd(j, n)}) > 1\end{cases}$$

先令 $M = m + 1$，于是我们来考虑答案：

$$\begin{aligned} ans &= \frac{1}{n} \sum_{j = 0}^{n - 1} F_n(\omega^j) \\ &= \frac{1}{n} \sum_{j = 0}^{n - 1} [\gcd(M, \text{ord}(\omega^j)) = 1] M^{\frac{n}{\text{ord}(\omega^j)}} \end{aligned}$$

容易发现，首先 $\text{ord}(\omega^j) \mid n$，且 $\text{ord}(\omega^j) = h$ 的单位根数量为 $\varphi(h)$，于是考虑枚举 $h$：

$$ans = \frac{1}{n} \sum_{h \mid n} [\gcd(h, M) = 1] \varphi(h) M^{\frac{n}{h}}$$

直接做是 $O(\sqrt n \log p)$ 的，注意到底数固定，上光速幂即可做到 $O(\sqrt n)$。

当 $p \mid n$ 时，我们设 $n = x \cdot p$，$n \cdot ans = S = k \cdot p$；考虑模 $p^2$ 意义下，设 $k \cdot p \equiv S' \pmod {p^2}$，显然 $S'$ 必然是 $p$ 的倍数，于是 $k \equiv \frac{S'}{p} \pmod p$，于是得到 $ans = \frac{k}{x} = \frac{\frac{S'}{p}}{x}$。

过程中使用龟速乘或者 int128 即可。

### 完整代码：

```cpp
#include<bits/stdc++.h>
#define ls(k) k << 1
#define rs(k) k << 1 | 1
#define lowbit(x) x & (-x)
#define fi first
#define se second
#define popcnt(x) __builtin_popcount(x)
#define open(s1, s2) freopen(s1, "r", stdin), freopen(s2, "w", stdout);
using namespace std;
typedef __int128 __;
typedef long double lb;
typedef double db;
typedef unsigned long long ull;
typedef long long ll;
bool Begin;
const int N = 105, mod = 1e9 + 7, M = 5e6 + 100;
const ll _mod = 1ll * mod * mod;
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
ll T, n, m, cnt, B, ans;
ll p[N], a[N], p1[M], p2[M];
inline ll calc(ll x, bool f){
	if(f)
	  return (__)p2[x / B] * p1[x % B] % _mod;
	else
	  return 1ll * p2[x / B] * p1[x % B] % mod;
}
inline int qpow(int a, int b){
	int ans = 1;
	while(b){
		if(b & 1)
		  ans = 1ll * ans * a % mod;
		a = 1ll * a * a % mod;
		b >>= 1;
	}
	return ans;
}
inline void dfs(int pos, ll now, ll phi, bool f){
	if(pos == cnt + 1){
		if(__gcd(now, m) == 1){
			if(f)
			  ans = (ans + (__)phi % _mod * calc(n / now, f) % _mod) % _mod;
			else
			  ans = (ans + 1ll * phi % mod * calc(n / now, f) % mod) % mod;
		}
		return ;
	}
	for(int i = 0; i <= a[pos]; ++i){
		dfs(pos + 1, now, phi, f);
		now *= p[pos];
		if(!i)
		  phi *= (p[pos] - 1);
		else
		  phi *= p[pos];
	}
}
inline void solve(){
	ans = cnt = 0;
	n = read(), m = read();
	if(n == 1){
		write((m + 1) % mod);
		putchar('\n');
		return ;
	}
	++m;
	ll x = n;
	for(ll i = 2; i * i <= x; ++i){
		if(x % i == 0){
			p[++cnt] = i;
			a[cnt] = 0;
			while(x % i == 0){
				++a[cnt];
				x /= i;
			}
		}
	}
	if(x != 1){
		p[++cnt] = x;
		a[cnt] = 1;
	}
	B = sqrt(n) + 10;
	if(n % mod == 0){
		ll M = m % _mod;
		p1[0] = p2[0] = 1;
		for(int i = 1; i <= B; ++i)
			p1[i] = (__)p1[i - 1] * M % _mod;
		for(int i = 1; i <= B; ++i)
			p2[i] = (__)p2[i - 1] * p1[B] % _mod;
		dfs(1, 1, 1, 1);
		ans = 1ll * (ans / mod) * qpow(n / mod, mod - 2) % mod;
		write(ans);
	}
	else{
		int M = m % mod;
		p1[0] = p2[0] = 1;
		for(int i = 1; i <= B; ++i)
			p1[i] = 1ll * p1[i - 1] * M % mod;
		for(int i = 1; i <= B; ++i)
			p2[i] = 1ll * p2[i - 1] * p1[B] % mod;
		dfs(1, 1, 1, 0);
		write(1ll * ans * qpow(n % mod, mod - 2) % mod);		
	}
	putchar('\n');
}
bool End;
int main(){
	T = read();
	while(T--)
	  solve();
	//cerr << '\n' << abs(&Begin - &End) / 1048576 << "MB";
	return 0;
}
```
