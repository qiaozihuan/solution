## solution

------

#### 题目

给定 $n \le 10^2\; m \le 2 \times 10^3$ 和一个 $n \times m$ 的矩阵，横行纵列分别表示不同的烹饪方法和主要食材，矩阵上每个数表示会做的不同主菜。对于不同的做菜方案，每个方案至少有一道菜，每个烹饪方法互不相同，每个菜品数量为 $k$ 的方案每种主要食材不超过 $ \lfloor \frac{k}{2} \rfloor $ 个，求方案数对 $998244353$ 取模。

-----

#### 做法

考虑**正难则反**！
- 一共：$total = \prod_{i=1}^n(\sum_{j=1}^m a_{i,j} +1) -1$。
- 不合法方案：因为 $k \le 3 \times  \lfloor \frac{k}{2} \rfloor$ 所以至多有两个大于 $\lfloor \frac{k}{2} \rfloor$ 的，进一步发现至多有一个，就只要枚举这个超过 $\lfloor \frac{k}{2} \rfloor$ 的数再进行转移即可。
  
设 $f_{i,j,k}$ 表示考虑前 $i$ 种，多于 $\lfloor \frac{k}{2} \rfloor$ 的选了 $j$ 个，其他的选了 $k$ 个的方案数。

时间复杂度为 $O(n^3m)$，不太能过。。。。

考虑哪两维可以合并，发现我们不关心 $j,k$，只要知道  $j-k$ 即可。

时间复杂度为 $O(n^2m)$，就能过了。

-----

#### 代码

```cpp

#include<bits/stdc++.h>
#define int long long
const int mod = 998244353;
const int maxn = 105;
const int maxm = 2005;
using namespace std;
int n, m, ans = 1;
int sum[maxn], a[maxn][maxm], f[maxn][maxn << 1];
inline int read()
 {
	int x = 0;
	char ch = getchar();
	for( ; ch < '0' || ch > '9' ; ch = getchar());
	for( ; ch >= '0' && ch <= '9' ; ch = getchar()) x = x * 10 + ch - '0';
	return x;
}
signed main(){
	n = read();
	m = read();
	for(int i = 1; i <= n ;i ++ )
	{
	    for (int j = 1; j <= m ; j ++ )
	    {
	        a[i][j] = read();
	        sum[i] = (sum[i] + a[i][j]) % mod;
	    }
	}
	for(int i = 1; i <= n ; i ++ )
	{
	    ans *= (sum[i] + 1), ans %= mod;
	}
	 -- ans;
	for (int i = 1 ; i <= m ; i ++ )
	{
		f[0][0] = 1;
		for (int j = 1 ; j <= n ; j ++ )
		{
			for(int k = 0; k <= n << 1 ; k ++ )
			{
				f[j][k] += f[j - 1][k] * ((sum[j] + mod- a[j][i]) % mod), f[j][k] %= mod;
				f[j][k + 1] += f[j - 1][k], f[j][k + 1] %= mod;
				f[j][k + 2] += f[j - 1][k] * a[j][i], f[j][k + 2] %= mod;  
			}
		}
		for(int j = n + 1 ; j <= n << 1 ; j ++ ) ans += (mod - f[n][j] % mod), ans %= mod;
		for(int j = 1 ; j <= n  ; j ++ )
		{
		    for (int k = 0 ; k <= (n << 1) + 2 ; k ++ )
		    {
		        f[j][k] = 0; 
		    }
		}
	}
	printf("%lld", ans % mod);
	return 1;
}
```
