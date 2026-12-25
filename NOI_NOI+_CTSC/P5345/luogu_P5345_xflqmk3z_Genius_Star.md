粉兔在讲什么玩意。

### 题意：

求最小的 $x$ 使得对于任意 $i$ 满足 $k_i^x \equiv r_i \pmod {g_i}$。

### 思路：

显然，你需要找到满足 $k_i^{x_i} \equiv r_i \pmod {g_i}$ 这个方程的解的性质。

先考虑特殊性质，即 $g_i$ 都是质数时；显然可以 BSGS 求出最小的解 $x'_i$，然后因为 $\gcd(k_i, g_i) = 1$，于是 $k_i$ 存在阶 $\delta_{g_i}(k_i)$，满足 $k_i^{\delta_{g_i}(k_i)} \equiv 1 \pmod {g_i}$；那么循环节就是 $\delta_{g_i}(k_i)$，于是 $x_i$ 只需要满足 $x_i \equiv x'_i \pmod {\delta_{g_i}(k_i)}$；求阶可以使用阶的判定定理或者直接 BSGS，都是根号的。

那么此时相当于解这个同余方程组：

$$\begin{cases} x \equiv x'_1  \pmod {\delta_{g_1}(k_1)} \\ \cdots \\  x \equiv x'_n \pmod {\delta_{g_n}(k_n)}\end{cases}$$

直接 exCRT 即可。

现在考虑 $g_i$ 不一定是质数，那么很多性质不再满足；例如 $k_i$ 不一定存在阶，就不容易找到其的幂次的循环节。

考虑 exBSGS 的流程，将方程化为：

$$\frac{k_i^k}{d_1\cdots d_k} k_i^{x_i - k} \equiv \frac{r_i}{d_1\cdots d_k} \pmod {\frac{g_i}{d_1 \cdots d_k}}$$

此时 $\gcd(k_i, \frac{g_i}{d_1 \cdots d_k}) = 1$，那么：

$$k_i^{x_i - k} \equiv \frac{r_i}{d_1\cdots d_k} (\frac{k_i^k}{d_1\cdots d_k} )^{-1} \pmod {\frac{g_i}{d_1 \cdots d_k}}$$

此时 $k$ 就存在阶了，先算出此时的最小解 $x_i'$，就可以得到：

$$x_i \equiv x_i' + k \pmod{\delta_{\frac{g_i}{d_1 \cdots d_k}}(k_i)}$$

然后这里，可能阶是小于最小解 $x_i' + k$ 的，也就是你有一个限定解 $\ge lim$ 的限制，最后再处理即可。

细节比较多，例如当 $x_i < k$ 时就满足 $k_i^{x_i} \equiv r_i \pmod {g_i}$ 时，不存在循环节，只有唯一解。

还有当 $r_i = 1$ 时要特别，因为最小解是 $0$，存在阶当且仅当 $\gcd(k_i, g_i) = 1$，此时有循环节。

最后还有一个 $ans > 10^9$ 的特判。

时间复杂度是 $O(n \sqrt{w})$。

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
const int inf = 1e9;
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
int n, k, g, r, d, ans = -1;
int flag = 0;
unordered_map<int, int> mp;
inline int qpow(int a, int b, int p){
	int ans = 1;
	while(b){
		if(b & 1)
			ans = 1ll * ans * a % p;
		a = 1ll * a * a % p;
		b >>= 1;
	}
	return ans;
}
inline int solve(int a, int b, int p, bool f = 0){
	if(!f && (b == 1 || p == 1))
		return 0;
	mp.clear();
	int m = sqrt(p) + 1, now = 1;
	for(int i = 0; i < m; ++i){
		mp[1ll * b * now % p] = i;
		now = 1ll * now * a % p;
	}
	int x = qpow(a, m, p);
	now = 1;
	for(int i = 1; i <= m; ++i){
		now = 1ll * now * x % p;
		if(mp.count(now))
			return i * m - mp[now];
	}
	return -1;
}
inline int exgcd(int a, int b, int & x, int & y) {
	if (b == 0) {
		x = 1;
		y = 0;
		return a;
	}
	int x1, y1, d;
	d = exgcd(b, a % b, x1, y1);
	x = y1, y = x1 - a / b * y1;
	return d;
}
inline int inv(int a, int p){
	int x = 0, y = 0;
	exgcd(a, p, x, y);
	if(x < 0)
		x += p;
	return x;
}
inline int exBSGS(int a, int b, int p){
	a %= p, b %= p;
	if(b == 1){
		if(__gcd(a, p) == 1)
			d = solve(a, 1, p, 1);
		return 0;
	}
	int _a = a, _b = b, _p = p;
	bool flag = 0;
	int now = 1, sum = 0, ans = 0, _ans = 0;
	vector<int> V;
	while(__gcd(a, p) != 1){
		++sum;
		now = 1ll * now * _a % _p;
		int d = __gcd(a, p);
		if(now == _b){
			if(__gcd(a % (p / d), p / d) != 1 || b % d != 0){
				ans = sum;
				break;
			}
			else if(!_ans)
				_ans = sum;
		}
		if(b % d != 0){
			flag = 1;
			break;
		}
		b /= d, p /= d;
		V.push_back(a / d);
		a %= p;
//		cerr << "Yes\n";
	}
	if(flag)
		return -1;
	if(ans)
		return ans;
	for(auto v : V)
		b = 1ll * b * inv(v, p) % p;
//	cerr << "get: " << b << '\n';
	ans = solve(a, b, p);
	if(ans == -1)
		return -1;
	d = solve(a, 1, p, 1);
//	cerr << d << '\n';
	if(_ans)
		return _ans;
	return ans + sum;
}
namespace CRTll{
	inline ll exgcd(ll a, ll b, ll & x, ll & y) {
		if (b == 0) {
			x = 1;
			y = 0;
			return a;
		}
		ll x1, y1, d;
		d = exgcd(b, a % b, x1, y1);
		x = y1, y = x1 - a / b * y1;
		return d;
	}
	inline ll inv(ll a, ll p){
		ll x = 0, y = 0;
		exgcd(a, p, x, y);
		if(x < 0)
			x += p;
		return x;
	}
	inline pair<ll, ll> merge(ll a, ll mod1, ll b, ll mod2){
		ll d = __gcd(mod1, mod2);
		ll mod = mod1 / d * mod2;
		ll t = (b % mod2 - a % mod2 + mod2) % mod2;
//		cerr << t << '\n';
		if(t % d != 0)
			return {-1ll, mod};
		ll k = (__)(t / d) * inv(mod1 / d, mod2 / d) % (mod2 / d);
//		cerr << k << ' ' << mod1 << ' ' << a % mod1 << ' ' << (ll)((__)k * mod1 % mod + a % mod1) % mod << '\n';
		return {((__)k * mod1 % mod + a % mod1) % mod, mod};
	}
	inline ll solve(ll n, vector<ll> R, vector<ll> M) {
		ll r = 0, m = 0;
		for(int i = 0; i < n; ++i){
			R[i] %= M[i];
			if(!i)
				r = R[i], m = M[i];
			else{
				auto t = merge(r, m, R[i], M[i]);
				if(t.fi == -1)
					return -1;
				r = t.fi, m = t.se;
			}
		}
//		cerr << r << ' ' << flag << '\n';
		if(r < flag){
			int t = (flag - r + m - 1) / m;
			r += t * m;
		}
		return r;
	}
};
int main(){
//	freopen("A.in", "r", stdin);
//	freopen("A.out", "w", stdout);
	vector<ll> R, M;
	n = read();
	int num = 0;
	for(int i = 1; i <= n; ++i){
		k = read(), g = read(), r = read();
		if(k % g == 0){
			if(r == 1 && k != 1){
				if(ans != -1 && ans != 0){
					puts("Impossible");
					return 0;
				}
				ans = 0;
				continue;
			}
			if(r != g){
				puts("Impossible");
				return 0;
			}
			if(r != 1)
				flag = max(flag, 1);
			continue;
		}
		d = -1;
		int t = exBSGS(k, r, g);
//		cerr << "min: " << t << ' ' << d << '\n'; 
		if(t == -1){
			puts("Impossible");
			return 0;
		}
		if(d == -1){
			if(ans != -1 && ans != t){
				puts("Impossible");
				return 0;				
			}
			ans = t;
			continue;
		}
		flag = max(flag, t);
		if(ans != -1 && ans % d != t){
			puts("Impossible");
			return 0;			
		}
		R.push_back(t);
		M.push_back(d);
		++num;
//		cout << "x = " << t << " pmod " << d << '\n';
		// x \equiv t \pmod d
	}
//	cerr << flag << '\n';
	if(!num){
		if(ans < flag && ans != -1)
			puts("Impossible");
		else
			write(max(ans, flag));
	}
	else{
		int h = CRTll::solve(num, R, M);
		if(ans != -1 && ans != h){
			puts("Impossible");
			return 0;
		}
		ans = h;
		if(ans == -1 || ans > inf)
			puts("Impossible");
		else
			write(ans);
	}
	return 0;
}
```
