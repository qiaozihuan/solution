## 前言：

现在月赛进化到我这种老年人都打不动的地步了吗。

## 分析：

首先你考虑一下这个限制能凑出来哪些数，假设限制大小是 $0\leq x \leq y$，我们令 $y$ 最高位为 $w$，则 $[0,2^w)$ 的数都是可以通过异或凑出来的，这里我们只考虑最终效果 $x$，假设行列最终效果是异或上 $r_i,c_j$

先把无解判掉，其中一个条件是给定的矩阵行列的操作是自洽的，即 $A_{i,j}=r_i \oplus c_j=r_i \oplus c_j \oplus r_1 \oplus c_1 \oplus r_1 \oplus c_1 = A_{i,1} \oplus A_{1,j} \oplus A_{1,1}$。

如果你什么都不知道直接开始构造是没法做的，考虑先钦定一点什么，假设我们枚举 $r_1$，那么其余的行列也可以确定。确定方式也类似上文判断无解的方式，这个是容易的，即 $r_{i}=A_{i,1}\oplus A_{1,1}$，$c_{i}=A_{1,i}\oplus r_1$，这个操作后矩阵是符合 $B=A$ 的限制的，只需要检查是否满足 $R_i,C_j$ 的限制即可。

计算操作次数我们可以将 $r_i,c_j$ 分成三种情况，分别是恰好等于零，小于等于当前这一行或者列的 $R_i,C_j$，大于当前这一行或者列的 $R_i,C_j$，他们的操作次数分别是零次，一次，两次。即考虑直接什么都不做得到零，选择位于范围内的数，选择两个位于范围内的数凑出小于限制的数。

到此可以拿到五十分，复杂度 $\mathcal{O}{((n+m)V)}$，赛时止步于此。

现在瓶颈就在于那个 $V$ 如何消去，如果我们能按位考虑就好了，发现这个枚举 $r_1$ 等价于你先构造一组 $r_1=0$ 的解再拿个 $z$ 去跟每个 $r_i,c_j$ 异或一下，那你的问题就变成选出最优的 $z$ 了。建出一颗 0-1 trie，按照位考虑贡献。首先对于超过上限的位我们是要钦定按照 $r_i,c_j$ 反着选的，对于没有超过限制的，每次我们按照满足一段前缀相等的方在 trie 上行走，分类讨论当前这一位的选择方式造成的贡献，也就相当于对于 $z$ 的决策建立了 trie。计算答案则在这个 trie 上 DP 计算即可。于是就成功消去了 $V$，最终获得了  $\mathcal{O}{((n+m)\log V)}$ 的算法。

```cpp
# include <bits/stdc++.h>
# define int long long 
# define pb push_back
using namespace std ; 
constexpr int N = 5e4 + 5 , INF = 1e9 ; 
int T , n , m , R[N] , C[N] , sr[N] , sc[N] ; 
vector < int > mp[N] ;  
int tot ; 
int tr[2][N * 64] , force[2][N * 64] , w[N * 64] ; 
int get ( int x ) { 
    for ( int j = 31 ; ~ j ; -- j ) if ( x >> j & 1 ) return j ; 
    return -1 ; 
}
void insert ( int x , int y ) {
    int mxbit = get ( y ) , u = 0 , tmp = 0 ; 
    if ( ! y ) {
        for ( int j = 31 ; j > mxbit ; -- j ) {
            int nxt = ( x >> j ) & 1 ; 
            if ( ! ~ tr[nxt][u] ) tr[nxt][u] = ++ tot ;
            force[nxt][u] = 1 , u = tr[nxt][u] ; 
        } 
        w[u] -- ; 
        return ; 
    }
    for ( int j = 31 ; j > mxbit ; -- j ) {
        int nxt = ( x >> j ) & 1 ; 
        if ( ! ~ tr[nxt][u] ) tr[nxt][u] = ++ tot ;
        force[nxt][u] = 1 , u = tr[nxt][u] ; 
    } tmp = u ;
    for ( int j = mxbit ; ~ j ; -- j ) { // 考虑数位上某一位变成1，前面一坨都是相等的
        int ox = x >> j & 1 , oy = y >> j & 1 ; 
        if ( ! ~ tr[0][u] ) tr[0][u] = ++ tot ; 
        if ( ! ~ tr[1][u] ) tr[1][u] = ++ tot ; 
        if ( ox && oy ) u = tr[0][u] ; 
        if ( ox && ! oy ) w[tr[0][u]] ++ , u = tr[1][u] ;
        if ( ! ox && oy ) u = tr[1][u] ;
        if ( ! ox && ! oy ) w[tr[1][u]] ++ , u = tr[0][u] ;
    } 
    u = tmp ; 
    for ( int j = mxbit ; ~ j ; -- j ) { // 考虑某一位变成0 
        int oy = y >> j & 1 , ox = x >> j & 1 ; 
        if ( ! ~ tr[0][u] ) tr[0][u] = ++ tot ;
        if ( ! ~ tr[1][u] ) tr[1][u] = ++ tot ; 
        if ( oy && ox ) u = tr[1][u] ; 
        if ( oy && ! ox ) u = tr[0][u] ; 
        if ( ! oy && ox ) u = tr[1][u] ; 
        if ( ! oy && ! ox ) u = tr[0][u] ;  
    }
    w[u] -- ; // 选出来完全的0
}
bool sb = 1 ; 
int dfs ( int u ) {
    if ( ! ~ u ) return 0 ;
    if ( force[0][u] && force[1][u] ) return sb = 0 , INF ; 
    if ( ! force[0][u] && ! force[1][u] ) 
        return min ( min ( dfs ( tr[0][u] ) , dfs ( tr[1][u] ) ) + w[u] , INF ) ; 
    if ( force[0][u] ) return min ( dfs ( tr[0][u] ) + w[u] , INF ) ; 
    if ( force[1][u] ) return min ( dfs ( tr[1][u] ) + w[u] , INF ) ; 
}
void solve () {
    cin >> n >> m , tot = 0 ; sb = 1 ; 
    for ( int i = 1 ; i <= n ; ++ i ) cin >> R[i] , mp[i].clear () ; 
    for ( int j = 1 ; j <= m ; ++ j ) cin >> C[j] ;
    for ( int i = 1 ; i <= n ; ++ i ) {
        mp[i].pb ( 0 ) ; int x ; 
        for ( int j = 1 ; j <= m ; ++ j ) 
            cin >> x , mp[i].pb ( x ) ;
    }
    for ( int i = 1 ; i <= n ; ++ i ) for ( int j = 1 ; j <= m ; ++ j ) 
        if ( ( mp[i][j] ^ mp[i][1] ^ mp[1][j] ^ mp[1][1] ) != 0 ) return cout << "-1\n" , void () ; 
    sr[1] = 0 , sc[1] = mp[1][1] ;
    for ( int i = 2 ; i <= m ; ++ i ) sc[i] = mp[1][i] ^ sr[1] ; 
    for ( int i = 2 ; i <= n ; ++ i ) sr[i] = mp[i][1] ^ sc[1] ;
    for ( int i = 1 ; i <= n ; ++ i ) insert ( sr[i] , R[i] ) ; 
    for ( int i = 1 ; i <= m ; ++ i ) insert ( sc[i] , C[i] ) ; 
    int z = n + m + dfs ( 0 ) ; 
    for ( int i = 0 ; i <= tot ; ++ i ) tr[0][i] = tr[1][i] = -1 , force[0][i] = force[1][i] = w[i] = 0 ; 
    if ( ! sb ) return cout << "-1\n" , void () ; 
    return cout << z << '\n' , void () ; 
}
signed main () {
    ios::sync_with_stdio ( false ) , cin.tie ( 0 ) , cout.tie ( 0 ) ; 
    memset ( tr , -1 , sizeof tr ) ; 
    cin >> T ; while ( T-- ) solve () ; return 0 ; 
} 
// sr = (i,1)^(1,i)
// sc = (1,i)
```
