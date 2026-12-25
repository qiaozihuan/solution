### 思路：

先推一波式子：

$$\begin{aligned} LHS &= \sum_{i = 1}^n \sum_{j = 1}^n \mu(ij) ij \\ &= \sum_{i = 1}^n \sum_{j = 1}^n [\gcd(i, j) = 1] \mu(i)  \mu(j) ij \\ &= \sum_{i = 1}^n i\mu(i) \sum_{j = 1}^n j \mu(j)\sum_{d \mid \gcd(i, j)} \mu(d) \\ &= \sum_{d = 1}^n \mu(d) \sum_{i = 1}^n [d \mid i]  i \mu(i)  \sum_{j = 1}^n [d \mid j] j \mu(j)  \\ &= \sum_{d = 1}^n \mu(d) \left( \sum_{i = 1}^n [d \mid i] i \mu(i)\right)^2 \\ &= \sum_{d = 1}^n \mu(d) \left( \sum_{i = 1}^{\lfloor \frac{n}{d} \rfloor} id \mu(id) \right)^2 \\ &= \sum_{d = 1}^n d^2 \mu(d) \left( \sum_{i = 1}^{\lfloor \frac{n}{d} \rfloor} i \mu(id)\right)^2 \end{aligned}$$

定义：

$$F(m, d) = \sum_{i = 1}^m i \mu(id)$$

显然有：

$$F(m, d) = F(m - 1, d) + m \mu(md)$$

故答案应该是：

$$\sum_{d = 1}^n d^2 \mu(d) F(\lfloor \frac{n}{d} \rfloor, d)^2$$

看起来不太能整除分块的样子，但是由于 $F(m, d)$ 满足 $md \le n$，故总的 $F(m, d)$ 的情况数是 $O(N \ln N)$ 的。

故提前预处理好 $d^2 \mu(d) F(m, d)^2$ 的前缀和后，整除分块即可，时间负责度为 $O(N \ln N + T \sqrt{N})$。

### 完整代码：

```cpp
#include<bits/stdc++.h>
#define lowbit(x) x & (-x)
#define ls(k) k << 1
#define rs(k) k << 1 | 1
#define fi first
#define se second
#define mkp(x, y) make_pair(x, y)
#define open(s1, s2) freopen(s1, "r", stdin), freopen(s2, "w", stdout);
using namespace std;
typedef __int128 __;
typedef long double lb;
typedef double db;
typedef unsigned long long ull;
typedef long long ll;
typedef unsigned int uint;
bool Begin;
const int N = 1e6 + 10, mod = 998244353;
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
int T, n, cnt, ans;
int mu[N], pri[N];
bool vis[N];
vector<int> a[N];
inline void init(){
	mu[1] = 1;
	for(int i = 2; i < N; ++i){
		if(!vis[i]){
			mu[i] = mod - 1;
			pri[++cnt] = i;
		}
		for(int j = 1; j <= cnt && 1ll * i * pri[j] < N; ++j){
			vis[i * pri[j]] = 1;
			if(i % pri[j] == 0){
				mu[i * pri[j]] = 0;
				break;
			}
			mu[i * pri[j]] = (mod - mu[i]) % mod;
		}
	}
	a[1].resize(1e6);
	for(int d = 1; d <= 1e6; ++d)
	  a[1][d] = mu[d];
	for(int m = 2; m <= 1e6; ++m){
		a[m].resize((1e6 + m - 1) / m + 1);
		for(int d = 1; 1ll * d * m <= 1e6; ++d)
		  a[m][d] = (a[m - 1][d] + 1ll * m * mu[m * d] % mod) % mod;
	}
	for(int m = 1; m <= 1e6; ++m)
	  for(int d = 1; 1ll * d * m <= 1e6; ++d)
	    a[m][d] = (a[m][d - 1] + 1ll * d * d % mod * mu[d] % mod * a[m][d] % mod * a[m][d] % mod) % mod;
}
inline int ask(int x, int l, int r){
	return (a[x][r] - a[x][l - 1] + mod) % mod;
}
inline void solve(){
	ans = 0;
	n = read();
	for(int l = 1, r; l <= n; l = r + 1){
		r = n / (n / l);
		ans = (ans + ask(n / l, l, r)) % mod;
	}
	write(ans);
	putchar('\n');
}
bool End;
int main(){
	init();
	T = read();
	while(T--)
	  solve();
	cerr << '\n' << abs(&Begin - &End) / 1048576 << "MB";
	return 0;
}
```
