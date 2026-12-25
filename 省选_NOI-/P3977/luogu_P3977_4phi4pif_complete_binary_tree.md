[原题传送门](https://www.luogu.com.cn/problem/P3977)

看到 $m \le 6$，考虑状压。

我们记状态 $f(i,j)$ 为第 $i$ 行状态为 $j$ 的方案数。

我们预处理 $g(i,j)$ 为上一行状态为 $i$ 这一行状态为 $j$ 是否可行。

那么转移是显然的，$f(i, j) = \sum_k f(i - 1, k)[g(k,j)=1]$。

这样的转移是 $O(2^{2n}n)$ 的，只能得到 $50$ 分。

考虑到转移方程与 $i$ 无关，矩阵快速幂优化到 $O(2^{3m} \log n)$。

代码：

```cpp
#include<bits/stdc++.h>
using namespace std;

const int N = 1e6 + 5, M = 10;

typedef unsigned int uint;

int n, m, p, k, can[4];

struct mat {
    uint a[1 << 6][1 << 6];
    void csh( int __ = 0 ) { memset( a, __, sizeof a ); }
    void build1() { for( int i = 0; i < ( 1 << 6 ); ++i ) a[i][i] = 1; }
    friend mat operator*( mat a, mat b ) {
        mat c; c.csh();
        for( int i = 0; i < ( 1 << 6 ); ++i ) {
            for( int j = 0; j < ( 1 << 6 ); ++j ) {
                for( int k = 0; k < ( 1 << 6 ); ++k ) {
                    c.a[i][j] += a.a[i][k] * b.a[k][j];
                }
            }
        }
        return c;
    }
};

mat ksm( mat a, int b ) {
    mat ans, x = a;
    ans.csh(); ans.build1();
    while( b ) {
        if( b & 1 ) ans = ans * x;
        x = x * x, b >>= 1;
    }
    for( int i = 0; i < ( 1 << 6 ); ++i ) {
        for( int j = 0; j < ( 1 << 6 ); ++j ) {}
    }
    return ans;
}

bool check( int i, int j ) {
    for( int _i = 0; _i < m; ++_i ) {
        if( i & ( 1 << _i ) ) {
            if( _i >= k ) {
                if( i & ( can[2] << ( _i - k ) ) ) return 0;
                if( j & ( can[3] << ( _i - k ) ) ) return 0;
            }
            else {
                if( i & ( can[2] >> ( k - _i ) ) ) return 0;
                if( j & ( can[3] >> ( k - _i ) ) ) return 0;
            }
        }
    }
    for( int _i = 0; _i <= m; ++_i ) {
        if( j & ( 1 << _i ) ) {
            if( _i >= k ) {
                if( j & ( can[2] << ( _i - k ) ) ) return 0;
                if( i & ( can[1] << ( _i - k ) ) ) return 0;
            }
            else {
                if( j & ( can[2] >> ( k - _i ) ) ) return 0;
                if( i & ( can[1] >> ( k - _i ) ) ) return 0;
            }
        }
    }
    return 1;
}

int main(){
    ios::sync_with_stdio( 0 ), cin.tie( 0 ), cout.tie( 0 );
    cin >> n >> m >> p >> k;
    for( int i = 1; i <= 3; ++i ) {
        for( int j = 0; j < p; ++j ) {
            int __;
            cin >> __;
            if( i == 2 && j == k ) continue;
            can[i] |= ( __ << j );
        }
    }
    mat a; a.csh();
    for( int i = 0; i < ( 1 << m ); ++i )
        for( int j = 0; j < ( 1 << m ); ++j )
            a.a[i][j] = check( i, j );
    a = ksm( a, n - 1 );
    uint ans = 0;
    for( int i = 0; i < ( 1 << m ); ++i )
        for( int j = 0; j < ( 1 << m ); ++j )
            ans += a.a[i][j];
    cout << ans << endl;
    return 0;
}
```
