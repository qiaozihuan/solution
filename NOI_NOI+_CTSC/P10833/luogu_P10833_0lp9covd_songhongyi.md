答案显然不会很多。我们考虑快速过滤出一些可能的区间。

固定一个左端点，看看右侧可以取到什么地方。

显然右端点需要到达一个 $1$，且有长度应该恰为这段区间内的极值。

我们考虑以区间内的 $1$ 作为分界点，不难发现如果区间的最大值在其左侧，那么固定左端点后就可以求得这个最大值进而确定这个区间。

显然，在右侧的情况只需要固定右端点再这样做即可。

那么我们得到了不超过 $2n$ 个区间，只需要对每个区间求 $\operatorname{MEX}$ 即可找到所有合法区间。

离线使用线段树维护，复杂度为 $O(n \log n)$。

```cpp
//
// Problem: P10833 [COTS/CETS 2023] 下 Niz
// Contest: Luogu
// URL: https://www.luogu.com.cn/problem/P10833
// Memory Limit: 512 MB
// Time Limit: 1000 ms

#include <iostream>
#include <set>
#define lson x * 2
#define rson x * 2 + 1
using namespace std;
const int MAXN = 1e6 + 10;
int n, a[ MAXN ];
int p[ MAXN ], nxt[ MAXN ];
int mex[ MAXN ];
bool vis[ MAXN ];
void init()
{
    for ( int i = n; i >= 1; i-- )
    {
        nxt[ i ] = n + 1;
        if ( p[ a[ i ] ] )
        {
            nxt[ i ] = p[ a[ i ] ];
        }
        p[ a[ i ] ] = i;
    }
    int t = 1;
    for ( int i = 1; i <= n; i++ )
    {
        vis[ a[ i ] ] = 1;
        while ( vis[ t ] )
        {
            t++;
        }
        mex[ i ] = t;
    }
}
set< int > qs[ MAXN ];
void add( int l, int r )
{
    if ( l >= 1 and r <= n )
    {
        qs[ l ].insert( r );
    }
}
struct Node
{
    int mi, lzy;
} tr[ 4 * MAXN ];
void pushup( int x )
{
    tr[ x ].mi = min( tr[ lson ].mi, tr[ rson ].mi );
}
void pushdown( int x )
{
    tr[ lson ].mi = min( tr[ lson ].mi, tr[ x ].lzy );
    tr[ rson ].mi = min( tr[ rson ].mi, tr[ x ].lzy );
    tr[ lson ].lzy = min( tr[ lson ].lzy, tr[ x ].lzy );
    tr[ rson ].lzy = min( tr[ rson ].lzy, tr[ x ].lzy );
    tr[ x ].lzy = 1e9;
}
void build( int x, int l, int r )
{
    tr[ x ].lzy = tr[ x ].mi = 1e9;
    if ( l == r )
    {
        tr[ x ].mi = mex[ l ];
        return;
    }
    int mid = ( l + r ) / 2;
    build( lson, l, mid );
    build( rson, mid + 1, r );
    pushup( x );
}
int query( int x, int l, int r, int p )
{
    if ( l == r )
    {
        return tr[ x ].mi;
    }
    pushdown( x );
    int mid = ( l + r ) / 2;
    if ( p <= mid )
    {
        return query( lson, l, mid, p );
    }
    else
    {
        return query( rson, mid + 1, r, p );
    }
}
void update( int x, int l, int r, int L, int R, int v )
{
    if ( L <= l and r <= R )
    {
        tr[ x ].mi = min( tr[ x ].mi, v );
        tr[ x ].lzy = min( tr[ x ].lzy, v );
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
int solve()
{
    build( 1, 1, n );
    int cnt = 0;
    for ( int i = 1; i <= n; i++ )
    {
        for ( auto t : qs[ i ] )
        {
            if ( query( 1, 1, n, t ) == t - i + 2 )
            {
                cnt++;
            }
        }
        update( 1, 1, n, i, nxt[ i ] - 1, a[ i ] );
    }
    return cnt;
}

int main()
{
    cin.tie( 0 );
    cin >> n;
    for ( int i = 1; i <= n; i++ )
    {
        cin >> a[ i ];
    }
    init();
    int lst = 0;
    for ( int i = 1; i <= n; i++ )
    {
        if ( a[ i ] == 1 )
        {
            int ma = 1;
            for ( int j = i; j > lst; j-- )
            {
                ma = max( ma, a[ j ] );
                add( j, j + ma - 1 );
            }
            lst = i;
        }
    }
    int nxt = n + 1;
    for ( int i = n; i >= 1; i-- )
    {
        if ( a[ i ] == 1 )
        {
            int ma = 1;
            for ( int j = i; j < nxt; j++ )
            {
                ma = max( ma, a[ j ] );
                add( j - ma + 1, j );
            }
            nxt = i;
        }
    }
    cout << solve() << endl;
}
```
