## 前言：

听讲的时候听明白了但是代码不会写，经过多方面查找代码也是终于搞懂了。

## 分析：

首先，直接维护一堆可以走通的路径显然不现实，我们可以考虑找找比较特殊的路径。

例如，我们维护左下角的路径，这个路径指的是能往下走就往下走（类似贴着障碍）得到的路径。

然后你发现，每次加一个点，你是可以去动态维护这个左下角的路径的。具体的，我们可以维护 $h_i$ 表示第 $i$ 行的障碍伸出来了 $h_i$ 格，类似下面这样（画的有点抽象）：

![](https://cdn.luogu.com.cn/upload/image_hosting/j9mly82h.png)

然后你发现只维护一个左下的还不够，因为可能顶头，那么这个时候你在维护一条贴着右上走的路径，即能往右走就往右走的路径。

有了这两个路径之后，我们可以观察到：如果你加上一个点 $(x,y)$ 使得 $(x,y)$ 在前面一行或者一列可以走，到后边就走不了了。则把这个点堵上会导致走不过去。

那么现在难点就在于维护这些路径了，以左下举例。

由于你的向左走的步数和向右走的步数是单调**递增**的，所以说你对于一个障碍点 $(x,y)$，你放置之后会使得 $h_x=\max{(h_x,y+1)}$，同时 $\forall j>x,h_j=\max{(h_j,y+1)}$。也就是你得往右边移动一格。

但这样子又有一点问题，就是万一你这条路有一些本来没用的障碍，被这样修改之后堵上了怎么办？

这个时候你可以递归的去往下寻找这一类的障碍，然后把他们都改掉，具体来说，你让 $[x-1,n]$ 的 $h_i$ 都对 $y+1$ 取 $\max$ 以避开障碍，然后看看下面或者上面还有没有需要改的，有就递归下去。观察到你障碍最多只有 $k$ 个，最多去掉 $k$ 个这种突然生效的障碍，也就是说均摊 $\mathcal{O(k)}$。

这个后缀取 $\max$，单点查询可以使用任意你喜欢并且不会超时的数据结构维护，也可以使用树状数组。如果用树状数组就会有后缀 $\max$ 变成单点修改，单点查询变成查询前缀 $\max$。至于为啥，你转换视角到被改的点就能明白了。

然后这样就做完了，时间复杂度 $\mathcal{O(n\log n+m\log m+k\log k)}$。

```cpp
# include <bits/stdc++.h>
# define lo(x) ( x & -x )
using namespace std ; 
constexpr int N = 1e5 + 5 ; 
int n , m , k , v ; 
set < int > rb[N] , cb[N] ; 
struct Fenwick_Tree {
    int btree[N] , n ; 
    void alt ( int x , int y ) { for ( int i = x;i < N;i += lo(i) ) btree[i] = max ( btree[i] , y ) ; return ; }
    int qry ( int x ) { int z = 0 ; for ( int i = x ; i ; i -= lo(i) ) z = max ( z , btree[i] ) ; return z ; }
} RD , DR ; // suf -> max , qry [i,i] == pre -> qry , alter [i,i] , 维护最贴近左下和右上的路径
bool checkd ( int x , int y ) { // 前一个可以经过他，后一个直接把他创飞了(最贴近的路线都经过不了这个点)
    if ( x < 1 || x > n || y < 1 || y > m ) return 0 ; 
    return DR.qry ( x - 1 ) <= y && DR.qry ( x ) >= y ; // woqu RD/DR 打反了
}
bool checkr ( int x , int y ) {
    if ( x < 1 || x > n || y < 1 || y > m ) return 0 ; 
    return RD.qry ( y - 1 ) <= x && RD.qry ( y ) >= x ; 
}
void addB ( int x , int y ) { rb[x].insert ( y ) , cb[y].insert ( x ) ; }
void alterD ( int x , int y ) {
    DR.alt ( x - 1 , y + 1 ) ;// [x-1,n] 都需要避开 (x,y)
    if ( y != m ) {
        set < int > :: iterator it = cb[y + 1].lower_bound ( x ) ; 
        if ( checkd ( *it , y + 1 ) ) alterD ( *it , y + 1 ) ; // 往下更新
    }
    if ( x != 1 ) {
        set < int > :: iterator it = rb[x - 1].upper_bound ( y + 1 ) ; // 往上更新。
        if ( it == rb[x - 1].begin() ) return ; -- it ;
        if ( *it >= DR.qry ( x - 2 ) ) alterD ( x - 1 , *it ) ;
    } 
}
void alterR ( int x , int y ) {
    RD.alt ( y - 1 , x + 1 ) ; // [y-1,m] 都需要避开 (x,y)
    if ( x != n ) {
        set < int > :: iterator it = rb[x + 1].lower_bound ( y ) ; 
        if ( checkr ( x + 1 , *it ) ) alterR ( x + 1 , *it ) ; 
    }
    if ( y != 1 ) {
        set < int > :: iterator it = cb[y - 1].upper_bound ( x + 1 ) ; 
        if ( it == cb[y - 1].begin() ) return ; -- it ; 
        if ( *it >= RD.qry ( y - 2 ) ) alterR ( *it , y - 1 ) ;
    } 
    return ; 
}
void Operation ( int r , int c , int z ) {
    bool bd = checkd ( r , c ) , br = checkr ( r , c ) ; 
    if ( bd && br ) return ( cout << "TAK\n" , v ^= z ) , void () ; 
    // cout << bd << " " << br << ' ' << r << " " << c << '\n' ;
    // cout << RD.qry ( c - 1 ) << ' ' << RD.qry ( c ) << ' ' << r << '\n' ;
    addB ( r , c ) ;
    if ( bd ) alterD ( r , c ) ; 
    if ( br ) alterR ( r , c ) ; 
    return cout << "NIE\n" , void () ; 
}
signed main () {
    ios::sync_with_stdio(false) , cin.tie(0) , cout.tie(0) ;
    cin >> n >> m >> k ; 
    RD.alt ( 1 , 1 ) , DR.alt ( 1 , 1 ) ; 
    RD.alt ( m , n ) , DR.alt ( n , m ) ; 
    for ( int i = 1;i <= n;++i ) addB ( i , m + 1 ) ; 
    for ( int i = 1;i <= m;++i ) addB ( n + 1 , i ) ; 
    while ( k-- ) {
        int r , c , z ; cin >> r >> c >> z ; 
        r = ( r ^ v ) % n + 1 , c = ( c ^ v ) % m + 1 ; 
        Operation ( r , c , z ) ;
    }
    return 0 ;
}
```
