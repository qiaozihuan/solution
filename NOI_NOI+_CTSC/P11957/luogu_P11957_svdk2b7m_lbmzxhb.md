有趣数论题。

## 思路：

看到 $\text{popcnt}(i)$ 和 $n$ 的数据范围，容易想到数位 dp 与倍增。

令 $dp_{j,k}=\sum_{i=0}^{2^j-1}(-1)^{\text{popcnt}(i)}i^k$，则有：

$$\begin{aligned}dp_{j,k}&=\sum_{i=0}^{2^j-1}(-1)^{\text{popcnt}(i)}i^k\\&=\sum_{i=0}^{2^{j-1}-1}(-1)^{\text{popcnt}(i)}i^k-\sum_{i=0}^{2^{j-1}-1}(-1)^{\text{popcnt}(i)}(i+2^{j-1})^k\\&=dp_{j-1,k}-\sum_{w=0}^k\sum_{i=0}^{2^{j-1}-1}(-1)^{\text{popcnt}(i)}{k\choose w}i^w(2^{j-1})^{k-w}\\&=dp_{j-1,k}-\sum_{w=0}^k{k\choose w}(2^{j-1})^{k-w}\sum_{i=0}^{2^{j-1}-1}(-1)^{\text{popcnt}(i)}i^w\\&=dp_{j-1,k}-\sum_{w=0}^k{k\choose w}(2^{j-1})^{k-w}dp_{j-1,w}\\&=dp_{j-1,k}-\sum_{w+w'=k}\frac{k!}{w!(w')!}(2^{j-1})^{w'}dp_{j-1,w}\\&=dp_{j-1,k}-k!\sum_{w+w'=k}\frac{(2^{j-1})^{w'}}{(w')!}\cdot\frac{dp_{j-1,w}}{w!}\end{aligned}$$

后面的求和显然是卷积，上 NTT 即可。由于 $j\le \log n$，所以这部分的时间复杂度 $O(k\log k\log n)$。

然后考虑求原来的式子。直接求不好做，可以把 $n$ 二进制拆位，对于第 $j$ 位可以这么算：

$$\begin{aligned}\sum_{i=0}^{2^j-1}(-1)^{\text{popcnt}(i)}(i+x)^k&=\sum_{w=0}^k\sum_{i=0}^{2^j-1}(-1)^{\text{popcnt}(i)}{k\choose w}i^wx^{k-w}\\&=\sum_{w=0}^k{k\choose w}x^{k-w}\sum_{i=0}^{2^j-1}(-1)^{\text{popcnt}(i)}i^w\\&=\sum_{w=0}^k{k\choose w}x^{k-w}dp_{j,w}\\&=k!\sum_{w+w'=k}\frac{x^{w'}}{(w')!}\cdot\frac{dp_{j,w}}{w!}\end{aligned}$$

也化成了卷积的形式。但由于这个式子最多求 $\log n$ 次，所以可以暴力求，这部分的时间复杂度 $O(k\log n)$。

总时间复杂度 $O(k\log k\log n)$。

## 代码：

```cpp
#include <bits/stdc++.h>
#define int long long
using namespace std;
const int P(998244353);
template<int P>
struct modint {
private:
    template<typename T>
    inline static const T Down(const T&x) {return x >= P ? x - P : x;}
public:
    unsigned int v;
    modint(unsigned int v=0) : v(v%P) {}
    using mint = modint;
    #define FI friend inline
    FI ostream&operator<<(ostream&o, mint v) {return o<<v.v;}
    FI istream&operator>>(istream&i, mint&v) {int x;return i>>x,v.v=Down(x%P+P),i;}
    FI mint operator+(mint a, mint b) {return Down(a.v + b.v);}
    FI mint operator-(mint a, mint b) {return Down(a.v - b.v + P);}
    FI mint operator*(mint a, mint b) {return 1ull * a.v * b.v % P;}
    FI mint operator/(mint a, mint b) {return a * ~b;}
    FI mint operator^(mint a, int p) {mint r=1; for(; p; p >>= 1, a = a * a) if (p & 1) r = r * a; return r;}
    FI mint operator~(mint a) {return a ^ (P - 2);}
    FI mint operator-(mint a) {return a.v ? P - a.v : 0;}
    FI mint&operator+=(mint&a, mint b) {return a=a+b;}
    FI mint&operator-=(mint&a, mint b) {return a=a-b;}
    FI mint&operator*=(mint&a, mint b) {return a=a*b;}
    FI mint&operator/=(mint&a, mint b) {return a=a/b;}
    FI mint&operator^=(mint&a, int b) {return a=a^b;}
    FI mint&operator++(mint&a) {return a += 1;}
    FI mint&operator--(mint&a) {return a -= 1;}
    FI mint operator++(mint&a, signed) {mint x=a; return ++a, x;}
    FI mint operator--(mint&a, signed) {mint x=a; return --a, x;}
    FI bool operator==(mint a, mint b) {return a.v==b.v;}
    FI bool operator!=(mint a, mint b) {return a.v!=b.v;}
};
typedef modint<998244353> mint;
const int K((1 << 18) + 5), len(1 << 18);
const mint G(3), GI((P+1)/G), rlen((mint)(1)/len);
typedef array<mint, K> Arr;
Arr t1, t2, dp[40], fac, ifac;
int rev[K], n, k, x;
void NTT(Arr&a, int f) {
	for (int i = 0; i < len; i++) if (i < rev[i]) swap(a[i], a[rev[i]]);
	for (int h = 1; h < len; h <<= 1) {
		mint g0 = (f == 1 ? G : GI) ^ ((P - 1) / (h * 2));
		for (int i = 0; i < len; i += h << 1) {
			mint g = 1;
			for (int j = i; j < i + h; j++, g *= g0) {
				mint x = a[j], y = g * a[j + h];
				a[j] = x + y, a[j + h] = x - y;
			}
		}
	}
	if (f == -1) 
		for (int i = 0; i < len; i++) a[i] *= rlen;
}
void init() {
	fac[0] = 1;
	for (int i = 0; i < len; i++) rev[i] = (rev[i >> 1] >> 1) | ((i & 1) << 17);
	for (int i = 1; i < len; i++) fac[i] = fac[i - 1] * i;
	ifac[len - 1] = 1 / fac[len - 1];
	for (int i = len - 1; i; i--) ifac[i - 1] = ifac[i] * i;
}
void work() {
	cin >> n >> x >> k;
	dp[0][0] = 1;
	for (int i = 1; i < 40; i++) {
		mint p2 = (1ll << i - 1) % P;
		for (int j = 0; j <= k; j++) t1[j] = (p2 ^ j) * ifac[j];
		fill(t1.begin() + k + 1, t1.end(), 0);
		dp[i] = t2 = dp[i - 1];
		for (int j = 0; j <= k; j++) t2[j] *= ifac[j];
		NTT(t1, 1), NTT(t2, 1);
		for (int j = 0; j < len; j++) t1[j] *= t2[j];
		NTT(t1, -1);
		for (int j = 0; j <= k; j++) dp[i][j] -= fac[j] * t1[j];
	}//按照上面的式子计算
	n++;//因为直接二进制拆位后计算的结果为 0~n-1 的答案，所以 n++
	mint ans = 0, ff = 1;
	for (int i = 39; ~i; i--) {
		if ((n >> i) & 1) {
			x %= P;
			mint tt = 0, x2 = x;
			for (int j = 0; j <= k; j++) tt += (x2 ^ j) * ifac[j] * dp[i][k - j] * ifac[k - j];
			ans += ff * fac[k] * tt;
			ff = -ff;
			x += 1ll << i;
		}
	}
	cout << ans;
}
signed main() {
	init();
	work();
} 
```
