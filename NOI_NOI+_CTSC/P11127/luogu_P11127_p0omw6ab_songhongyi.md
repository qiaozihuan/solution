考虑有哪些点 $y$ 在 $x$ 前面。有四种情况：
* 存在一个点，$y$ 在其左子树，$x$ 在其右子树；
* $y$ 中序，$x$ 在其右子树；
* $y$ 先序，$x$ 在其子树；
* $y$ 在 $x$ 子树内，且这个子树在根前遍历。

四种情况中，第一种与操作无关，显然可以预处理出来，第四种在知道 $x$ 的遍历方式后只需要知道子树大小即可。
            
剩下的情况里，$y$ 都是 $x$ 的祖先。我们考虑对序列分块，并将一个块标记方式全同的称为整块，否则称为散块。

我们发现，一个整块对于一个点的影响是可以预处理的。具体来说，在预处理时，把每个块的 $O(\sqrt n)$ 个位置对应的子树子树加，然后对所有点统计。单次复杂度 $O(n)$，瓶颈在对所有点统计，总复杂度 $O(n \sqrt n)$。

那么散块贡献怎么处理呢？我们考虑维护每个点的散块贡献，那么新增一个散块时，就应该对这个数组子树加，删除时减。由于一次操作最多制造 $2$ 个散块，所以总共的散块个数时 $O(n)$ 的。这里需要 $O(n \sqrt n)$ 次子树加，而查询只有 $O(n)$ 次，所以用一个 $O(1) - O(\sqrt n)$ 的分块维护即可。查询时遍历每个整块，再加上散块的贡献即可。

总复杂度 $O(n \sqrt n)$。

```cpp
//
// Problem: P11127 [ROIR 2024 Day 2] 二叉树的遍历
// Contest: Luogu
// URL: https://www.luogu.com.cn/problem/P11127
// Memory Limit: 512 MB
// Time Limit: 1670 ms

#include <iostream>
using namespace std;
const int MAXN = 1e5 + 10, B = 320;
int son[ MAXN ][ 2 ];
int dfn[ MAXN ], siz[ MAXN ], pm[ MAXN ], pd[ MAXN ];
int L[ B ], R[ B ], id[ MAXN ];
int c;
void init( int n )
{
    for ( int i = 1; i <= n / B; i++ )
    {
        L[ ++c ] = ( i - 1 ) * B + 1;
        R[ c ] = i * B;
    }
    if ( R[ c ] < n )
    {
        L[ c + 1 ] = R[ c ] + 1;
        R[ ++c ] = n;
    }
    for ( int i = 1; i <= c; i++ )
    {
        for ( int j = L[ i ]; j <= R[ i ]; j++ )
        {
            id[ j ] = i;
        }
    }
}
int cc;
void dfs( int x )
{
    siz[ x ] = 1;
    dfn[ x ] = ++cc;
    if ( son[ x ][ 0 ] )
    {
        dfs( son[ x ][ 0 ] );
        siz[ x ] += siz[ son[ x ][ 0 ] ];
    }
    pm[ x ] = cc;
    if ( son[ x ][ 1 ] )
    {
        dfs( son[ x ][ 1 ] );
        siz[ x ] += siz[ son[ x ][ 1 ] ];
    }
    pd[ x ] = cc;
}
int resd[ MAXN ];
int su[ B ];
void add( int p, int v )
{
    su[ id[ p ] ] += v;
    resd[ p ] += v;
}
int query( int p )
{
    int res = 0;
    for ( int i = 1; i < id[ p ]; i++ )
    {
        res += su[ i ];
    }
    for ( int i = L[ id[ p ] ]; i <= p; i++ )
    {
        res += resd[ i ];
    }
    return res;
}
void Add( int l, int r, int v )
{
    add( l, v );
    add( r + 1, -v );
}
int typk[ B ], typs[ MAXN ];
void update( int l, int r, int x )
{
    for ( int i = l; i <= r; i++ )
    {

        if ( typs[ i ] == -1 )
        {
            Add( dfn[ i ] + 1, dfn[ i ] + siz[ i ] - 1, -1 );
        }
        else if ( typs[ i ] == 0 )
        {
            if ( son[ i ][ 1 ] )
            {
                Add( dfn[ son[ i ][ 1 ] ], dfn[ son[ i ][ 1 ] ] + siz[ son[ i ][ 1 ] ] - 1, -1 );
            }
        }
        typs[ i ] = x;
        if ( typs[ i ] == -1 )
        {
            Add( dfn[ i ] + 1, dfn[ i ] + siz[ i ] - 1, 1 );
        }
        else if ( typs[ i ] == 0 )
        {
            if ( son[ i ][ 1 ] )
            {
                Add( dfn[ son[ i ][ 1 ] ], dfn[ son[ i ][ 1 ] ] + siz[ son[ i ][ 1 ] ] - 1, 1 );
            }
        }
    }
}
void revert( int l, int r )
{
    for ( int i = l; i <= r; i++ )
    {
        if ( typs[ i ] == -1 )
        {
            Add( dfn[ i ] + 1, dfn[ i ] + siz[ i ] - 1, -1 );
        }
        else if ( typs[ i ] == 0 )
        {
            if ( son[ i ][ 1 ] )
            {
                Add( dfn[ son[ i ][ 1 ] ], dfn[ son[ i ][ 1 ] ] + siz[ son[ i ][ 1 ] ] - 1, -1 );
            }
        }
    }
}
void pushdown( int x )
{
    for ( int i = L[ x ]; i <= R[ x ]; i++ )
    {
        typs[ i ] = typk[ id[ i ] ];
        if ( typs[ i ] == -1 )
        {
            Add( dfn[ i ] + 1, dfn[ i ] + siz[ i ] - 1, 1 );
        }
        else if ( typs[ i ] == 0 )
        {
            if ( son[ i ][ 1 ] )
            {
                Add( dfn[ son[ i ][ 1 ] ], dfn[ son[ i ][ 1 ] ] + siz[ son[ i ][ 1 ] ] - 1, 1 );
            }
        }
    }
}
void Update( int l, int r, int x )
{
    if ( id[ l ] == id[ r ] )
    {
        if ( typk[ id[ l ] ] != 2 )
        {

            pushdown( id[ l ] );
            typk[ id[ l ] ] = 2;
        }
        update( l, r, x );
        return;
    }
    if ( typk[ id[ l ] ] != 2 )
    {
        pushdown( id[ l ] );
        typk[ id[ l ] ] = 2;
    }
    update( l, R[ id[ l ] ], x );
    for ( int i = id[ l ] + 1; i <= id[ r ] - 1; i++ )
    {
        if ( typk[ i ] == 2 )
        {
            revert( L[ i ], R[ i ] );
        }
        typk[ i ] = x;
    }
    if ( typk[ id[ r ] ] != 2 )
    {
        pushdown( id[ r ] );
        typk[ id[ r ] ] = 2;
    }
    update( L[ id[ r ] ], r, x );
}
int va[ MAXN ][ B ][ 2 ];
int Query( int x )
{
    int res = query( dfn[ x ] );
    int typ = ( typk[ id[ x ] ] == 2 ? typs[ x ] : typk[ id[ x ] ] );
    if ( typ == 1 )
    {
        res += siz[ x ] - 1;
    }
    else if ( typ == 0 )
    {
        res += siz[ son[ x ][ 0 ] ];
    }
    for ( int i = 1; i <= c; i++ )
    {
        if ( typk[ i ] != 2 and typk[ i ] != 1 )
        {
            res += va[ dfn[ x ] ][ i ][ typk[ i ] + 1 ];
        }
    }
    return res;
}
int main()
{
    cin.tie( 0 );
    int n, Q;
    cin >> n >> Q;
    init( n );
    for ( int i = 1; i <= n; i++ )
    {
        cin >> son[ i ][ 0 ] >> son[ i ][ 1 ];
    }
    dfs( 1 );
    for ( int i = 1; i <= n; i++ )
    {
        if ( son[ i ][ 0 ] and son[ i ][ 1 ] )
        {
            Add( dfn[ son[ i ][ 1 ] ], dfn[ son[ i ][ 1 ] ] + siz[ son[ i ][ 1 ] ] - 1,
                 siz[ son[ i ][ 0 ] ] );
        }
    }
    for ( int i = 1; i <= c; i++ )
    {
        for ( int j = L[ i ]; j <= R[ i ]; j++ )
        {
            va[ dfn[ j ] + 1 ][ i ][ 0 ]++;
            va[ dfn[ j ] + siz[ j ] ][ i ][ 0 ]--;
            if ( son[ j ][ 1 ] )
            {
                va[ dfn[ son[ j ][ 1 ] ] ][ i ][ 1 ]++;
                va[ dfn[ son[ j ][ 1 ] ] + siz[ son[ j ][ 1 ] ] ][ i ][ 1 ]--;
            }
        }
        for ( int j = 1; j <= n; j++ )
        {
            va[ j ][ i ][ 0 ] += va[ j - 1 ][ i ][ 0 ];
            va[ j ][ i ][ 1 ] += va[ j - 1 ][ i ][ 1 ];
        }
    }
    for ( int i = 1; i <= n; i++ )
    {
        typs[ i ] = -1;
        typk[ id[ i ] ] = -1;
    }
    while ( Q-- )
    {
        int op;
        cin >> op;
        if ( op == 1 )
        {
            int l, r, x;
            cin >> l >> r >> x;
            Update( l, r, x );
        }
        else
        {
            int x;
            cin >> x;
            cout << Query( x ) + 1 << '\n';
        }
    }
}
```
