[**或许更好的阅读体验。**](https://www.cnblogs.com/rgw2010/p/19525731)

[**前置知识。**](https://www.luogu.com.cn/article/dv07cla2)

### 思路：

考虑在 Stern-Brocot 树找到这个点，因为是真分数，所以可以钦定 $\frac{1}{2}$ 为根。

然后看到问从小到大第 $k$ 个，容易想到若能快速求左子树内有多少个分子分母都 $\le n$ 的分数，就可以判断往左走还是往右走。

判断左子树内有多少个满足的条件的分数，设当前点为 $\frac{a}{b}$，然后合并出 $\frac{a}{b}$ 的分数左边那个是 $\frac{x}{y}$，那么左子树的分数范围是 $(\frac{x}{y}, \frac{a}{b})$，可以差分成解决 $\le \frac{p}{q}$ 的合法分数数量，即：

$$\sum_{1 \le i \le j \le n} [\frac{i}{j} \le \frac{p}{q}][\gcd(i, j) = 1]$$

推一下式子：

$$\begin{aligned} LHS &= \sum_{1 \le i, j \le n} [\frac{i}{j} \le \frac{p}{q}][\gcd(i, j) = 1] \\ &= \sum_{1 \le i , j \le n} [\frac{i}{j} \le \frac{p}{q}] \sum_{d \mid \gcd(i, j)} \mu(d) \\ &= \sum_{d = 1}^n \mu(d) \sum_{1 \le i,j \le n} [d \mid i] [d \mid j] [\frac{i}{j} \le \frac{p}{q}] \\ &= \sum_{d = 1}^n \mu(d) \sum_{1 \le i,j \le \lfloor \frac{n}{d} \rfloor} [\frac{i}{j} \le \frac{p}{q}] \\ &= \sum_{d = 1}^n \mu(d) \sum_{1 \le j \le \lfloor \frac{n}{d} \rfloor}  \sum_{1 \le i \le \lfloor \frac{n}{d} \rfloor} [i \le \frac{pj}{q}] \\ &= \sum_{d = 1}^n \mu(d) \sum_{1 \le i \le \lfloor \frac{n}{d} \rfloor} \lfloor \frac{pi}{q} \rfloor\end{aligned}$$

然后 $\sum_{1 \le i \le \lfloor \frac{n}{d} \rfloor} \lfloor \frac{pi}{q} \rfloor$ 是类欧板子，前面套个整除分块，预处理 $\mu$ 后单次时间复杂度是 $O(\sqrt n \log n)$。

但是你发现在树上跳，跳到目标位置可能要 $O(n)$ 歩，你暴力跳是 $O(n \sqrt{n} \log n)$，原题可以通过，但是可以进一步优化。

但是你容易发现，跳到目标位置转向做多 $O(\log n)$ 次；于是先查一次判断往左跳还是往右跳，然后倍增去跳即可。

时间复杂度为 $O(\sqrt{n} \log^3 n)$。

这里放的代码是 $O(n \sqrt n \log n)$ 的，有加强版来写。

### 完整代码：

```cpp
#include<bits/stdc++.h>
#define int long long
#define ls(k) k << 1
#define rs(k) k << 1 | 1
#define lowbit(x) x & (-x)
#define fi first
#define se second
#define popcnt(x) __builtin_popcount(x)
#define open(s1, s2) freopen(s1, "r", stdin), freopen(s2, "w", stdout);
#define mkp(x, y) make_pair(x, y)
using namespace std;
typedef __int128 __;
typedef long double lb;
typedef double db;
typedef unsigned long long ull;
typedef long long ll;
bool Begin;
const int N = 4e4 + 10, mod = 998244353;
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
int n, k, cnt;
bool vis[N];
int pri[N], mu[N];
inline void init(){
	mu[1] = 1;
	for(int i = 2; i <= n; ++i){
		if(!vis[i]){
			pri[++cnt] = i;
			mu[i] = -1;
		}
		for(int j = 1; j <= cnt && i * pri[j] <= n; ++j){
			vis[i * pri[j]] = 1;
			if(i % pri[j] == 0)
				break;
			mu[i * pri[j]] = -mu[i];
		}
	}
//	cerr << '\n';
	for(int i = 1; i <= n; ++i)
		mu[i] += mu[i - 1];
}
inline ll f(int a, int b, int c, int n){
	if(!a)
		return 1ll * (b / c) * (n + 1) ;
	if(a >= c || b >= c)
		return (((1ll * n * (n + 1) >> 1) * (a / c) + (b / c) * (n + 1)) + f(a % c, b % c, c , n));
	int m = (1ll * a * n + b) / c;
	return 1ll * n * m - f(c, c - b - 1, a, m - 1);
} 
inline ll get(int p, int q){
	ll sum = 0;
	for(int r, l = 1; l <= n; l = r + 1){
		r = n / (n / l);
		sum += 1ll * (mu[r] - mu[l - 1]) * f(p, 0, q, n / l);
	}
	return sum;
}
inline ll get(int a, int b, int c, int d){
	return (get(c, d) - get(a, b) - 1);
}
signed main(){
	n = read(), k = read();
	init();
	int m = 0, n = 1, m_ = 1, n_ = 1;
	while(k){
		int x = m + m_, y = n + n_;
		ll t = get(m, n, x, y);
//		cerr << '(' << m << '/' << n << ',' << x << '/' << y << ')' << ' ' << t << '\n';
		if(k <= t)
			m_ = m + m_, n_ = n + n_;
		else{
			k -= t;
			if(k == 1){
				write(x);
				putchar(' ');
				write(y);
				putchar('\n');
				break;
			}
			--k;
			m = m + m_, n = n + n_;
		}
	}
	return 0;
}
```
