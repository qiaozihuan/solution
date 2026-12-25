## 前言：

计数转换能力约等于棍母，学了这么久不会全期望公式的来。

## 分析：

按照题面对时间轴进行 dp 就像扫描线计算矩形面积并使用单位矩形扫描法。在这个题的体现就是转移会导致状态数量爆炸。（需要知道所有颜色的出现次数）

换个角度，不需要知道所有颜色的具体出现次数，而是考虑计算答案需要什么，容易发现单个查询其实就是 $\frac{m}{s}$，$m$ 是剩余个数最多的球的剩余个数，$s$ 就是总共剩余个数。我们只需要知道某个局面的 $m$，$s$，实际上就可以知道这个局面单步查询的期望了。因此，设 $cnt_{m,s}$ 表示剩余球个数最多的那个颜色，剩下了 $m$ 个球，总共剩余 $s$ 个球，达成这种局面的方案数，利用全期望公式（实际上就是发生事件权重乘以两层概率），答案可以写成：

$$
\sum\limits_{m,s} \frac{m}{s} \times \frac{cnt_{m,s}}{n\times k \choose s}
$$

考虑如何求解 $cnt_{m,s}$，设计 $f_{m,q,s}$ 表示剩余球最多 $m$ 个（不一定顶满），考虑了 $q$ 种颜色并总共剩余 $s$ 个求的方案数。则 $cnt_{m,s}=f_{m,k,s}-f_{m-1,k,s}$。转移 $f$ 的时候则考虑批量加入剩余个数为 $m$ 的颜色，即 $f_{m,q,s+jm} \leftarrow f_{m-1,q-j,s} \times {q \choose j} \times {n \choose m}^j$，含义就是对选择做前缀和，先选出颜色种类再选出单个颜色的具体的球。

于是这道题做完了，记得卡常，时间 $\mathcal{O}(n^2k^3)$，空间可以滚动掉。


```cpp
# include <bits/stdc++.h>
# define int long long 
using namespace std ; 
constexpr int mod = 998244353 , N = 8001 ; 
int n , k , fac[N] , ifac[N] , dp[12][N] , ndp[12][N] , res , qpwc[805][805] , iqpws[N] , is[N] ; 
static inline void add ( int & x , int y ) { x += y , (x > mod ? x -= mod : x = x) ; }
static inline int qpw ( int a , int b ) { int z = 1 ; for ( ; b ; b >>= 1 ) { if ( b & 1 ) z = 1ll * z * a % mod ; a = 1ll * a * a % mod ; } return z % mod ; }
static inline int C ( int n , int m ) { if ( n < 0 || m < 0 || n < m ) return 0 ; return 1ll * fac[n] * ifac[m] % mod * ifac[n - m] % mod ;  }
signed main () {
    ios::sync_with_stdio ( false ) , cin.tie ( 0 ) ; 
    cin >> n >> k ; 
    fac[0] = ifac[0] = 1 ; 
    for ( int i = 1 ; i < N ; ++ i ) fac[i] = fac[i - 1] * i % mod ; 
    ifac[N - 1] = qpw ( fac[N - 1] , mod - 2 ) ; 
    for ( int i = N - 2 ; i ; i -- ) ifac[i] = ifac[i + 1] * (i + 1) % mod ; 
    for ( int i = 0 ; i <= k ; ++ i ) dp[i][0] = 1 ; 
    for ( int mx = 1 ; mx <= n ; ++ mx ) for ( int j = 0 ; j <= k ; ++ j ) qpwc[mx][j] = qpw ( C ( n , mx ) , j ) ;
    for ( int i = 0 ; i <= n * k ; ++ i ) iqpws[i] = qpw ( C ( n * k , i ) , mod - 2 ) , is[i] = qpw ( i , mod - 2 ) ; 
    for ( int mx = 1 ; mx <= n ; ++ mx ) {
        for ( int i = 0 ; i <= k ; ++ i ) memset ( ndp[i] , 0 , sizeof ndp[i] ) ; 
        for ( int q = 0 ; q <= k ; ++ q ) {
            for ( int j = 0 ; j <= q ; ++ j ) {
                for ( int s = 0 ; s + j * mx <= n * k ; ++ s ) 
                add ( ndp[q][s + j * mx] , dp[q - j][s] * C ( q , j ) % mod * qpwc[mx][j] % mod ) ;
            }
        }
        for ( int s = 0 ; s <= n * k ; ++ s ) {
            int cnt = ndp[k][s] - dp[k][s] ; 
            ( cnt < 0 ? cnt += mod : cnt = cnt ) ; 
            int Pok = cnt * iqpws[s] % mod ; 
            add ( res , Pok * mx % mod * is[s] % mod ) ;  
        }
        for ( int i = 0 ; i <= k ; ++ i ) memcpy ( dp[i] , ndp[i] , sizeof ndp[i] ) ;
    }
    return cout << res << '\n' , 0 ; 
}
/*
对着时间轴扫是没有前途的，因为你需要知道前置状态，这个时候不妨一次性把某种颜色加入到上界，这样子这个上界就不会变了，
因此我可以设计f_{q,s}表示考虑q种颜色，并且总共剩下s个球方案，转移按照上界逐层转移即可，答案就是达到上界的期望*达到局面的概率，
*/
```
