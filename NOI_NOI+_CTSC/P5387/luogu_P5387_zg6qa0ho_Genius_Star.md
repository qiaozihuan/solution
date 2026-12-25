### 思路：

[**或许更好的阅读体验。**](https://www.cnblogs.com/rgw2010/p/18631656)

涉及到博弈论知识，注意到这个游戏对每个位置是相对独立的，于是考虑求出每个位置的 $SG$，然后算出所有 $SG$ 的异或和，若不为 $0$，则先手必胜。

考虑分讨算 $SG$ 值：

- 若 $x = 0$，显然 $SG(x) = 0$。

- 若 $x = 2^k$，那么 $y$ 只能选择 $2^k$，所以 $SG(2^k) = 1$。

- 若 $x = 2^k + p(0 \le p  < 2^k)$：

  - 若 $y = q(0 < q < 2^k)$，显然我们可以通过调整 $q$ 的每一个二进制位，使得 $x \oplus y$ 取遍 $[2^k, 2^k + p)$。
 
  - 若 $y = 2^k + q(0 < q \le q)$，那么 $x \oplus y = p \oplus q$，且要使得 $p \oplus q \le p$，故 $p \oplus q$ 的最高位为 $\lfloor \log_2(p) \rfloor$。
 
- 故考虑构造 $SG(x) = p + 1$，显然由于取遍了 $[2^k, 2^k + p)$，其 $\operatorname{MEX}$ 至少为 $p + 1$；又由于 $p \oplus q$ 的最高位为 $\lfloor \log_2(p) \rfloor$，故 $SG(p \oplus q) < 2^{\lfloor \log_2(p) \rfloor} \le p$。

- 综上 $SG(x) = p + 1$。

故若 $V$ 是先手必胜的，当且仅当 $\bigoplus\limits_{i = 1}^{|V|} SG(V_i) \ne 0$。

考虑动态规划算法，定义 $dp_{i, j}$ 表示 $|V| = i$ 且使得 $SG$ 异或和为 $j$ 的方案数，然后设 $g_i$ 表示 $\sum\limits_{j = 1}^m [SG(j) = i]$，那么转移方程是：

$$dp_i = dp_{i - 1} \oplus g$$

中间是异或卷积；考虑 $FWT$ 变换：

$$FWT(dp_i) = FWT(dp_{i - 1}) FWT(g)$$

这个乘法是按位相乘，故有：

$$FWT(dp_i) = FWT^i(g)$$

那么我们先求出 $FWT(g)$，然后每项更新为 $|V|$ 次方，然后再 $IFWT$ 逆变换即可。

时间复杂度为 $O(m \log m)$。

### 完整代码：

```cpp
 #include<bits/stdc++.h>
#define ls(k) k << 1
#define rs(k) k << 1 | 1
#define fi first
#define se second
#define popcnt(x) __builtin_popcount(x)
#define open(s1, s2) freopen(s1, "r", stdin), freopen(s2, "w", stdout);
using namespace std;
typedef __int128 __;
typedef long double lb;
typedef double db;
typedef unsigned long long ull;
typedef long long ll;
bool Begin;
const int N = 2e6 + 10, M = 21, mod = 998244353;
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
namespace FWT{
	int inv2 = (mod + 1) >> 1;
	int pa[N], pb[N];
	inline void go(int *A, int *B, int n){
		for(int i = 0; i < n; ++i){
			pa[i] = A[i];
			pb[i] = B[i];
		}
	}
	inline void back(int *A, int *B, int n){
		for(int i = 0; i < n; ++i){
			A[i] = pa[i];
			B[i] = pb[i];
		}
	}
	inline void FWT_or(int *A, int n){
		for(int i = 1; i < n; i <<= 1)
		  for(int j = 0; j < n; j += (i << 1))
		    for(int k = 0; k < i; ++k)
		      A[i + j + k] = (A[i + j + k] + A[j + k]) % mod;
	}
	inline void IFWT_or(int *A, int n){
		for(int i = 1; i < n; i <<= 1)
		  for(int j = 0; j < n; j += (i << 1))
		    for(int k = 0; k < i; ++k)
		      A[i + j + k] = (A[i + j + k] + mod - A[j + k]) % mod;
	}
	inline void FWT_or(int *A, int *B, int n, int *ans, bool f = 0){
		if(f)
		  go(A, B, n);
		FWT_or(A, n), FWT_or(B, n);
		for(int i = 0; i < n; ++i)
		  ans[i] = 1ll * A[i] * B[i] % mod;
		IFWT_or(ans, n);
		if(f)
		  back(A, B, n);
	}
	inline void FWT_and(int *A, int n){
		for(int i = 1; i < n; i <<= 1)
		  for(int j = 0; j < n; j += (i << 1))
		    for(int k = 0; k < i; ++k)
		      A[j + k] = (A[j + k] + A[i + j + k]) % mod;
	}
	inline void IFWT_and(int *A, int n){
		for(int i = 1; i < n; i <<= 1)
		  for(int j = 0; j < n; j += (i << 1))
		    for(int k = 0; k < i; ++k)
		      A[j + k] = (A[j + k] + mod - A[i + j + k]) % mod;
	}
	inline void FWT_and(int *A, int *B, int n, int *ans, bool f = 0){
		if(f)
		  go(A, B, n);
		FWT_and(A, n), FWT_and(B, n);
		for(int i = 0; i < n; ++i)
		  ans[i] = 1ll * A[i] * B[i] % mod;
		IFWT_and(ans, n);
		if(f)
		  back(A, B, n);
	}
	inline void FWT_xor(int *A, int n){
		for(int i = 1; i < n; i <<= 1){
			for(int j = 0; j < n; j += (i << 1)){
				for(int k = 0; k < i; ++k){
					int x = A[j + k], y = A[i + j + k];
					A[j + k] = (x + y) % mod;
					A[i + j + k] = (x - y + mod) % mod;
				}
			}
		}
	}
	inline void IFWT_xor(int *A, int n){
		for(int i = 1; i < n; i <<= 1){
			for(int j = 0; j < n; j += (i << 1)){
				for(int k = 0; k < i; ++k){
					int x = A[j + k], y = A[i + j + k];
					A[j + k] = 1ll * (x + y) % mod * inv2 % mod;
					A[i + j + k] = 1ll * (x - y + mod) % mod * inv2 % mod;
				}
			}
		}
	}
	inline void FWT_xor(int *A, int *B, int n, int *ans, bool f = 0){
		if(f)
		  go(A, B, n);
		FWT_xor(A, n), FWT_xor(B, n);
		for(int i = 0; i < n; ++i)
		  ans[i] = 1ll * A[i] * B[i] % mod;
		IFWT_xor(ans, n);
		if(f)
		  back(A, B, n);
	}
};
int n, m, ans, base = 1;
int g[N];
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
bool End;
int main(){
	n = read() % (mod - 1), m = read();
	while(base <= m)
	  base <<= 1;
	for(int i = 1; i <= m; ++i){
		for(int j = M - 1; j >= 0; --j){
			if((i >> j) & 1){
				++g[(i - (1 << j)) + 1];
				break;
			}
		}
	}
	FWT::FWT_xor(g, base);
	for(int i = 0; i < base; ++i)
	  g[i] = qpow(g[i], n);
	FWT::IFWT_xor(g, base);
	for(int i = 1; i < base; ++i)
	  ans = (ans + g[i]) % mod;
	write(ans);
	cerr << '\n' << abs(&Begin - &End) / 1048576 << "MB";
	return 0;
}
```
