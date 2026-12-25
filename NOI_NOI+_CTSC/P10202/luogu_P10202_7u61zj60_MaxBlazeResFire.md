听说省选前写题解可以增加 $\rm RP$！这可能也是退役前最后一篇发布出来的题解了。

考虑从最后一步倒着往前推，看作每次往一个缝隙内插入若干个相同的数。钦定第一步我们在空地放了 $i$ 个数 $c$，那么整个序列就被分为了 $i+1$ 个互不干扰的子问题，这启发我们进行区间 $\rm DP$：记 $f_{l,r,k}$ 表示用 $k$ 步上述过程还原原序列的 $[l,r]$ 的方案数，答案为 $f_{1,n,i}$ 求和。

注意到下一步我们的选择非常多，我们枚举下一步在区间的 $b-1$ 个位置放置某个颜色，贡献是 $\displaystyle f_{l,r,k+1}=k!\sum_{i_0=l-1,i_b=r+1,c_{i_1}=c_{i_2}=\cdots=c_{i_{b-1}},t_1+t_2+\cdots t_b=k}\prod_{j=1}^{b}\frac{f_{i_{j-1}+1,i_j-1,t_j}}{t_j!}$。

这个式子看起来很可以递推拆贡献。记 $g_{l,r,k,c}$ 表示上式在参数 $(l,r,k,c)$ 意义下除以 $k!$ 的值，考虑转移：

当 $[l,r]$ 不含颜色 $c$ 时，值为 $0$。

否则枚举区间内的某个位置 $p$ 的 $c$ 充当最后一个分割点，有

$\displaystyle g_{l,r,i+j,c}\leftarrow\sum_{i}(g_{l,p-1,i,c}+\frac{f_{l,p-1,i}}{i!})\times\sum_j\frac{f_{p+1,r,j,c}}{j!}$，卷积即可。

那么 $f_{l,r,k+1}=k!\times\displaystyle\sum_cg_{l,r,k,c}$。

考虑上述过程的复杂度。对于每个区间 $[l,r]$，我们在所有颜色的意义下会枚举 $r-l+1$ 个数，每次做一次卷积，于是总复杂度 $O(n^5)$，可以通过此题。

```cpp
#include<bits/stdc++.h>
using namespace std;

#define MAXN 55
#define mod 1000000007

int n,a[MAXN],sc[MAXN][MAXN],f[MAXN][MAXN][MAXN],g[MAXN][MAXN][MAXN][MAXN];
int fac[MAXN],inv[MAXN],ifac[MAXN];

inline void chkadd( int &x , int k ){ x += k; if( x >= mod ) x -= mod; }

signed main(){
	fac[0] = inv[1] = ifac[0] = 1;
	for( int i = 1 ; i < MAXN ; i ++ ) fac[i] = 1ll * fac[i - 1] * i % mod;
	for( int i = 2 ; i < MAXN ; i ++ ) inv[i] = 1ll * ( mod - mod / i ) * inv[mod % i] % mod;
	for( int i = 1 ; i < MAXN ; i ++ ) ifac[i] = 1ll * ifac[i - 1] * inv[i] % mod;
	scanf("%d",&n);
	for( int i = 1 ; i <= n ; i ++ ) scanf("%d",&a[i]);
	for( int c = 1 ; c <= n ; c ++ )
		for( int i = 1 ; i <= n ; i ++ ) sc[c][i] = sc[c][i - 1] + ( a[i] == c );
	for( int i = 1 ; i <= n + 1 ; i ++ ) f[i][i - 1][0] = 1;
	for( int i = 1 ; i <= n ; i ++ ) f[i][i][1] = 1;
	for( int i = 1 ; i <= n ; i ++ ) g[i][i][0][a[i]] = 1;
	for( int len = 2 ; len <= n ; len ++ ){
		for( int l = 1 ; l + len - 1 <= n ; l ++ ){
			int r = l + len - 1;
			for( int p = l ; p <= r ; p ++ ){
				int c = a[p];
				for( int s1 = 0 ; s1 <= p - l ; s1 ++ ){
					for( int s2 = 0 ; s2 <= r - p ; s2 ++ ){
						int tmp = g[l][p - 1][s1][c];
						chkadd( tmp , 1ll * f[l][p - 1][s1] * ifac[s1] % mod );
						chkadd( g[l][r][s1 + s2][c] , 1ll * tmp * f[p + 1][r][s2] % mod * ifac[s2] % mod );
					}
				}
			}
			for( int c = 1 ; c <= n ; c ++ )
				for( int k = 0 ; k <= r - l + 1 ; k ++ )
					chkadd( f[l][r][k + 1] , 1ll * fac[k] * g[l][r][k][c] % mod );
		}
	}
	int res = 0;
	for( int i = 1 ; i <= n ; i ++ ) chkadd( res , f[1][n][i] );
	printf("%d\n",res);
	return 0;
}
```
