纪念一下把我送走的这题。

### 思路：

手摸一下，猜测不合法应该是什么。

最后剩下一块钱，第一个买不起的是 $pos$（显然 $w = 2$），上一个用一块钱买的 $w = 1$ 是 $lst$，最后那一块钱买的 $w = 1$ 是 $now$，当 $a_{lst} + a_{now} < a_{pos}$ 时不合法；因为我可以反悔 $lst$ 去买 $pos$。

考虑对不合法的形势进行计数，枚举 $pos$ 是谁，那么首先要有一个把 $pos$ 卡住的限制，即 $pos$ 前面的都要买且价格总和为 $m - 1$。

然后考虑性价比排序在 $pos$ 上下的位置，分为三类：

- 第一类：无论怎么取 $w$ 都在 $pos$ 上面；即 $a_i > a_{pos}$；然后因为还可能有 $a$ 相同的，这里钦定 $a$ 相同按照编号排，于是只有 $a_i = a_{pos}, i < pos$ 时是第一类。

- 第二类：取 $w = 1$ 时在 $pos$ 上面，$w = 2$ 时在 $pos$ 下面，即 $\frac{a_{pos}}{2} < a_i < a_{pos}$；包括 $a_i = a_{pos}, i > pos$。

- 第三类：无论怎么取 $w$ 都在 $pos$ 下面，即 $a_i \le \frac{a_{pos}}{2}$。


然后你考虑 $lst$ 是哪一类，如果 $lst$ 是第一类，因为 $a_{lst} \ge a_{pos}$，必然不会满足 $a_{lst} + a_{now} < a_{pos}$，于是 $lst$ 必然是第二类取 $w = 1$。

然后 $lst$ 到 $pos$ 中间必然全是第一类的 $w = 2$，此时你依然不确定 $lst$ 上面怎么填。

于是可以枚举 $i$ 表示 $lst$ 上面第一类的 $w = 1$ 的数量，然后 $w = 2$ 的第一类数量是 $|S_1| - i$，然后可以通过总耗费为 $m - 1$，解出上面第二类物品的数量 $x$：

$$x + i + 2(|S_1| - i) = m - 1$$

$$x = i + m - 1 - 2|S_1|$$

然后你通过 $lst$ 可以知道其它第二类物品 $j$ 的限制有 $a_{lst} \le a_j < a_{pos}$，然后你容易算出满足这个限制的第二类物品数量 $num$，于是答案是：

$$\sum_{i = 0}^{|S_1|} \binom{num}{i + m - 2 - 2|S_1|}\binom{|S_1|}{i}$$

这就是范德蒙雷卷积的形式，忽略 coner case，可以得到式子是 $\binom{num +|S_1|}{|S_1| + m - 2 - 2|S_1|} = \binom{num + |S_1|}{m - 2 - |S_1|}$。

然后考虑 $now$ 的位置，其必然是第三类物品的 $w = 1$ 的形势，且有限制 $a_{now} < a_{pos} - a_{lst}$，于是考虑找到这个 $a_{pos} - a_{lst}$ 这个分界点，找到合法的 $now$ 的数量 $k$，于是这 $k$ 个可以任意取（即使全 $2$ 也是合法的），其它第三类必须取 $w = 2$，贡献是 $2^k$。

时间复杂度是 $O(n^2)$ 的，注意细节。

### 完整代码：

```cpp
#include<bits/stdc++.h>
#define lowbit(x) x & (-x)
#define pi pair<ll, ll>
#define ls(k) k << 1
#define rs(k) k << 1 | 1
#define fi first
#define se second
using namespace std;
typedef __int128 __;
typedef long double lb;
typedef double db;
typedef unsigned long long ull;
typedef long long ll;
const int N = 5050, mod = 998244353;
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
inline void write(ull x){
	if(x < 0){
		putchar('-');
		x = -x;
	}
	if(x > 9)
		write(x / 10);
	putchar(x % 10 + '0');
}
int c, T, n, m, ans;
int a[N];
int pow2[N], C[N][N];
inline int add(int x, int y){
	return (x + y >= mod) ? (x + y - mod) : (x + y);
}
inline void getadd(int &x, int y){
	x = (x + y >= mod) ? (x + y - mod) : (x + y);
}
inline void init(){
	pow2[0] = 1;
	for(int i = 1; i < N; ++i)
	  pow2[i] = 2ll * pow2[i - 1] % mod;
	for(int i = 0; i < N; ++i){
		C[i][0] = 1;
		for(int j = 1; j <= i; ++j)
		  C[i][j] = add(C[i - 1][j], C[i - 1][j - 1]);
	}
}
inline void solve(){
	ans = 0;
	n = read(), m = read();
	for(int i = 1; i <= n; ++i)
	  a[i] = read();
	sort(a + 1, a + n + 1);
	for(int i = 1; i <= n; ++i){
		int S1 = n - i;
		int st = upper_bound(a + 1, a + i + 1, a[i] >> 1) - a;
		if(st == i)
		  continue;
//		cerr << i << ' ' << st << '\n';
		int k = st - 1;
		for(int lst = st; lst < i; ++lst){
			while(a[k] >= a[i] - a[lst] && k)
			  --k;
//			cerr << k << '\n';
			int num = i - lst - 1;
			if(m - 2 - S1 < 0 || m - 2 - 2 * S1 > num || a[i] == a[lst])
			  continue;
//			cerr << num + S1 << ' ' << m - 2 - S1 << '\n';
			getadd(ans, 1ll * C[num + S1][m - 2 - S1] * pow2[k] % mod);
//			if(1ll * C[num + S1][m - 2 - S1] * pow2[k] % mod)
//			  cerr << i << ' ' << lst << ' ' << k << '\n';
		}
	}
	write((pow2[n] - ans + mod) % mod);
	putchar('\n');
}
int main(){
//	freopen("A.in", "r", stdin);
	init();
	c = read(), T = read();
	while(T--)
	  solve();
	return 0;
}
```
