## 前言：

破防了这个人机题写了几乎一个上午。

## 分析：

很容易注意到 $i$ 和 $i+n$ 这两个东西可以拆成两个部分，变成两个平行的数组，则匹配一位就是考虑平行匹配，垂直匹配，上面匹配了，下面匹配了，都没匹配上这几种情况。那么我们可以设 $dp_{i,0/1/2/3/4}$ 来表示上下垂直匹配，上面匹配了下面没有匹配，下面匹配了上面没有匹配，上下平行匹配，上下都没有匹配这几种情况，转移按照定义就行，是简单的。

但是你发现一个问题，就是断开数组之后，$n$ 匹配 $n+1$ 的情况和 $1$ 匹配 $2n$ 的情况就并不是单纯的垂直或者平行了，而是交叉，这非常难处理。

但是注意到这种多余的边的选择方案最多只有四种，于是状压它的选择即可，现在问题是怎么把这个选择塞到原来的转移里面。

这里给出一种做法：你先在第一位不统计这些交叉边的贡献，只是占位，而后 $2\sim n$ 位正常跑 dp，在第 $n$ 位检查是否与预设的交叉边冲突并统计上交叉边的个数即可。

注意一下 $n\leq 2$ 会把交叉边算两次，这个时候你直接特判就行。

```cpp
# include <bits/stdc++.h>
# define int long long 
using namespace std ; 
constexpr int N = 2e6 + 5 , mod = 998244353 ; 
int n ;
char cc[N] , a[N] , b[N] ;  
struct INFO { int mx , cnt ; } dp[5][N] , res ; // 上下匹配，上面匹配下面没有，下面匹配上面没有，上下单独匹配，上下都没有
INFO merge ( const INFO & a , const INFO & b ) {
    if ( a.mx > b.mx ) return a ; 
    if ( b.mx > a.mx ) return b ; 
    if ( a.mx == -1 ) return { -1 , 0 } ;   
    return { a.mx , ( a.cnt % mod + b.cnt % mod ) % mod } ;  
}
INFO max ( const INFO & a , const INFO & b ) { 
    if ( a.mx == b.mx ) return ( a.cnt > b.cnt ? a : b ) ; 
    return ( a.mx > b.mx ? a : b ) ; 
}
signed main () {
    ios::sync_with_stdio ( false ) , cin.tie ( 0 ) ; 
    cin >> n ; for ( int i = 1 ; i <= n * 2 ; ++ i ) cin >> cc[i] ; 
    for ( int i = 1 ; i <= n ; ++ i ) a[i] = cc[i] ; 
    for ( int i = 1 ; i <= n ; ++ i ) b[i] = cc[i + n] ; 
    if ( n == 1 ) {
        if ( cc[1] == cc[2] && cc[2] == 'o' ) return cout << "1 1\n" , 0 ;
        return cout << "0 1\n" , 0 ;    
    }  
    if ( n == 2 ) {
        int cnt = count ( cc + 1 , cc + n * 2 + 1 , 'o' ) ;
        if ( cnt == 4 ) return cout << "2 3\n" , 0 ; 
        if ( cnt == 3 ) return cout << "1 2\n" , 0 ;  
        if ( cnt == 2 ) return cout << "1 1\n" , 0 ; 
        return cout << "0 1\n" , 0 ; 
    }
    for ( int mask = 0 ; mask < 4 ; ++ mask ) {
        int lr = mask & 1 , rl = mask >> 1 & 1 ; 
        if ( lr && ! ( a[1] == 'o' && b[n] == 'o' ) ) continue ; 
        if ( rl && ! ( a[n] == 'o' && b[1] == 'o' ) ) continue ; 
        for ( int i = 1 ; i <= n ; ++ i ) 
            dp[0][i] = dp[1][i] = dp[2][i] = dp[3][i] = dp[4][i] = { -1 , 0 } ; 
        if ( lr && rl ) dp[0][1] = { 0 , 1 } ; // 占+跨行
        if ( lr && ! rl ) dp[1][1] = { 0 , 1 } ; // 占掉就行
        if ( ! lr && rl ) dp[2][1] = { 0 , 1 } ; // 占掉就行
        if ( ! lr && ! rl ) dp[4][1] = { 0 , 1 } ; 
        if ( ! lr && ! rl && a[1] == b[1] && a[1] == 'o' ) dp[0][1] = { 1 , 1 } ; 
        for ( int i = 2 ; i <= n ; ++ i ) {
            if ( a[i] == 'o' && b[i] == 'o' ) {
                INFO z0 = merge ( merge ( dp[0][i - 1] , dp[1][i - 1] ) , merge ( dp[2][i - 1] , dp[3][i - 1] ) ) ; 
                z0 = merge ( z0 , dp[4][i - 1] ) ; 
                if ( ~ z0.mx ) dp[0][i] = merge ( dp[0][i] , { z0.mx + 1 , z0.cnt } ) ; 
            }
            if ( a[i] == 'o' && a[i - 1] == 'o' ) { 
                INFO z1 = merge ( dp[2][i - 1] , dp[4][i - 1] ) ;
                if ( ~ z1.mx ) dp[1][i] = merge ( dp[1][i] , { z1.mx + 1 , z1.cnt } ) ; 
            }
            if ( b[i] == 'o' && b[i - 1] == 'o' ) {
                INFO z2 = merge ( dp[1][i - 1] , dp[4][i - 1] ) ; 
                if ( ~ z2.mx ) dp[2][i] = merge ( dp[2][i] , { z2.mx + 1 , z2.cnt } ) ; 
            }
            if ( a[i] == 'o' && b[i] == 'o' && a[i - 1] == 'o' && b[i - 1] == 'o' ) {
                INFO z3 = dp[4][i - 1] ; 
                if ( ~ z3.mx ) dp[3][i] = merge ( dp[3][i] , { z3.mx + 2 , z3.cnt } ) ; 
            }
            INFO z4 = merge ( merge ( dp[0][i - 1] , dp[1][i - 1] ) , merge ( dp[2][i - 1] , dp[3][i - 1] ) ) ; 
            z4 = merge ( z4 , dp[4][i - 1] ) ;
            if ( ~ z4.mx ) dp[4][i] = merge ( dp[4][i] , z4 ) ; 
        }
        INFO now = { -1 , 0 } ; 
        if ( ! lr && ! rl ) now = merge ( now , dp[0][n] ) ; // n 是正常跑的所以是看正常跑的情况和预设是否冲突
        if ( ! rl ) now = merge ( now , dp[1][n] ) ; 
        if ( ! lr ) now = merge ( now , dp[2][n] ) ; 
        if ( ! lr && ! rl ) now = merge ( now , dp[3][n] ) ; 
        now = merge ( now , dp[4][n] ) ; 
        if ( ~ now.mx ) now.mx += lr + rl , res = merge ( res , now ) ; 
    }
    cout << res.mx << " " << res.cnt << '\n' ; 
    return 0 ; 
}
// 下次真的要边界区分开，其实思路大体是对的但是忘记把内部的特判去掉了（）
```
