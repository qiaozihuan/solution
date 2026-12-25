宝宝题，场切了。

### 思路：

你显然可以得到一个 dp 相关的做法，即 $dp_{i, j}$ 表示前 $i$ 个以 $j$ 结尾，每次转移新加一个连续段进去。

考虑优化，考虑生成函数，显然每次新加一个颜色连续段的函数是：

$$F(x) = x + \cdots + x^{k - 1} = \frac{1 - x^k}{1 - x}$$

再设 $dp_i(x)$ 表示以 $i$ 结尾的方案数的 GF，于是有（即枚举上一种颜色结尾，还有可能初始是空它是第一段）：

$$dp_i = F(x_i)(\sum_{j \ne i} dp_j + 1)$$

设 $S = 1 + \sum dp_i$，于是 $dp_i = (S - dp_i) F(x_i)$，化简得到 $dp_i = S \frac{F(x_i)}{1 + F(x_i)}$，再求和得到：

$$S = 1 + S \sum \frac{F(x_i)}{1 + F(x_i)}$$

$$S = \frac{1}{1 - \sum \frac{F(x_i)}{1 + F(x_i)}}$$

然后最后答案就是 $[\prod x_i^{a_i}]S$。

化简一下，令 $Q(x) = \frac{F(x)}{1 + F(x)}, G(x) = \sum Q(x_i)$，所以：

$$\begin{aligned} S &= \frac{1}{1 - G(x)} \\ &= \sum_{i \ge 0} G(x)^i \\ &= \sum_{i \ge 0} (\sum_j Q(x_j))^i \\ &= \sum_{i \ge 0} \left( \sum_{\sum h = i} \sum_j \frac{i!}{\prod h_j!} Q(x_j)^{h_j}\right) \\ &=  \sum_{h} \sum_j \frac{(\sum h)!}{\prod h_j!} Q(x_j)^{h_j}\\ &= \sum_{k} k! [z^k] \left(\prod_{j} \left( \sum_{i \ge 0} Q(x_j)^i \frac{z^i}{i!}\right) \right)\end{aligned}$$

再考虑 $[\prod x_i^{a_i}]S$，此时 $S$ 每个乘积部分独立，于是可以设 $w(i, j) = [x^j]Q(x)^i$，所以对于物品 $j$ 来说：

$$S_j(z) = \sum_{i \ge 0} w(i, a_j)\frac{z^i}{i!}$$

那么最后答案是 $\sum_{k} k! [z^k] \prod S_j(z)$，直接卷就行了，时间复杂度是 $O((\sum a_i)^2)$。

### 完整代码：

```cpp
#include<bits/stdc++.h>
#define fi first
#define se second
#define lowbit(x) ((x) & (-(x)))
using namespace std;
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
inline void write(ll x){
	if(x < 0){
		putchar('-');
		x = -x;
	}
	if(x > 9)
	  write(x / 10);
	putchar(x % 10 + '0');
}
inline void getadd(int &x, int y){
	x = (x + y >= mod) ? (x + y - mod) : (x + y);
}
inline int add(int x, int y){
	return (x + y >= mod) ? (x + y - mod) : (x + y);
}
inline void getdec(int &x, int y){
	x = (x < y) ? (x - y + mod) : (x - y);
}
inline int dec(int x, int y){
	return (x < y) ? (x - y + mod) : (x - y);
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
int n, k, mx;
int a[N], p[N], fac[N], ifac[N], ans[N], rans[N], h[N], w[N][N];
inline void init(){
	fac[0] = fac[1] = 1;
	for(int i = 2; i < N; ++i)
	  fac[i] = 1ll * fac[i - 1] * i % mod;
	ifac[N - 1] = qpow(fac[N - 1], mod - 2);
	for(int i = N - 2; i >= 0; --i)
	  ifac[i] = 1ll * (i + 1) * ifac[i + 1] % mod;
}
inline void getp(){ // p * (x - x^k) / (1 - x^k)
	// for p / (1 - x^k) -> p * (1 + x^k + x^2k + ....) 
	for(int i = k; i <= mx; ++i)
	  getadd(p[i], p[i - k]);
	// for p * (x - x^k)
	for(int i = mx; i >= 1; --i){
		if(i >= k)
		  p[i] = dec(p[i - 1], p[i - k]);
		else
		  p[i] = p[i - 1];
	}
	p[0] = 0;
}
int main(){
	freopen("me.in", "r", stdin);
	freopen("me.out", "w", stdout);
	init();
	n = read(), k = read();
	for(int i = 1; i <= n; ++i){
		a[i] = read();
		mx = max(mx, a[i]);
	}
	p[0] = 1;
	for(int i = 0; i <= mx; ++i)
	  w[0][i] = p[i];
	for(int i = 1; i <= mx; ++i){
		getp();
		for(int j = 0; j <= mx; ++j)
		  w[i][j] = p[j];
	}
	ans[0] = 1;
	int S = 0;
	for(int i = 1; i <= n; ++i){
		for(int j = 0; j <= a[i]; ++j)
		  h[j] = 1ll * ifac[j] * w[j][a[i]] % mod;
		for(int j = 0; j <= S; ++j)
		  for(int k = 0; k <= a[i]; ++k)
		    getadd(rans[j + k], 1ll * ans[j] * h[k] % mod);
		S += a[i];
		for(int j = 0; j <= S; ++j){
			ans[j] = rans[j];
			rans[j] = 0;
		}
	}
	int Ans = 0;
	for(int i = 0; i <= S; ++i)
	  getadd(Ans, 1ll * fac[i] * ans[i] % mod);
	write(Ans);
	return 0;
}
/*
me.exe < me1.in > me1.ans
me.exe < me2.in > me2.ans
me.exe < me3.in > me3.ans
me.exe < me4.in > me4.ans
me.exe < me5.in > me5.ans
me.exe < me6.in > me6.ans

fc me1.ans me1.out
fc me2.ans me2.out
fc me3.ans me3.out
fc me4.ans me4.out
fc me5.ans me5.out
fc me6.ans me6.out
*/

```
