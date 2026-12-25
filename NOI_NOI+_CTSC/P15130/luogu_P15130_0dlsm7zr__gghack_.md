## 前言：

超级好的题！这个题的做法是一步步和 gemini 聊出来的，只能说这个合并凸包真的是长见识了。

## 分析：

首先展示一个错误思路：对全局维护前后缀凸包，将路径拆成前面一段上升的和后面一段下降的来跳越。问题在于你的全局前后缀凸包的下一个点不一定是当前区间的下一个点。

那么我们只能把区间的限制放进来一起做，于是考虑分治。首先对于一个分治中点 $mid$，将跨越 $mid$ 的询问全部挂到当前层处理。那么一个查询区间的答案就应该由左部分后缀凸包和右部分前缀凸包合并而来。大概就是这个意思：

![](https://cdn.luogu.com.cn/upload/image_hosting/2mztudfk.webp)

这个红色的就是合并之后的新凸包。

第一个问题是怎么维护这个前后缀凸包。具体的，我们对于每个结尾点 $i$，储存凸包上它的上一个点的位置 $j$，这样子沿着 $i\rightarrow j$ 这样子跳就可以还原整个凸包，为了保证复杂度，这个跳跃的过程可以使用倍增维护。

上一个点的位置寻找可以使用单调栈保存前缀凸包局势，每次根据直线斜率关系找到凸包上的上一个点的位置即可。（类比斜率优化的操作）

第二个问题是怎么合并这两个凸包。容易发现我们直接枚举凸包上的拐点并且合并是 $\mathcal{O}(n^2)$ 的，这还是太困难了，不妨先固定一个左端点，找出这个左端点切到右凸包的点的位置。这个好办，利用倍增找到和左端点连线斜率递增的一段点，这一段点的最后一个（对应上图右侧红线那个拐段）就是固定左端点情况下的最优右侧切点。

完事你判断一下这个左端点和最优右端点的连线有没有卡到这个凸包里面去（注意不是真的卡进去，而是和凸包上的上一个点斜率大小关系，如果斜率是递减的说明卡进去了，还能往上走），没有说明是对的，有就说明错了。你发现能卡到凸包里的左端点一定是一个连续的前缀（从询问左端点开始的前缀），所以这个地方你就可以倍增了。

然后最终就是两层倍增的复杂度加上分治的复杂度，总共是 $\mathcal{O}(n\log^2n+q\log^2n)$ 的。

:::success[可以参照代码理解]

```cpp
# include <bits/stdc++.h>
# define int long long 
# define pb push_back
using namespace std ;
constexpr int N = 1e5 + 5 ;  
int n , q , h[N] , res[N] , nxt[21][N] , cnt[N] , lg2[N] ;
struct node { int l , r , id ; } Q[N] ; 
bool slope_leq ( int u , int x , int y ) { return ( u - y ) * ( h[u] - h[x] ) <= ( u - x ) * ( h[u] - h[y] ) ; }
int get_r ( int p , int r , int root , int LOG ) {
    if ( p == root || r == root ) return root ;
    if ( slope_leq ( p , nxt[0][r] , r ) ) return r ; 
    for ( int j = LOG ; ~ j ; -- j ) {
        int pnxt = nxt[j][r] ; if ( pnxt == root || pnxt == 0 ) continue ; 
        r = ( slope_leq ( p , nxt[0][pnxt] , pnxt ) ^ 1 ? pnxt : r ) ; 
    }
    return nxt[0][r] ; 
}  
void solve ( int l , int r , int ql , int qr ) {
    if ( l > r || ql > qr ) return ; 
    if ( l == r ) { for ( int i = ql ; i <= qr ; ++ i ) res[Q[i].id] = 0 ; return ; }
    int mid = ( l + r ) >> 1 ; vector < node > qL , qR , qC ; 
    for ( int i = ql ; i <= qr ; ++ i ) if ( Q[i].r < mid ) qL.pb ( Q[i] ) ; else if ( Q[i].l > mid ) qR.pb ( Q[i] ) ; else qC.pb ( Q[i] ) ; 
    int cur = ql - 1 , eL = 0 , sR = 0 ; 
    for ( auto & v : qL ) Q[++ cur] = v ; eL = cur ; 
    for ( auto & v : qC ) Q[++ cur] = v ; sR = cur ; 
    for ( auto & v : qR ) Q[++ cur] = v ; qr = cur ; 
    solve ( l , mid , ql , eL ) , solve ( mid + 1 , r , sR + 1 , qr ) ; if ( qC.empty () ) return ; 
    int LOG = lg2[r - l + 1] ; 
    for ( int i = 0 ; i <= LOG ; ++ i ) nxt[i][mid] = 0 ; cnt[mid] = 1 ;
    for ( int i = mid + 1 ; i <= r ; ++ i ) {
        int pnxt = i - 1 ;
        while ( pnxt != mid && slope_leq ( i , nxt[0][pnxt] , pnxt ) ) pnxt = nxt[0][pnxt] ;
        nxt[0][i] = pnxt , cnt[i] = cnt[pnxt] + 1 ; for ( int j = 1 ; j <= LOG ; ++ j ) nxt[j][i] = nxt[j - 1][nxt[j - 1][i]] ;
    }
    for ( int i = mid - 1 ; i >= l ; -- i ) {
        int pnxt = i + 1 ; 
        while ( pnxt != mid && slope_leq ( i , pnxt , nxt[0][pnxt] ) ) pnxt = nxt[0][pnxt] ; 
        nxt[0][i] = pnxt , cnt[i] = cnt[pnxt] + 1 ; for ( int j = 1 ; j <= LOG ; ++ j ) nxt[j][i] = nxt[j - 1][nxt[j - 1][i]] ;  
    }
    for ( auto & qv : qC ) {
        if ( qv.l == qv.r ) { res[qv.id] = 0 ; continue ; }
        if ( qv.l == mid ) { res[qv.id] = cnt[qv.r] - 1 ; continue ; }
        if ( qv.r == mid ) { res[qv.id] = cnt[qv.l] - 1 ; continue ; }
        int pbest = qv.l , pbestr = get_r ( pbest , qv.r , mid , LOG ) ;
        if ( slope_leq ( pbestr , pbest , nxt[0][pbest] ) ) { res[qv.id] = cnt[qv.l] - cnt[pbest] + cnt[qv.r] - cnt[pbestr] + ( pbestr != pbest ) ; continue ; } 
        for ( int j = LOG ; ~ j ; -- j ) {
            int pnxt = nxt[j][pbest] ; if ( pnxt == mid || pnxt == 0 ) continue ;
            pbestr = get_r ( pnxt , qv.r , mid , LOG ) ; 
            pbest = ( slope_leq ( pbestr , pnxt , nxt[0][pnxt] ) ^ 1 ? pnxt : pbest ) ; 
        }
        pbest = nxt[0][pbest] , pbestr = get_r ( pbest , qv.r , mid , LOG ) ; 
        res[qv.id] = cnt[qv.l] - cnt[pbest] + cnt[qv.r] - cnt[pbestr] + ( pbestr != pbest ) ; 
    }
    return ; 
}
signed main () {
    ios::sync_with_stdio ( false ) , cin.tie ( 0 ) ; 
    lg2[1] = 0 ; for ( int i = 2 ; i < N ; ++ i ) lg2[i] = lg2[i >> 1] + 1 ; 
    cin >> n ; for ( int i = 1 ; i <= n ; ++ i ) cin >> h[i] ; 
    cin >> q ; for ( int i = 1 ; i <= q ; ++ i ) cin >> Q[i].l >> Q[i].r , Q[i].id = i ; 
    solve ( 1 , n , 1 , q ) ; for ( int i = 1 ; i <= q ; ++ i ) cout << res[i] << "\n" ; return 0 ;   
}
```
:::
