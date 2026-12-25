## 前言：

有点意思的好题。

## 分析：

考虑写个暴力该怎么写：观察二分过程是一棵静态的 BST，且你要做的就是在这棵 BST 上游走，通过填数的方式控制当前点恰好走到 $K$ 所对应的下标。

那很简单啊，暴力模拟这个过程就完事了。

考虑怎么优化呢，你想一个事情，暴力的代码最终结果只和在树上向左右走了多少步有关，设左走 $a$ 步，右走 $b$ 步，则答案可以表示成 $\frac{(k-1)!}{(k-1-b)!}\times \frac{(n-k)!}{(n-k-a)!}\times (n-1-a-b)!$。

那就很好办了，你数出 $(a,b)$ 对应的节点个数就行。确定一个点的深度和向左走的步数可以唯一确认 $a$ 和 $b$，考虑令一个 $dp_{d,c,l}$ 表示当前位于深度 $d$ 的位置，当前所在的子树里有 $c$ 个节点，且向左走了 $l$ 步，满足以上条件的节点个数。转移从上往下，左子树 $dp_{d+1,\lfloor \frac{c-1}{2} \rfloor,l+1} \leftarrow dp_{d,c,l}$，右子树 $dp_{d+1,\lfloor \frac{c}{2} \rfloor,l} \leftarrow dp_{d,c,l}$。

发现每次维护这个 $c$ 的具体值有点太浪费。观察这个转移过程，两种转移第二维差距很小。你考虑直接维护它和当前层的“标准子树大小”的差值就行。此处定义为劈出来最小子树大小 $\lfloor \frac{c-1}{2} \rfloor$，发现这个东西和劈出来最大子树大小 $\lfloor \frac{c+1}{2} \rfloor$ 差值至多为一（观察二分过程也能得出），因此第二维度上界手动改成一就行。

时间复杂度是 $\mathcal{O}(n+T\log^2 n)$ 的，能过就行。
:::success[参考代码]
```cpp
// Happy! Lucky! Dochy!
# include <bits/stdc++.h>
using namespace std ; 
constexpr int N = 1e6 + 5 , mod = 998244353 ; 
int T , n , k , fac[N] , ifac[N] ; 
int qpw ( int a , int b ) { int z = 1 ; for ( ; b ; b >>= 1 ) { if ( b & 1 ) z = 1ll * z * a % mod ; a = 1ll * a * a % mod ; } return z % mod ; }   
int C ( int n , int m ) { if ( n < 0 || m < 0 || n < m ) return 0 ; return 1ll * fac[n] * ifac[m] % mod * ifac[n - m] % mod ; }
int dp[2][2][30] ; 
void solve () { 
    cin >> n >> k ; 
    int le = k - 1 , ge = n - k , res = 0 , dep = __lg ( n + 1 ) ;
    memset ( dp , 0 , sizeof dp ) , dp[0][0][0] = 1 ; int now = n ; res = fac[n - 1] ; 
    for ( int d = 0 ; d < dep ; ++ d ) {
        int nxt = ( now - 1 ) >> 1 ; memset ( dp[d & 1 ^ 1] , 0 , sizeof dp[d & 1 ^ 1] ) ; 
        for ( int diff = 0 ; diff < 2 ; ++ diff ) {
            int real = now + diff ;
            int ldiff = ( ( real - 1 ) >> 1 ) - nxt , rdiff = ( real >> 1 ) - nxt ; 
            for ( int j = 0 ; j <= d ; ++ j ) {
                dp[d & 1 ^ 1][ldiff][j + 1] += dp[d & 1][diff][j] ,
                dp[d & 1 ^ 1][rdiff][j] += dp[d & 1][diff][j] ; 
                dp[d & 1 ^ 1][ldiff][j + 1] >= mod ? dp[d & 1 ^ 1][ldiff][j + 1] -= mod : 0 ; 
                dp[d & 1 ^ 1][rdiff][j] >= mod ? dp[d & 1 ^ 1][rdiff][j] -= mod : 0 ; 
            }
        }
        now = nxt ;  
        for ( int lft = 0 ; lft <= d + 1 ; ++ lft ) {
            int rgt = d + 1 - lft ; 
            for ( int diff = 0 ; diff < 2 ; ++ diff )
                if ( dp[d & 1 ^ 1][diff][lft] && le >= rgt && ge >= lft && ( now + diff ) > 0 ) {
                    int S = 1ll * fac[le] * ifac[le - rgt] % mod * fac[ge] % mod * ifac[ge - lft] % mod * fac[n - 1 - lft - rgt] % mod ;
                    res = ( res % mod + 1ll * S * dp[d & 1 ^ 1][diff][lft] % mod ) % mod ;  
                }
        } 
    }
    return cout << 1ll * res % mod << '\n' , void () ; 
}
signed main () {
    ios::sync_with_stdio ( false ) , cin.tie ( 0 ) ;
    fac[0] = ifac[0] = 1 ; 
    for ( int i = 1 ; i < N ; ++ i ) fac[i] = 1ll * fac[i - 1] * i % mod ; 
    ifac[N - 1] = qpw ( fac[N - 1] , mod - 2 ) ; 
    for ( int i = N - 2 ; i ; -- i ) ifac[i] = 1ll * ifac[i + 1] * (i + 1) % mod ;  
    cin >> T ; while ( T -- ) solve () ; return 0 ; 
}
// 反正暴力就是把这个二分过程建立一棵 bst 在上面游走，然后怎么做？
// 我这个 dp 貌似不能设初始值（）好吧好像是可以的
```
:::
