## 前言：

感觉很好的题，特此记录。

## 分析：

随便选择一个根开始 dfs 只能统计出恰好从上往下构成完美二叉树的情况，但是显然是可能出现很多种奇形怪状的完美二叉树的，例如一个竹竿形状分出来一些叶子。

发现某个原树节点的儿子可能在完美二叉树里面成为父亲，加之前面的形状瓶颈，这启发我们对合并方向做 dp。

对于一条边 $(fa_u,u)$，无非就是断开或者没断开，没断开又可以按照合并方向讨论，因此分类出三种 dp 状态：

- $dp_{u}$ 表示 $(fa_u,u)$ 的边已经断开，$u$ 子树内的连通块全部已经自洽的方案数。

- $up_{u,j}$ 表示 $(fa_u,u)$ 的边连接，且 $u$ 在完美二叉树中是 $fa_u$ 的父亲，$u$ 的**高**度在所在的完美二叉树为 $j$。

- $down_{u,j}$ 表示 $(fa_u,u)$ 的边连接，且 $fa_u$ 在完美二叉树中是 $u$ 的父亲，$u$ 的**高**度在所在的完美二叉树为 $j$。

转移则考虑当前 $u$ 是否是所在完美二叉树的真根（这棵树能否继续长高）：

对于 $down_{u,j}$，$u$ 绝对不是完美二叉树的真根，转移无非就是在儿子里选择两个高度 $j-1$ 的合并**上来**（对应 $down$），剩下的儿子全部断开。或者 $j=1$ 单点成树。

对于$up_{u,j}$，$u$ 可能成为真根，这个时候选择一个高度 $j-1$ 的儿子合并**上来**，其它断开。或者 $u$ 不是真根，真根在儿子里面，这个时候在儿子里面挑选一个 高度 $j+1$ 合并**下去** （对应 $up$），再选择一个高度 $j-1$ 的儿子合并**上来**，其它的全部断开，这个不可能有 $j=1$。

对于 $dp_{u}$，在 $u$ 处断开和父亲的连边，若 $u$ 是真根，则在儿子里选择两个高度 $j-1$ 的儿子合并**上来**，其余断开。或者 $u$ 不是真根，选择两个高度 $j-1$ 的合并**上来**，选择一个高度 $j+1$ 的合并**下去**，其余的断开，注意 $j=1$ 选不出儿子特判一下。

下图表示了转移的几种类型，红色的部分交给 $fa_u$ 合并，黑色的就是我们转移的部分：

![](https://cdn.luogu.com.cn/upload/image_hosting/im9cjw9b.webp)

最终答案就是 $dp_{1}$。

选择儿子合并的这个过程其实就是一个树上背包的过程，跑一个规模 $3 \times 2$ 的背包可以在 $\mathcal{O}(n\log n)$ 内解决此问题。

:::success[参考代码]
```cpp
// Happy! Lucky! Dochy!
# include <bits/stdc++.h>
# define int long long 
# define pb push_back
using namespace std ; 
constexpr int N = 1e5 + 5 , mod = 1e9 + 7 ; 
int T , n , down[N][19] , up[N][19] , dp[N] , comb[3][2] , tmp[3][2] ;
vector < int > g[N] ; 
void dfs ( int u , int fa ) {
    for ( auto & v : g[u] ) if ( v != fa ) dfs ( v , u ) ; 
    for ( int h = 1 ; h <= 18 ; ++ h ) {
        memset ( comb , 0 , sizeof comb ) , comb[0][0] = 1 ; 
        for ( auto & v : g[u] ) {
            if ( v == fa ) continue ; 
            for ( int j = 0 ; j <= 2 ; ++ j ) for ( int k = 0 ; k <= 1 ; ++ k ) tmp[j][k] = 0 ; 
            for ( int j = 0 ; j <= 2 ; ++ j ) for ( int k = 0 ; k <= 1 ; ++ k ) {
                tmp[j][k] = ( tmp[j][k] + comb[j][k] * dp[v] % mod ) % mod ;
                if ( j + 1 <= 2 ) tmp[j + 1][k] = ( tmp[j + 1][k] + comb[j][k] * ( h ? down[v][h - 1] : 0ll ) % mod ) % mod ; 
                if ( k + 1 <= 1 ) tmp[j][k + 1] = ( tmp[j][k + 1] + comb[j][k] * ( h + 1 < 18 ? up[v][h + 1] : 0ll ) % mod ) % mod ; 
            }
            for ( int j = 0 ; j <= 2 ; ++ j ) for ( int k = 0 ; k <= 1 ; ++ k ) comb[j][k] = tmp[j][k] ; 
        } 
        if ( h == 1 ) ( dp[u] += ( comb[0][0] + comb[0][1] ) % mod ) %= mod ; 
        else ( dp[u] += ( comb[2][0] + comb[2][1] ) % mod ) %= mod ; 
        if ( h == 1 ) up[u][h] = up[u][h] ; // 没有一个伸出来的儿子
        else ( up[u][h] += ( comb[1][0] + comb[1][1] ) % mod ) %= mod ;
        if ( h == 1 ) down[u][h] += comb[0][0] , down[u][h] %= mod ; 
        else ( down[u][h] += comb[2][0] ) %= mod ; 
    }
}
// 注意我的 u 不一定是真根，实际上comb相加在分类讨论真根是否是 u
// down 表示 u 是 fa 的儿子，up 表示 fa 是 u 的儿子，真实根位置不一定在 u 分类讨论
void solve () {
    cin >> n ; for ( int i = 1 ; i <= n ; ++ i ) g[i].clear () ; 
    for ( int i = 1 ; i <= n ; ++ i ) for ( int j = 0 ; j <= 18 ; ++ j ) dp[i] = down[i][j] = up[i][j] = 0 ; 
    for ( int i = 1 ; i < n ; ++ i ) { int u , v ; cin >> u >> v , g[u].pb ( v ) , g[v].pb ( u ) ; }
    dfs ( 1 , 0 ) ; return cout << dp[1] << '\n' , void () ; 
} 
signed main () { ios::sync_with_stdio ( false ) , cin.tie ( 0 ) ; int T ; cin >> T ; while ( T -- ) solve () ; return 0 ; }
```
:::
