## 前言：

想思路一分钟，写代码两小时。~~要不是这一题写太久了我也能进一次前三。~~

## 分析：

首先这种东西在 $p,q$ 比较大的时候有效点很少，而比较小的时候可以预处理答案。考虑能不能依据这个来进行根号分治。

具体而言，我们令一个阈值 $B$。

- 对于 $p\leq B,q\leq B$，预处理询问 $(p,x,q,y)$ 的答案。这一步只需要枚举 $(p,x,q,y)$。然后使用前缀和计算答案，因为序列为排列。这一步时间复杂度 $\mathcal{O}(B^3n)$

- 对于 $p\leq B,q>B$ 的情况，用第一种情况处理的前缀和计算小于 $a_j$ 的即可。

- 对于 $p>B,q\leq B$ 的情况，用第一种情况处理的前缀和计算大于 $a_i$ 的即可。

- 对于 $p>B,q>B$，用树状数组维护一下小于 $a_j$ 的个数即可，也可以排序后用一个指针从前往后扫。

总时间复杂度 $\mathcal{O}(B^3n+\frac{mn}{B}\log n)$。当然第二部分和第三部分是 $\frac{mn}{B}$ 的，但我想不出来怎么优化第四部分了，应该是可以用基数排序优化我说的第二种方法的，但反正能过。取 $B=50$ 时运行效果最佳，可以通过。

```cpp
# include <bits/stdc++.h>
# define pb push_back
# define lo(x) ( x & -x )
using namespace std ;
constexpr int N = 5e4 + 5 , B = 50 ;  
int n , m , a[N] , sum[N] ;
basic_string < int > ans[B + 1][B + 1] ; 
int prework[B + 1][B + 1][B + 1][B + 1] , s[B + 1][B + 1][N] ; 
int btree[N] ; 
void alter ( int x , int v ) { for ( int i = x;i < N;i += lo(i) ) btree[i] += v ; } 
int qry ( int x ) { if ( !x ) return 0 ; int z = 0 ; for ( int i = x; i ; i -= lo(i) ) z += btree[i] ; return z ; } 
signed main () {
    ios::sync_with_stdio ( false ) , cin.tie ( 0 ) , cout.tie ( 0 ) ; 
    cin >> n >> m ;
    for ( int i = 1;i <= n;++i ) cin >> a[i] ; 
    for ( int p = 1;p <= B;++p ) for ( int i = 1;i <= n;++i ) ans[p][i % p].pb ( a[i] ) ;  

    for ( int p = 1;p <= B;++p ) for ( int mod = 0;mod < p;++mod ) {
        for ( auto xx : ans[p][mod] ) s[p][mod][xx] ++ ; 
        for ( int i = 1;i <= n;++i ) s[p][mod][i] += s[p][mod][i - 1] ; 
    }

    for ( int p = 1;p <= B;++p ) for ( int x = 0;x < p;++x ) {
        for ( auto xx : ans[p][x] ) sum[xx] ++ ; 
        for ( int i = 1;i <= n;++i ) sum[i] += sum[i - 1] ; 
        for ( int q = 1;q <= B;++q ) for ( int y = 0;y < q;++y ) 
        for ( auto xx : ans[q][y] ) prework[p][x][q][y] += sum[xx - 1] ; 
        for ( int i = 1;i <= n;++i ) sum[i] = 0 ;
    }

    while ( m-- ) {
        int p , x , q , y , res = 0 ; 
        cin >> p >> x >> q >> y ; 
        if ( p <= B && q <= B ) cout << prework[p][x][q][y] << '\n' ; 
        else if ( p <= B && q > B ) {
            for ( int i = y;i <= n;i += q ) if ( i ) res += s[p][x][a[i] - 1] ; // 0-index
            cout << res << '\n' ; 
        }
        else if ( p > B && q <= B ) {
            for ( int i = x;i <= n;i += p ) if ( i ) res += s[q][y][n] - s[q][y][a[i]] ; 
            cout << res << '\n' ; 
        }
        else {
            for ( int i = x;i <= n;i += p ) if ( i ) alter ( a[i] , 1 ) ; 
            for ( int i = y;i <= n;i += q ) if ( i ) res += qry ( a[i] - 1 ) ; 
            for ( int i = x;i <= n;i += p ) if ( i ) alter ( a[i] , -1 ) ; 
            cout << res << '\n' ; 
        }
    }
    return 0 ; 
}
```
