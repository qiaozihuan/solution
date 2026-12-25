唐题，场切了。

### 思路：

显然先从最外层的函数拆起，设最外层函数是 $f_n(x)$，想要使得 $f_n(x)$ 最大，手摸一下，显然要使得 $x$ 最小或者最大或者**接近 $0$**。

即我们需要求内层 $f_{n - 1}(x)$ 最小/最大/接近 $0$ 的答案，因为函数 $|a|x + bx + c$ 在 $0$ 左右是分别连续的两个函数，所以可以直接算 $f_{n - 1}(x) = 0$ 的至多两个点 $x_1, x_2$，于是想要 $f_{n - 1}(x)$ 逼近 $0$，那么需要再内层的 $x$ 逼近 $x_1, x_2$，即用 $f_{n - 2}(x)$ 逼近，这样一直推下去。

你发现要逼近的点的数量级是 $2^n$ 级别的，直接记录在状态里是 $O(4^n)$ 的，无法通过。

找一下性质，如果要求逼近 $0$：

- $f(x) = |a|x + by + c = 0$，解出 $x_1 = -\frac{c}{a + b}, x_2 = \frac{c}{a - b}$，然后要逼近 $x_1, x_2$，值域在 $[-c. c]$ 之间。

如果要求逼近 $x'$：

- $f(x) = |a|x + by + c = 0$，解出 $x_1 = \frac{x' - c}{a + b}, x_2 = \frac{x' - c}{b - a}$，值域会增加 $[-c, c]$。

而最多逼近 $n$ 次，所以我们要逼近的数一定在 $[-nc, nc]$ 之间，于是我们提前预处理出集合 $S$ 的数是否能计算出 $[-nc, nc]$ 以内的所有数（显然不需要考虑有不在这个范围内的数通过操作进了这个范围），最后转移的时候每次遍历这些刷表转移即可。

时间复杂度为 $O(2^n n^2 w)$。

### 完整代码：

```cpp
#include<bits/stdc++.h>
#define fi first

#define se second

#define lowbit(x) (x) & (-(x))

using namespace std;
typedef long long ll;
typedef __int128 __;
const int N = 17, M = (1 << 16) + 10, W = 513, base = 256;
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
inline void write(__ x){
	if(x < 0){
		x = -x;
		putchar('-');
	}
	if(x > 9)
	  write(x / 10);
	putchar(x % 10 + '0');
}
inline void chkmin(__ &x, __ y){
	x = (x < y) ? x : y;
}
inline void chkmax(__ &x, __ y){
	x = (x > y) ? x : y;
}
__ inf;
int n, s;
int a[N], b[N], c[N];
bool dp[M][W];
pair<__, __> f[M];
inline __ Abs(__ x){
	if(x < 0)
	  return -x;
	return x;
}
inline __ getf(int i, __ x){
	return Abs(x) * a[i] + x * b[i] + c[i];
}
// inline vector<int> getto(int i, int x){
// 	vector<int> V;
// 	if((x - c[i]) % (a[i] + b[i]) == 0)
// 	  V.push_back(max(0, (x - c[i]) / (a[i] + b[i])));
// 	if((x - c[i]) % (b[i] - a[i]) == 0)
// 	  V.push_back(min(0, (x - c[i]) / (b[i] - a[i])));
// 	return V;
// }
int main(){
	__ inf = 16;
	for(int i = 1; i <= 16; ++i)
	  inf = inf * 32ll + 16;
	++inf;
	n = read(), s = read();
	for(int i = 1; i <= n; ++i)
	  a[i] = read(), b[i] = read(), c[i] = read();
	dp[0][s + base] = 1;
	for(int S = 0; S < (1 << n) - 1; ++S){
		for(int w = 0; w < W; ++w){
			if(!dp[S][w])
			  continue;
			int rw = w - base;
			for(int i = 1; i <= n; ++i){
				if((S >> (i - 1)) & 1)
				  continue;
				int nxtw = getf(i, rw) + base;
				if(0 <= nxtw && nxtw < W)
				  dp[S | (1 << (i - 1))][nxtw] = 1;
			}
		}
	}
	for(int S = 0; S < (1 << n); ++S)
	  f[S] = {inf, -inf};
	f[0] = {s, s};
	for(int S = 0; S < (1 << n) - 1; ++S){
		if(f[S].fi == inf)
		  continue;
		for(int i = 1; i <= n; ++i){
			if((S >> (i - 1)) & 1)
			  continue;
			int nS = (S | (1 << (i - 1)));
			for(int w = 0; w < W; ++w){
				if(!dp[S][w])
				  continue;
				int rw = w - base;
				chkmin(f[nS].fi, getf(i, rw));
				chkmax(f[nS].se, getf(i, rw));
			}
			chkmin(f[nS].fi, getf(i, f[S].fi));
			chkmin(f[nS].fi, getf(i, f[S].se));
			chkmax(f[nS].se, getf(i, f[S].fi));
			chkmax(f[nS].se, getf(i, f[S].se));
		}
	}
	write(f[(1 << n) - 1].se);
	return 0;
}
```
