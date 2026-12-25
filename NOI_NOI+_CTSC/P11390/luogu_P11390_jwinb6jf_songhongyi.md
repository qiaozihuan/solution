考虑一个位置 $i$，以及在其左边第 $a$ 个值相同的位置 $L$ 以及第 $a-1$ 个 $L'$ 和右边第 $b$ 个 $R$ 以及第 $b-1$ 个 $R'$，如果一个区间 $[l,r]$ 满足 $l \in (L,L']$，$r \in [R',R)$，那么 $[l,r]$ 就存在一个出现了 $a+b-1$ 次的数。我们枚举 $a,b,i$，可以得到 $O(kn)$ 个这样的矩形。

因为一个区间合法，一定需要在某一个这样的矩形内，所以对于某个 $k$，求答案只需要把这个 $k$ 对应的所有矩形求一个并的面积即可。但要求 $1$ 到 $k$ 包含，需要做的就是在扫描线的过程中，求出有多少个位置被所有颜色覆盖之类的问题。但我们大可不必，考虑到 $k\le 4$，我们考虑容斥。对于一个 $S$，将所有 $k_0 \in S$ 的矩形都加入，这样我们求得的是有多少个区间，覆盖的颜色是 $S$ 的子集。这就是一个最简单的容斥了。最后进行 $2^k$ 次矩形并即可。总复杂度为 $O(2^k nk \log n)$。

```cpp
//
// Problem: P11390 [COCI 2024/2025 #1] 教师 / Učiteljica
// Contest: Luogu
// URL: https://www.luogu.com.cn/problem/P11390
// Memory Limit: 500 MB
// Time Limit: 5000 ms

#include <iostream>
#include <vector>
#define lson x * 2
#define rson x * 2 + 1
using namespace std;
const int MAXN = 1e5 + 10;
struct Tree
{
    struct Node
    {
        int mi, cnt;
        int lzy;
    } tr[ 4 * MAXN ];
    void add( int x, int v )
    {
        tr[ x ].mi += v;
        tr[ x ].lzy += v;
    }
    void pushup( int x )
    {
        if ( tr[ lson ].mi < tr[ rson ].mi )
        {
            tr[ x ].mi = tr[ lson ].mi;
            tr[ x ].cnt = tr[ lson ].cnt;
        }
        else if ( tr[ lson ].mi > tr[ rson ].mi )
        {
            tr[ x ].mi = tr[ rson ].mi;
            tr[ x ].cnt = tr[ rson ].cnt;
        }
        else
        {
            tr[ x ].mi = tr[ lson ].mi;
            tr[ x ].cnt = tr[ lson ].cnt + tr[ rson ].cnt;
        }
    }
    void pushdown( int x )
    {
        if ( tr[ x ].lzy )
        {
            add( lson, tr[ x ].lzy );
            add( rson, tr[ x ].lzy );
            tr[ x ].lzy = 0;
        }
    }
    void build( int x, int l, int r )
    {
        tr[ x ].cnt = r - l + 1;
        tr[ x ].mi = tr[ x ].lzy = 0;
        if ( l == r )
        {
            return;
        }
        int mid = ( l + r ) / 2;
        build( lson, l, mid );
        build( rson, mid + 1, r );
    }
    void update( int x, int l, int r, int L, int R, int v )
    {
        if ( L <= l and r <= R )
        {
            add( x, v );
            return;
        }
        pushdown( x );
        int mid = ( l + r ) / 2;
        if ( L <= mid )
        {
            update( lson, l, mid, L, R, v );
        }
        if ( R > mid )
        {
            update( rson, mid + 1, r, L, R, v );
        }
        pushup( x );
    }
    int query( int l, int r )
    {
        int L = r - l + 1;
        if ( tr[ 1 ].mi != 0 )
        {
            return L;
        }
        else
        {
            return L - tr[ 1 ].cnt;
        }
    }
} T;
int a[ MAXN ];
vector< int > gz[ MAXN ];
vector< pair< int, int > > gza[ MAXN ][ 5 ], gzm[ MAXN ][ 5 ];
int nxt[ MAXN ][ 5 ], lst[ MAXN ][ 5 ];
void add( int k, int l, int r, int L, int R )
{
    if ( l > r or L > R )
    {
        return;
    }
    gza[ l ][ k ].emplace_back( L, R );
    gzm[ r + 1 ][ k ].emplace_back( L, R );
}
int main()
{
    cin.tie( 0 );
    int n, K;
    cin >> n >> K;
    for ( int i = 1; i <= n; i++ )
    {
        cin >> a[ i ];
    }
    for ( int i = n; i >= 1; i-- )
    {
        nxt[ i ][ 0 ] = i;
        for ( int j = 1; j <= 4; j++ )
        {
            if ( gz[ a[ i ] ].size() >= j )
            {
                nxt[ i ][ j ] = gz[ a[ i ] ][ gz[ a[ i ] ].size() - j ];
            }
            else
            {
                nxt[ i ][ j ] = n + 1;
            }
        }
        gz[ a[ i ] ].emplace_back( i );
    }
    for ( int i = 1; i <= n; i++ )
    {
        gz[ i ].clear();
    }
    for ( int i = 1; i <= n; i++ )
    {
        lst[ i ][ 0 ] = i;
        for ( int j = 1; j <= 4; j++ )
        {
            if ( gz[ a[ i ] ].size() >= j )
            {
                lst[ i ][ j ] = gz[ a[ i ] ][ gz[ a[ i ] ].size() - j ];
            }
            else
            {
                lst[ i ][ j ] = 0;
            }
        }
        gz[ a[ i ] ].emplace_back( i );
    }
    for ( int i = 1; i <= n; i++ )
    {
        for ( int j = 0; j <= K; j++ )
        {
            for ( int k = 0; k <= K; k++ )
            {
                if ( j + k + 1 <= K )
                {
                    add( j + k + 1, lst[ i ][ j + 1 ] + 1, lst[ i ][ j ], nxt[ i ][ k ],
                         nxt[ i ][ k + 1 ] - 1 );
                }
            }
        }
    }
    long long int ans = 0;
    for ( int S = 1; S < ( 1 << K ); S++ )
    {
        T.build( 1, 0, n + 1 );
        long long int res = 0;
        for ( int i = 0; i <= n + 1; i++ )
        {
            for ( int j = 1; j <= K; j++ )
            {
                if ( S & ( 1 << ( j - 1 ) ) )
                {
                    for ( auto t : gza[ i ][ j ] )
                    {
                        T.update( 1, 0, n + 1, t.first, t.second, 1 );
                    }
                    for ( auto t : gzm[ i ][ j ] )
                    {
                        T.update( 1, 0, n + 1, t.first, t.second, -1 );
                    }
                }
            }
            res += T.query( 0, n + 1 );
        }
        // cerr << S << " " << res << endl;
        if ( __builtin_popcount( S ) & 1 )
        {
            ans += res;
        }
        else
        {
            ans -= res;
        }
    }
    cout << ans << endl;
}
```
