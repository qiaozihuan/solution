jiazhichen niubi！！！

### 思路：

先二项式硬推式子：

$$\begin{aligned} f(n, x, k) &= \sum_{i = 0}^n (-1)^{\operatorname{popcnt}(i)}(i + x)^k \\ &= \sum_{i = 0}^n (-1)^{\operatorname{popcnt}(i)} \sum_{j = 0}^k \binom{k}{j} x^{k - j} i^j \\ &= \sum_{j = 0}^k \binom{k}{j} x^{k - j} \sum_{i = 0}^n (-1)^{\operatorname{popcnt}(i)} i^j\end{aligned}$$

考虑如何求：

$$g(n, j) = \sum_{i = 0}^n (-1)^{\operatorname{popcnt}(i)} i^j$$

因为是 $\operatorname{popcnt}(i)$ 想到二进制拆一下，设 $n$ 的最高位是 $2^t$，则：

$$\begin{aligned} g(n, j) &= \sum_{i = 0}^{2^t - 1} (-1)^{\operatorname{popcnt}(i)} i^j + \sum_{i = 2^t}^n (-1)^{\operatorname{popcnt}(i)} i^j \\ &= f_{t, j} - \sum_{i = 0}^{n - 2^t} (-1)^{\operatorname{popcnt}(i)} (i + 2^t)^j \\ &= f_{t, j} - f(n - 2^t, 2^t, j)\end{aligned}$$

即：

$$\begin{aligned} f(n, x, k) &=  \sum_{j = 0}^k \binom{k}{j} x^{k - j} g(n, j) \\ &= \sum_{j = 0}^k \frac{k!}{j! (k - j)!}x^{k - j}  g(n, j) \\ &= k! \sum_{j = 0}^k \frac{x^{k - j}}{(k - j)!} \frac{g(n, j)}{j!} \end{aligned}$$

你发现这就是卷积形式的，即：

$$f(n, x, j) = j! [u^j] \left( \left(\sum_{i = 0}^k \frac{x^i}{i!} u^i\right) \times \left( \sum_{i = 0}^k \frac{g(n, i)}{i!} u^i\right)\right)$$

于是求出 $g(n, i)$ 每一项后 NTT 即可求出 $f(n, x, j)$ 的每一项；而求 $g(n, i)$ 相当于求 $f(n - 2^t, 2^t, i)$ 的每一项；于是 $T(n) = k \log k + T(\frac{n}{2})$，则 $T(n) = O(k \log k \log n)$。

现在问题是怎么求 $f_{t, j}$ 的每一项，即：

$$\begin{aligned} f_{t, j} &= \sum_{i = 0}^{2^t - 1} (-1)^{\operatorname{popcnt}(i)} i^j \\ &= \sum_{i = 0}^{2^{t - 1} - 1} (-1)^{\operatorname{popcnt}(i)} i^j + \sum_{i = 2^{t - 1}}^{2^t - 1} (-1)^{\operatorname{popcnt}(i)} i^j \\ &= f_{t - 1, j} - \sum_{i = 0}^{2^{t - 1} - 1} (-1)^{\operatorname{popcnt}(i)} (i + 2^{t - 1})^j \\ &= f_{t - 1, j} - \sum_{l = 0}^j \binom{j}{l} (2^{t - 1})^{j - l} \sum_{i = 0}^{2^{t - 1} - 1} (-1)^{\operatorname{popcnt}(i)} i^l \\ &= f_{t - 1, j} - \sum_{l = 0}^j \binom{j}{l} (2^{t - 1})^{j - l} f_{t - 1, l} \\ &= f_{t - 1, j} - j! \sum_{l = 0}^j \frac{(2^{t - 1})^{j - l}}{(j - l)!} \frac{f_{t - 1, l}}{l!}\end{aligned}$$

发现还是多项式卷积形式，看作 $\sum_{i = 0}^k \frac{(2^{t - 1})^i}{i!} u^i$ 与 $\sum_{i = 0}^k \frac{f_{t - 1, i}}{i!} u^i$
 的卷积即可，直接做也是 $O(k \log k \log n)$。

于是总时间复杂度为 $O(k \log k \log n)$。

### 完整代码：

```cpp
 #include<bits/stdc++.h>
#define lowbit(x) x & (-x)
#define ls(k) k << 1
#define rs(k) k << 1 | 1
#define fi first
#define se second
#define ctz(x) __builtin_ctz(x)
#define popcnt(x) __builtin_popcount(x)
#define open(s1, s2) freopen(s1, "r", stdin), freopen(s2, "w", stdout);
using namespace std;
typedef __int128 __;
typedef long double lb;
typedef double db;
typedef unsigned int uint;
typedef unsigned long long ull;
typedef long long ll;
const int N = 4e5 + 10, M = 40;
const int mod = 998244353, G = 3;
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
namespace NTT{
	int Fc[N], Gc[N], R[N];
	inline void copy(int *F, int *G, int n){
		for(int i = 0; i < n; ++i){
			Fc[i] = F[i];
			Gc[i] = G[i];
		} 
	}
	inline void back(int *F, int *G, int n){
		for(int i = 0; i < n; ++i){
			F[i] = Fc[i];
			G[i] = Gc[i];
		}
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
	inline void NTT(int* A, int n){
		for(int i = 0; i < n; ++i)
		  if(i < R[i])
		    swap(A[i], A[R[i]]);
		for(int siz = 1; siz < n; siz <<= 1){
			int base = qpow(G, (mod - 1) / (siz << 1));
			for(int l = 0; l < n; l += (siz << 1)){
				int now = 1;
				for(int i = 0; i < siz; ++i){
					int x = A[l + i], y = 1ll * A[l + i + siz] * now % mod;
					A[l + i] = (x + y) % mod;
					A[l + i + siz] = (x - y + mod) % mod;
					now = 1ll * now * base % mod;
				}
			}
		}
	}
	inline void INTT(int *A, int n){
		NTT(A, n);
		reverse(A + 1, A + n);
		int inv = qpow(n, mod - 2);
		for(int i = 0; i < n; i++)
		  A[i] = 1ll * A[i] * inv % mod;	
	}
	inline void solve(int *F, int n, int *G, int m, int *ans, bool f = 0){
		int lim = 1;
		while(lim <= n + m)
		  lim <<= 1;
		for(int i = 0; i < lim; ++i)
		  R[i] = (R[i >> 1] >> 1) + (i & 1) * (lim >> 1);
		for(int i = n + 1; i < lim; ++i)
		  F[i] = 0;
		for(int i = m + 1; i < lim; ++i)
		  G[i] = 0;
		if(f)
		  copy(F, G, lim);
		NTT(F, lim);
		NTT(G, lim);
		for(int i = 0; i < lim; ++i)
		  ans[i] = 1ll * F[i] * G[i] % mod;
		INTT(ans, lim);
		if(f)
		  back(F, G, lim);
	}
};
ll n;
int x, k, cnt;
int vum[M];
int a[N], b[N], fac[N], ifac[N];
int F[N], g[N];
int f[M][N];
inline void init(){
    fac[0] = 1;
    for(int i = 1; i < N; ++i)
      fac[i] = 1ll * fac[i - 1] * i % mod;
    ifac[N - 1] = NTT::qpow(fac[N - 1], mod - 2);
    for(int i = N - 2; i >= 0; --i)
      ifac[i] = 1ll * (i + 1) * ifac[i + 1] % mod;
}
inline int getf(int t, int j){
    int sum = 0;
    for(int i = 0; i < (1 << t); ++i){
        if(popcnt(i) & 1)
          sum = (sum - NTT::qpow(i, j) + mod) % mod;
        else
          sum = (sum + NTT::qpow(i, j)) % mod;
    }
    return sum;
}
inline int getF(int n, int x, int k){
    int sum = 0;
    for(int i = 0; i <= n; ++i){
        if(popcnt(i) & 1)
          sum = (sum - NTT::qpow(i + x, k) + mod) % mod;
        else
          sum = (sum + NTT::qpow(i + x, k) % mod) % mod;
    }
    return sum;
}
int main(){
    init();
    n = read(), x = read(), k = read();
    f[0][0] = 1;
    for(int t = 1; (1ll << t) <= n; ++t){
        int base = (1ll << (t - 1)) % mod, now = 1;
        for(int i = 0; i <= k; ++i){
            a[i] = 1ll * f[t - 1][i] * ifac[i] % mod;
            b[i] = 1ll * now * ifac[i] % mod;
            now = 1ll * now * base % mod;
        }
        NTT::solve(a, k, b, k, f[t]);
        for(int i = 0; i <= k; ++i){
            f[t][i] = (f[t - 1][i] - 1ll * fac[i] * f[t][i] % mod + mod) % mod;
            // assert(f[t][i] == getf(t, i));
        }
    }
    for(int i = 0; (1ll << i) <= n; ++i)
      if((n >> i) & 1)
        vum[++cnt] = i;
    int base = (1ll << (vum[1])) % mod, now = 1;
    for(int i = 0; i <= k; ++i){
        F[i] = now;
        now = 1ll * now * base % mod;
    }
    ll all = 0;
    // cerr << f[1][1] << '\n';
    for(int i = 1; i <= cnt; ++i){
        all |= (1ll << vum[i]);
        int base = (i < cnt) ? ((1ll << (vum[i + 1])) % mod) : x;
        int t = vum[i], now = 1;
        for(int i = 0; i <= k; ++i){
            g[i] = (f[t][i] - F[i] + mod) % mod;
            a[i] = 1ll * g[i] * ifac[i] % mod;
            b[i] = 1ll * now * ifac[i] % mod;
            // cout << a[i] << ' ';
            now = 1ll * now * base % mod;
        }
        // cout << '\n';
        NTT::solve(a, k, b, k, F);
        for(int i = 0; i <= k; ++i){
            F[i] = 1ll * fac[i] * F[i] % mod;
            // printf("f(%lld, %d, %d) = %d, real = %d\n", all, (int)base, i, F[i], getF(all, base, i));
            // assert(F[i] == getF(all, base, i));
        }
        // putchar('\n');
    }
    write(F[k]);
    return 0;
}
```
