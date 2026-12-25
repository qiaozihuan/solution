### 思路：

容易发现只要有任何一次区间选择的不同，那么 $K$ 就不同；于是求的是删空整个序列的本质不同方案数。

比较套路了，因为是删区间，正着做的话两边状态不连续不好做，考虑倒着做，若最后一步删了 $p_1, \cdots, p_k$ 这个子序列，将序列分为了 $k + 1$ 段，每段都要删空。

考虑知道 $p$ 怎么知道方案数，你发现还需要知道每个段操作了几次删完，不然无法进行段的合并，设 $h_i$ 表示第 $i$ 个段删的次数，对应的方案数是 $f_i$；那么合并两个段 $i, j$ 后的方案数是 $\binom{h_i + h_j}{h_i} f_i f_j$，依次合并每个段即可。

于是想到 $dp_{l, r, k}$ 表示区间 $[l, r]$ 删了 $k$ 次后删完的方案数，然后考虑子序列形式的转移，定义 $f_{i, j}$ 表示考虑子序列最后结尾的若是 $i$，前面 $[l, i]$ 被子序列隔开的段总共删了 $j$ 次删空的方案数。

转移时枚举子序列中上一个数，或者自己是第一个数，然后枚举隔开的段的删除次数转移：

$$f_{i, j} = dp_{l, i - 1, j} + \sum_{lst = l}^{i - 1} [a_i = a_{lst}] \sum_{t} \binom{j}{t} dp_{lst + 1, i - 1, t} f_{lst, j - t}$$

那么可以得到：

$$dp_{l, r, k} = \sum_{i, j} f_{i, j} dp_{i + 1, r, k - j - 1} \binom{k - 1}{j}$$

让 $f$ 和 $dp$ 一起转移就是 $O(n^5)$。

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
const int N = 61, mod = 1e9 + 7;
inline ll read(){
	ll x = 0, f = 1;
	char c = getchar();
	while(c < '0' || c > '9'){
		if(c == '-') f = -1;
		c = getchar();
	}
	while(c >= '0' && c <= '9'){
		x = (x << 1) + (x << 3) + (c ^ 48);
		c = getchar();
	}
	return x * f;
}
inline void write(ll x){
	if(x < 0){ putchar('-'); x = -x; }
	if(x > 9) write(x / 10);
	putchar(x % 10 + '0');
}
int n, ans;
int a[N];
int dp[N][N][N], f[N][N], C[N][N];
inline void getadd(int &x, int y){
	x = (x + y >= mod) ? (x + y - mod) : (x + y);
}
inline int add(int x, int y){
	return (x + y >= mod) ? (x + y - mod) : (x + y);
}
bool End;
int main(){
	//open("jam.in", "jam.out");
	n = read();
	for(int i = 1; i <= n; ++i)
	  a[i] = read();
	for(int i = 0; i <= n; ++i){
		C[i][0] = 1;
		for(int j = 1; j <= i; ++j)
		  C[i][j] = add(C[i - 1][j], C[i - 1][j - 1]);
	}
	for(int l = n; l >= 1; --l){
		memset(f, 0, sizeof(f));
		dp[l][l - 1][0] = 1;
		for(int r = l; r <= n; ++r){
			for(int j = 0; j <= r - l + 1; ++j){
				f[r][j] = dp[l][r - 1][j];
				for(int lst = l; lst < r; ++lst){
					if(a[lst] != a[r])
					  continue;
					if(lst + 1 == r){
						getadd(f[r][j], f[lst][j]);
						continue;
					}
					for(int t = 1; t <= j; ++t)
					  getadd(f[r][j], 1ll * C[j][t] * dp[lst + 1][r - 1][t] % mod * f[lst][j - t] % mod);
				}
			}
//			if(l == 1 && r == 2)
//			  cerr << f[1][0] << ' ' << f[2][2] << '\n';
			for(int k = 1; k <= r - l + 1; ++k)
			  for(int i = l; i <= r; ++i)
			    for(int j = 0; j <= k - 1; ++j)
				  getadd(dp[l][r][k], 1ll * f[i][j] * (i == r ? (k == j + 1) : dp[i + 1][r][k - j - 1]) % mod * C[k - 1][j] % mod);
//			for(int k = 1; k <= r - l + 1; ++k)
//			  for(int i = l; i <= r; ++i)
//				for(int j = 0; j <= k - 1; ++j)			
//			      if(l == 1 && r == 2 && k == 2 && f[i][j])
//					cerr << i << ' ' << j << ' ' << f[i][j] << '\n';
		}
	}
//	cerr << dp[1][1][0] << '\n';
	for(int i = 1; i <= n; ++i)
	  getadd(ans, dp[1][n][i]);
//	for(int l = 1; l <= n; ++l)
//	  for(int r = l; r <= n; ++r)
//	    for(int k = 1; k <= r - l + 1; ++k)
//		  cerr << '[' << l << ',' << r << ']' << ',' << k << ':' << dp[l][r][k] << '\n';
	write(ans);
	return 0;
}****
```
