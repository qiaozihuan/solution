单位根反演宝宝题。

### 思路：

直接单位根反演推式子：

$$\begin{aligned} LHS &= \sum_{i = 0}^n [k \mid i] \binom{n}{i} f_i \\ &= \sum_{i = 0}^n \left(\frac{1}{k}  \sum_{j = 0}^{k - 1} \omega^{ij}\right) \binom{n}{i} f_i \\ &= \frac{1}{k} \sum_{j = 0}^{k - 1} \sum_{i = 0}^n \binom{n}{i} (\omega^j)^i f_i\end{aligned}$$

你发现不太好做了，怎么办？考虑后面那个很像二项式定理的形势，注意到 $f_i = \left( \begin{bmatrix} 1 & 0 \end{bmatrix} \times \begin{bmatrix} 1 & 1 \\ 1 & 0 \end{bmatrix}^i \times \begin{bmatrix} 1 \\ 0 \end{bmatrix} \right)$，于是带进去相当于求：

$$\begin{aligned} LHS &= \frac{1}{k} \sum_{j = 0}^{k - 1} \sum_{i = 0}^n \binom{n}{i} (\omega^j)^i f_i \\&= \begin{bmatrix} 1 & 0 \end{bmatrix}\frac{1}{k} \sum_{j = 0}^{k - 1} \sum_{i = 0}^n \binom{n}{i} (\begin{bmatrix} 1 & 1 \\ 1 & 0 \end{bmatrix}  \omega^j)^i \begin{bmatrix} 1 \\ 0 \end{bmatrix}\\ &= \begin{bmatrix} 1 & 0 \end{bmatrix}\frac{1}{k} \sum_{j = 0}^{k - 1} \left( \begin{bmatrix} 1 & 1 \\ 1 & 0 \end{bmatrix}  \omega^j + \begin{bmatrix} 1 & 0 \\ 0 & 1 \end{bmatrix} \right)^n \begin{bmatrix} 1 \\ 0 \end{bmatrix}\end{aligned}$$

于是求出 $\omega$ 后就可以矩阵快速幂做到 $O(k w^3 \log n)$，其中 $w = 2$。

考虑如何求 $\omega$，即解 $\omega^k \equiv 1 \pmod p$ 这个方程，因为 $p$ 是质数有原根 $g$，即 $g^{p - 1} \equiv 1 \pmod p$，注意到题目保证了 $k \mid p - 1$，于是 $(g^{\frac{p - 1}{k}})^k \equiv 1 \pmod p$，那么 $\omega \equiv g^{\frac{p - 1}{k}} \pmod p$。

于是时间复杂度是 $O(T(kw^3 \log n + \sqrt p + p^{0.25} \log p))$。

### 完整代码：

```cpp
#include<bits/stdc++.h>
#include<ext/pb_ds/assoc_container.hpp>
#include<ext/pb_ds/hash_policy.hpp>
#define Add(x, y) (x + y >= mod) ? (x + y - mod) : (x + y)
#define lowbit(x) x & (-x)
#define pi pair<ll, ll>
#define pii pair<ll, pair<ll, ll>>
#define iip pair<pair<ll, ll>, ll>
#define ppii pair<pair<ll, ll>, pair<ll, ll>>
#define ls(k) k << 1
#define rs(k) k << 1 | 1
#define fi first
#define se second
#define full(l, r, x) for(auto it = l; it != r; ++it) (*it) = x
#define Full(a) memset(a, 0, sizeof(a))
#define open(s1, s2) freopen(s1, "r", stdin), freopen(s2, "w", stdout);
#define For(i, l, r) for(register int i = l; i <= r; ++i)
#define _For(i, l, r) for(register int i = r; i >= l; --i)
using namespace std;
using namespace __gnu_pbds;
typedef double db;
typedef unsigned long long ull;
typedef long long ll;
bool Begin;
const int N = 2; 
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
ll n;
int T, k, p, pn;
vector<int> V;
inline void getadd(int &a, int b){
	a = (a + b >= p) ? (a + b - p) : (a + b);
}
inline int add(int a, int b){
	return (a + b >= p) ? (a + b - p) : (a + b);
}
struct Mat{
	int a[N][N];
	Mat(){
		a[0][0] = a[0][1] = a[1][0] = a[1][1] = 0;
	}
	inline int* operator[](int i){
		return a[i];
	}
	inline friend Mat operator*(Mat a, Mat b){
		Mat ans;
		for(int i = 0; i < 2; ++i)
			for(int j = 0; j < 2; ++j)
				for(int k = 0; k < 2; ++k)
					getadd(ans[i][j], 1ll * a[i][k] * b[k][j] % p);
		return ans;
	}
	inline friend Mat operator*(Mat a, int k){
		Mat ans;
		for(int i = 0; i < 2; ++i)
			for(int j = 0; j < 2; ++j)
				ans[i][j] = 1ll * a[i][j] * k % p;
		return ans;
	}	
	inline friend Mat operator+(Mat a, Mat b){
		Mat ans;
		for(int i = 0; i < 2; ++i)
			for(int j = 0; j < 2; ++j)
				ans[i][j] = add(a[i][j], b[i][j]);
		return ans;
	}
}I, me, base;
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
inline void get(int x){
	V.clear();
	for(int i = 2; i * i <= x; ++i){
		if(x % i == 0){
			V.push_back(i);
			while(x % i == 0)
				x /= i;
		} 
	}
	if(x > 1)
		V.push_back(x);
}
inline bool chk(int x){
	if(__gcd(x, p) != 1)
		return 0;
	for(auto v : V)
		if(qpow(x, pn / v, p) == 1)
			return 0;
	return 1;
}
inline int FindMin(){
	int g = 0;
	while(1){
		++g;
		if(chk(g))
			break;
	}
	return g;
}
inline Mat qpow(Mat a, ll b){
	Mat ans;
	ans[0][0] = ans[1][1] = 1, ans[0][1] = ans[1][0] = 0;
	while(b){
		if(b & 1)
			ans = ans * a;
		a = a * a;
		b >>= 1;
	}
	return ans;
}
inline void solve(){
	n = read(), k = read(), p = read();
	pn = p - 1;
	get(pn);
	int g = FindMin();
	int omega = qpow(g, (p - 1) / k, p), now = 1;
//	cerr << omega << '\n';
	me[0][0] = 1, me[0][1] = me[1][0] = me[1][1] = 0;
	Mat sum;
	for(int j = 0; j < k; ++j){
		sum = (sum + qpow(((base * now) + I), n));
		now = 1ll * now * omega % p;
	}
	me = me * sum;
	write(1ll * me[0][0] * qpow(k, p - 2, p) % p);
	putchar('\n');
}
bool End;
int main(){
	base[0][0] = base[0][1] = base[1][0] = 1;
	I[0][0] = I[1][1] = 1;
	T = read();
	while(T--)
		solve();
	cerr << '\n' << abs(&Begin - &End) / 1048576 << "MB";
	return 0;
}
```
