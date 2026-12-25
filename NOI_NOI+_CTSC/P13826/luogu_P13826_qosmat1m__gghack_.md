## 前言：

其实是周末看到《寒蝉鸣泣之时》的解说，加上之前朋友模拟赛 T3 是这个题，所以就写了，感觉做法还是好理解的，还有寒蝉牛比。

## 分析：

首先矩形问题肯定先扫描线才好处理，然后扫描线之后你按照这个 $x$ 轴从小到大扫上去，每次对 $[y_{1,i},y_{2,i})$ 执行单点**加减一**，每次对于一个 $mi$，查询的实际上就是全局中 $mi$ 的个数。

朴素的想法就是你直接对着所有的 $i\in[1,\lfloor \frac{n}{m} \rfloor]$，直接扫描整个序列计算答案，这个玩意一次总共复杂度就是 $\lfloor \frac{n}{m} \rfloor \times \sqrt{n} = n$，那你每个 $x$ 都这么处理，复杂度就是 $\mathcal{O}(n^2)$ 的了，而且注意到一个东西，就是 $\mathcal{O}(1)$ 查询全局某个数出现次数和动态维护区间减法这个东西挺不现实的，所以这条路优化到能过的复杂度有点困难，换个角度去考虑。

你考虑一下如果每次都这么查询实在是太浪费了，如果我能做到单次查询 $\mathcal{O}(\sqrt{n})$，只做 $\mathcal{O}(1)$ 次这样的查询就能更新好答案，那我就可以轻松通过了，那你考虑一下后面这个怎么满足。

对于修改一个区间的操作，我们可以对于整块先不管，记录一下它的所有整块加减历史值，也就是打整体加的标记，由于操作是加减一，实际上历史值一定是一段连续的值域区间，记录历史加减的最小值最大值即可。

对于散块，内部的大小关系改变了，不能直接打标记，所以就考虑在这个时候开始查询，显然散块只有 $\mathcal{O}(1)$ 个。

那么现在你把散块的贡献考虑上，对于一个 $x=mi$，你现在希望查询的其实是满足 $a_i+tag_{bel}=x$ 的个数，$bel$ 是当前块的编号，这里 $tag$ 应该包括历史值。

修改一下，相当于查询 $\forall c\in[\lceil \frac{a_i+\min tag_{bel}}{m} \rceil,\lfloor \frac{a_i+\max tag_{bel}}{m} \rfloor ]$，含义就是所有历史版本的左右区间里面能包含的所有 $c$，这个 $c$ 所对应的倍率 $mc-a_i=tag_{bel,*}$ 中 $tag_{bel,*}$ 的出现次数，这个星号代指历史版本。这个东西其实就是单点查询，单点修改，拿一个桶维护 $tag_{bel,*}$ 的出现次数即可。

由于最多加入 $2n$ 条框边，因此 $tag$ 的移动总路径长度 $\leq 2n$，也就是这样子总复杂度是 $\mathcal{O}(\frac{2n}{m}n)=\mathcal{O}(n\sqrt{n})$ 的。那么就做完了。

为了卡空间，不要对于每个块都开一个桶，而是先记录 $tag_{*,bel}$ 对应的出现次数，再给它扔到桶里面，这样子就能节省空间。

```cpp
# include <bits/stdc++.h>
# define pb push_back
using namespace std ; 
constexpr int N = 3e5 + 5 , B = 750 , INF = 1e9 ; 
int n , m , block , sz , st[B] , ed[B] , pos[N] , mx[B] , mn[B] ; 
int sum[4 * N] ;  
struct node { int l , r , op ; } ;
vector < node > sx[N] ; 
int v[N] , tag[N] ;
long long res[N] ;
vector < pair < int , int > > tag_range[B] ; 
static inline void flush ( int bel ) {
    if ( mn[bel] > mx[bel] ) return ; 
    for ( auto & v : tag_range[bel] ) sum[N + v.first] += v.second ; 
    for ( int i = st[bel] ; i <= ed[bel] ; ++ i ) {
        int now = v[i] ;
        int L = ( now + mn[bel] + m - 1 ) / m , R = ( now + mx[bel] ) / m ; 
        L = max ( L , 1 ) , R = min ( R , n / m ) ; 
        for ( int j = L ; j <= R ; ++ j ) res[j] += sum[N + j * m - now] ; 
    }
    for ( int j = mn[bel] ; j <= mx[bel] ; ++ j ) sum[N + j] = 0 ; 
    tag_range[bel].clear () , tag_range[bel].shrink_to_fit () ; 
    mn[bel] = INF , mx[bel] = -INF ; 
}
static inline void alter ( int l , int r , int v ) {
    if ( pos[l] == pos[r] ) { flush ( pos[l] ) ; for ( int i = l ; i <= r ; ++ i ) :: v[i] += v ; return ; }
    flush ( pos[l] ) , flush ( pos[r] ) ; 
    for ( int i = l ; i <= ed[pos[l]] ; ++ i ) :: v[i] += v ; 
    for ( int i = st[pos[r]] ; i <= r ; ++ i ) :: v[i] += v ; 
    for ( int i = pos[l] + 1 ; i <= pos[r] - 1 ; ++ i ) tag[i] += v ; 
}
signed main () {
    ios::sync_with_stdio ( false ) , cin.tie ( 0 ) ; 
    cin >> n >> m ; 
    for ( int i = 1 ; i <= n ; ++ i ) { 
        int a , b , c , d ; cin >> a >> b >> c >> d ; 
        sx[a].pb ( { c , d - 1 , 1 } ) , sx[b].pb ( { c , d - 1 , -1 } ) ; 
    }
    block = ( int ) 1.2 * sqrt ( n ) , sz = n / block ; 
    for ( int i = 1 ; i <= block ; ++ i ) st[i] = (i - 1) * sz + 1 , ed[i] = i * sz ; ed[block] = n ; 
    for ( int i = 1 ; i <= block ; ++ i ) for ( int j = st[i] ; j <= ed[i] ; ++ j ) pos[j] = i ; 
    for ( int i = 1 ; i <= block ; ++ i ) mx[i] = -INF , mn[i] = INF ;   
    for ( int i = 1 ; i <= n ; ++ i ) {
        for ( auto & x : sx[i] ) alter ( x.l , x.r , x.op ) ; 
        for ( int j = 1 ; j <= block ; ++ j ) {
            if ( tag_range[j].empty () || tag_range[j].back ().first != tag[j] ) tag_range[j].pb ( { tag[j] , 1 } ) ;  
            else ++ tag_range[j].back ().second ; 
            mn[j] = min ( mn[j] , tag[j] ) , mx[j] = max ( mx[j] , tag[j] ) ; 
        }
    }
    for ( int i = 1 ; i <= block ; ++ i ) flush ( i ) ; int SB = n / m ; 
    for ( int i = 1 ; i <= SB ; ++ i ) cout << res[i] << "\n" ; 
    return 0 ;  
}
// 如果我能把标记一直上推，我就可以在只在碎块查询答案，只有O(1)个块需要改，也就是n\sqrt{n}!
// 上传之后有一段tag形成值域区间，这个就好做了
// 然后就变成给定im的i和a_i，查询这个a_i的值域区间影响的答案，也就是一段区间
// 值域区间移动总和是2n的因为就这么多条框边，就变成n\sqrt{n}了
```
