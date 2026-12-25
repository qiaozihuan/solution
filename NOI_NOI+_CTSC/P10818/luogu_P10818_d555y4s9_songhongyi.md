首先可以很容易的通过模拟得出每次生成的随机数模 $i$ 的结果。

不难发现，如果当 $2^{k+1} \mid i$ 的时候，$k$ 这个二进制位的值就是生成的数的二进制位。

我们考虑设 $f_{i,j}$ 表示当前 $i$ 这一位上初始 $j$ 这一位的系数，显然可以通过 bitset 实现。

然后我们就得到了一系列的异或线性方程组，直接高消即可。自由元枚举一下即可。

```cpp
using ull = unsigned long long int;
const int MAXN = 1e5 + 10;
int n;
int a[ MAXN ], p[ MAXN ];
int t[ MAXN ];
bitset< 64 > bs[ 64 ], tmp[ 64 ];
bool check( ull x )
{
    bool f = 1;
    for ( int i = 1; i <= n; i++ )
    {
        x ^= x << 13;
        x ^= x >> 7;
        x ^= x << 17;
        // cerr << x % i << ' ' << t[ i ] << endl;
        if ( t[ i ] != x % i )
        {
            f = 0;
            return f;
        }
    }
    return f;
}
void solve( vector< pair< bitset< 64 >, bool > > v )
{
    v.resize( 64 );
    vector< int > fr;
    for ( int i = 0; i < 64; i++ )
    {
        if ( !v[ i ].first[ i ] )
        {
            for ( int j = i; j < 64; j++ )
            {
                if ( v[ j ].first[ i ] )
                {
                    swap( v[ i ], v[ j ] );
                    break;
                }
            }
        }
        if ( !v[ i ].first[ i ] )
        {
            fr.emplace_back( i );
        }
        else
        {
            for ( int j = 0; j < 64; j++ )
            {
                if ( i != j and v[ j ].first[ i ] )
                {
                    v[ j ].first ^= v[ i ].first;
                    v[ j ].second ^= v[ i ].second;
                }
            }
        }
    }
    int m = fr.size();
    for ( int i = 0; i < ( 1 << m ); i++ )
    {
        ull S = 0;
        for ( int j = 0; j < m; j++ )
        {
            if ( i & ( 1 << j ) )
            {
                S |= ( 1ull << fr[ j ] );
            }
        }
        for ( int j = 0; j < 64; j++ )
        {
            if ( v[ j ].first[ j ] )
            {
                bool t = v[ j ].second;
                for ( int k = j + 1; k < 64; k++ )
                {
                    if ( v[ j ].first[ k ] and ( ( 1ull << k ) & S ) )
                    {
                        t ^= 1;
                    }
                }
                if ( t )
                {
                    S |= 1ull << j;
                }
            }
        }
        if ( check( S ) )
        {
            cout << S << endl;
            return;
        }
    }
}
int main()
{
    io >> n;
    for ( int i = 1; i <= n; i++ )
    {
        io >> a[ i ];
        p[ a[ i ] ] = i;
    }
    for ( int i = n; i >= 1; i-- )
    {
        t[ i ] = p[ i ];
        swap( a[ t[ i ] ], a[ i ] );
        p[ a[ t[ i ] ] ] = t[ i ];
        p[ a[ i ] ] = i;
        t[ i ]--;
    }
    vector< pair< bitset< 64 >, bool > > v;
    for ( int i = 0; i < 64; i++ )
    {
        bs[ i ][ i ] = 1;
    }
    for ( int i = 1; i <= n; i++ )
    {
        for ( int j = 0; j < 64; j++ )
        {
            tmp[ j ] = bs[ j ];
        }
        for ( int j = 13; j < 64; j++ )
        {
            bs[ j ] ^= tmp[ j - 13 ];
        }
        for ( int j = 0; j < 64; j++ )
        {
            tmp[ j ] = bs[ j ];
        }
        for ( int j = 7; j < 64; j++ )
        {
            bs[ j - 7 ] ^= tmp[ j ];
        }
        for ( int j = 0; j < 64; j++ )
        {
            tmp[ j ] = bs[ j ];
        }
        for ( int j = 17; j < 64; j++ )
        {
            bs[ j ] ^= tmp[ j - 17 ];
        }
        for ( int j = 0; i % ( 1 << ( j + 1 ) ) == 0; j++ )
        {
            v.emplace_back( bs[ j ], ( ( 1 << j ) & t[ i ] ) );
        }
        if ( v.size() >= 64 )
        {
            break;
        }
    }
    solve( v );
}
```
