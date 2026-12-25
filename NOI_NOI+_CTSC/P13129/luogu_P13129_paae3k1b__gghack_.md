## 前言：

NOIP 2026 RP++

## 分析：

这个题你可以先写个暴力之类的做法：树剖，对于每条重链，操作相当于一段前缀覆盖，将 $a_i \ne c$ 的 $(a_i,b_i)$ 覆盖成 $(c,z)$。考虑暴力维护 $a_i$ 的极长颜色段，每次修改就把一段前缀的颜色段拿出来暴力修改。

乍一看这个做法简直假完了，但是你仔细分析一下，每次操作只在每个重链上加入恰好一个颜色段，所以颜色段量级 $\mathcal{O}(m\log n)$，又因为大部分颜色段在它的生命周期里面只被扫描到两次：一次添加，一次删除。对于扫描到没有删除的颜色段，至多单独扫描 $\mathcal{O}(m\log n)$ 次，因此复杂度就是对的。

最终我们维护一个栈来维护取出前缀和在开头加数的操作，用线段树来维护二元组修改，复杂度就能轻松做到 $\mathcal{O}((n+m)\log^2 n)$。

:::success[参考代码]
```cpp
// Happy! Lucky! Dochy!
# include <bits/stdc++.h>
# define pb push_back
using namespace std ;
constexpr int N = 1e6 + 5 ; 
vector < int > g[N] ; 
int n , m , fa[N] , dep[N] , sz[N] , son[N] , top[N] , dfn[N] , cur ; 
struct TREE {
    # define lid ( id << 1 )
    # define rid ( id << 1 | 1 )
    int val[N << 2] ;
    void pushdown ( int id ) { 
        if ( ! val[id] ) return ; 
        val[lid] = val[rid] = val[id] , val[id] = 0 ;
        return ; 
    } 
    void at ( int id , int ql , int qr , int l , int r , int v ) {
        if ( ql >= l && qr <= r ) return val[id] = v , void () ; 
        int mid = ( ql + qr ) >> 1 ; pushdown ( id ) ;
        if ( l <= mid ) at ( lid , ql , mid , l , r , v ) ; 
        if ( r > mid ) at ( rid , mid + 1 , qr , l , r , v ) ; 
    }
    int query ( int id , int ql , int qr , int x ) {
        if ( ql == qr ) return val[id] ; 
        int mid = ( ql + qr ) >> 1 ; pushdown ( id ) ; 
        return x <= mid ? query ( lid , ql , mid , x ) : query ( rid , mid + 1 , qr , x ) ; 
    }
} ta , tb ; 
struct INFO { int l , r , c ; } ; 
vector < INFO > stk[N] ; 
void dfs ( int u , int fa ) { 
    :: fa[u] = fa , dep[u] = dep[fa] + 1 , sz[u] = 1 ; 
    for ( auto & v : g[u] ) {
        if ( v == fa ) continue ; dfs ( v , u ) ; 
        sz[u] += sz[v] , ( sz[son[u]] < sz[v] ? son[u] = v : son[u] = son[u] ) ;
    }
}
void dfs1 ( int u , int top ) {
    :: top[u] = top , dfn[u] = ++ cur ; 
    if ( son[u] ) dfs1 ( son[u] , top ) ; 
    else stk[:: top[u]].pb ( { dfn[:: top[u]] , dfn[u] , 0 } ) ; 
    for ( auto & v : g[u] ) if ( v != son[u] ) dfs1 ( v , v ) ; 
    return ; 
}
void atc ( int u , int mcol , int pid ) {
    while ( u ) {
        int tp = top[u] , nxt = dfn[u] ; 
        while ( ! stk[tp].empty () && stk[tp].back ().l <= dfn[u] ) {
            int l = stk[tp].back ().l , r = stk[tp].back ().r , col = stk[tp].back ().c ; 
            stk[tp].pop_back () ; 
            if ( r <= dfn[u] && col != mcol ) 
                ta.at ( 1 , 1 , n , l , r , mcol ) , tb.at ( 1 , 1 , n , l , r , pid ) ; 
            else if ( r > dfn[u] ) {
                if ( mcol == col ) nxt = r ; 
                else ta.at ( 1 , 1 , n , l , dfn[u] , mcol ) , tb.at ( 1 , 1 , n , l , dfn[u] , pid ) , stk[tp].pb ( { dfn[u] + 1 , r , col } ) ; 
            }
        }
        stk[tp].pb ( { dfn[top[u]] , nxt , mcol } ) , u = fa[top[u]] ; 
    }
    return ; 
}
signed main () {
    ios::sync_with_stdio ( false ) , cin.tie ( 0 ) ; 
    cin >> n >> m ; for ( int i = 2 ; i <= n ; ++ i ) { int p ; cin >> p , g[p].pb ( i ) ; }
    dfs ( 1 , 0 ) , dfs1 ( 1 , 1 ) ; 
    for ( int i = 1 ; i <= m ; ++ i ) {
        int op , x , c ; cin >> op >> x ;
        if ( op == 1 ) cin >> c , atc ( x , c , i ) ; 
        else cout << ta.query ( 1 , 1 , n , dfn[x] ) << " " << tb.query ( 1 , 1 , n , dfn[x] ) << '\n' ;   
    }
    return 0 ; 
}
// 难点在于发现复杂度是对的，也就是每个颜色段的生命周期为 2，且扫描到一个颜色段一定进行操作（边界的顶多 m log 次不删除没有关系），复杂度 2mlog n，加一个线段树复杂度
```
:::
