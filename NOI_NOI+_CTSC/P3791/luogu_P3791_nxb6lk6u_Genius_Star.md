唐龙题。

### 思路：

直接做没有什么性质，考虑令 $cnt_k$ 表示 $i \oplus j \oplus x = k$ 的数量，那么求的就是 $\sum cnt_k d(k)$。

直接求 $cnt_k$ 也不太好做，继续拆贡献；你发现是二进制异或下的计数，容易想到数位 $dp$；假设钦定了 $i$ 的 $[0, a]$ 随便填，第 $a + 1$ 位为 $0$ 且 $n$ 的第 $a + 1$ 位为 $1$，后面上界顶满，$j$ 的 $[0, b]$ 位随便填，第 $b + 1$ 位为 $0$ 且 $m$ 的 $b + 1$ 位为 $1$，后面上界顶满：

- 这里为了方便钦定 $a \le b$。

- 那么 $i, j$ 的 $[0, a]$ 位都可以随便填，方案数是 $4^{a + 1}$，$[0, 2^{a + 1})$ 中每个数都可以异或出来，出现次数是 $\frac{4^{a + 1}}{2^{a + 1}} = 2^{a + 1}$。

- 然后考虑 $i, j$ 的 $[a + 1, b]$ 位，这里 $a$ 中固定了，$j$ 是可以任意取的，于是中间这一段可以异或出 $[0, 2^{b - a})$ 任何数，出现次数是 $1$。

- 与前面拼起来，$i, j$ 是 $[0, b]$ 位可以异或出 $[0, 2^{b + 1})$ 中任意一个数，且每个数出现次数都是 $2^{a + 1}$。

- 设 $b$ 后面两者固定的数异或出来是 $p$；因为最后 $i \oplus j$ 要异或 $x$，前面 $[0, b]$ 位 $i \oplus j$ 都取满了且出现次数相同，异或上 $x$ 只是对应了一个一一映射，不会变，$b$ 后面的位 $p' \gets p \oplus x$，然后只保留 $b$ 后面的位。

- 此时前面 $[0, b]$ 位随意取，后面固定是 $p'$，于是这种情况下 $i \oplus j \oplus x$ 的取值范围在 $[p', p' + 2^{b + 1})$，每个数出现次数都是 $2^{a + 1}$。

- 于是现在只需要快速计算区间 $d(k)$ 的值，差分转化成前缀，就是 $\sum \lfloor \frac{n}{i} \rfloor$，这个整除分块 $O(\sqrt n)$ 做到。

看起来枚举 $a, b$ 时间复杂度像是 $O(\sqrt n \log^2 n)$，但是实际上你发现询问的区间 $[l, r]$，本质不同的左端点与右端点只有 $\log n$ 个（因为只跟 $\max(a, b)$ 相关），于是你记忆化一下就是 $O(\sqrt n \log n + \log^2 n)$ 了。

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
const int mod = 998244353;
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
int ans;
ll n, m, x;
unordered_map<ll, int> mp;
inline int solve(ll n){
	if(mp.count(n))
	  return mp[n];
	int sum = 0;
	for(ll r, l = 1; l <= n; l = r + 1){
		r = n / (n / l);
		sum = (sum + 1ll * (r - l + 1) % mod * (n / l) % mod) % mod;
	}
	return mp[n] = sum;
}
inline int get(ll l, ll r){
	return (solve(r) - solve(l - 1) + mod) % mod;
}
int main(){
	n = read() + 1, m = read() + 1, x = read();
	for(int a = -1; a < 33; ++a){
		if(((n >> (a + 1)) & 1) ^ 1)
		  continue;
		for(int b = -1; b < 33; ++b){
			if(((m >> (b + 1)) & 1) ^ 1)
			  continue;
			int A = min(a, b), B = max(a, b);
			ll S = ((1ll << 34) - 1) - ((1ll << (B + 1)) - 1);
			ll p = (n ^ m ^ x ^ (1ll << (B + 1)) ^ (1ll << (A + 1))) & S;
			ll l = p, r = p + (1ll << (B + 1)) - 1;
//			cerr << l << ' ' << r << ' ' << a << ' ' << b << '\n';
			ans = (ans + 1ll * (1ll << (A + 1)) % mod * get(l, r) % mod) % mod;
		}
	}
	write(ans);
	return 0;
}
```
