大牛逼题。

### 思路：

看到区间 $[l, r]$ 进行操作，不好维护，考虑差分后转化为 $l$ 单点加 $v$，$r$ 单点减 $v$；即令 $d_i = a_{i + 1} - a_i$，则我们可以进行以下操作：

- 选择 $i, v$，令 $d_i \gets d_i + v$。

- 选择 $i, j, v$，令 $d_i \gets d_i + v, d_j \gets d_j - v$，

考虑建模，若进行操作 $1$，就是自环，否则就建一条 $(i, j)$ 的边；此时对于一个 $k$ 个点的联通块：

- 若联通块内元素和为 $0$，那么显然存在一个 $k - 1$ 的方案，构成一棵树。

- 否则不为 $0$，选择一个位置操作自环使得和为 $0$ 后，转化为树的情况，需要 $k$ 次操作。

于是对于问题 $1$，可以转化为将 $S$ 划分为若干个集合，使得和为 $0$ 的集合数量尽可能多。

考虑状压，令 $f_S$ 表示 $S$ 最大可以划分出多少个和为 $0$ 的集合，我们枚举一个和为 $0$ 的子集转移即可。

考虑如何计数，容易发现操作顺序是可以随意排列的，于是最后我们乘上 $ans_1!$ 即可，现在只考虑计数操作的集合个数。

令 $g_S$ 表示在最小操作的前提下的操作方案数，一样考虑子集转移，设枚举子集为 $T$ 表示 $S$ 的 $\text{lowbit}$ 所在的联通块：

- 若 $T$ 的和为 $0$：那么这个联通块是一个树，显然对于任何一个树，都有着不同的操作方案（由叶子向上），于是就是算有标号无根树个数，是 $|T|^{|T| - 2}$。

- 否则，这个联通块是一个树加一个自环，但是注意，一个自环可以是两种操作，即 $[1, i]$ 或者 $[i + 1, n]$，于是要乘上 $2$，以及枚举自环位置，方案数是 $2 |T|^{|T| - 1}$。

最后，为了保证是最小操作数，那么只有当 $[sum_T = 0] + f_{S \oplus T} = f_S$ 时才可以进行转移。

时间复杂度为 $O(3^n)$。

### 完整代码：

```cpp
#include<bits/stdc++.h>
#define ls(k) k << 1
#define rs(k) k << 1 | 1
#define lowbit(x) x & (-x)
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
const int N = 19, M = 1e6 + 10, mod = 1e9 + 7;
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
int n, ans1, ans2;
ll a[N], sum[M];
int s[N], f[M], g[M];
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
	n = read();
	for(int i = 1; i <= n; ++i)
	  a[i] = read();
	--n;
	for(int i = 1; i <= n; ++i)
	  a[i] = a[i + 1] - a[i];
	for(int S = 1; S < (1 << n); ++S)
	  for(int i = 1; i <= n; ++i)
		if((S >> (i - 1)) & 1)
		  sum[S] += a[i];
	s[1] = 1;
	for(int i = 2; i <= n; ++i)
	  s[i] = qpow(i, i - 2);
	for(int S = 1; S < (1 << n); ++S){
		int num = popcnt(S);
		f[S] = !sum[S];
		for(int T = (S - 1) & S; T; T = (T - 1) & S)
		  f[S] = max(f[S], f[S ^ T] + (!sum[T]));
		if(f[S] == 1 && !sum[S])
		  g[S] = s[num];
		if(!f[S])
		  g[S] = 2ll * num * s[num] % mod;
		int x = lowbit(S);
		for(int T = (S - 1) & S; T; T = (T - 1) & S){
			if((T & x) == x && f[S ^ T] + (!sum[T]) == f[S]){
				int vum = popcnt(T);
				if(!sum[T])
				  g[S] = (g[S] + 1ll * g[S ^ T] * s[vum] % mod) % mod;
				else
				  g[S] = (g[S] + 2ll * vum * s[vum] % mod * g[S ^ T] % mod) % mod;
			}
		}
	}
	ans1 = n - f[(1 << n) - 1];
	ans2 = g[(1 << n) - 1];
	for(int i = 1; i <= ans1; ++i)
	  ans2 = 1ll * i * ans2 % mod;
	write(ans1);
	putchar('\n');
	write(ans2);
	//cerr << '\n' << abs(&Begin - &End) / 1048576 << "MB";
	return 0;
}
```
