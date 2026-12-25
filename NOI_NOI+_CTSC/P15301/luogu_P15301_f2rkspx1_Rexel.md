题目问有多少长度为 $n$ 的排列，满足最长上升子序列长度为 $k$ 且关键点升序排列。

考虑第一个约束条件，使用经典 trick。

对于一个排列

设 $f_i$ 为以 $i$ 结尾的最长上升子序列长度，$g_i = \max_{j=1}^{i} f_j$，则显然有 $g_i \le g_{i+1} \le g_i + 1$，设 $dif$ 为 $g$ 的差分数组，考虑对 $dif$ 状压。

考虑顺序插入 $1 \sim n$，动态维护 $dif$。

设 $f_{i,s}$ 为前 $i$ 个数构成的排列，$dif$ 状态为 $s$ 的方案数。$i+1$ 插入至 $k$ 和 $k+1$ 之间，显然有新的 $dif_{k+1} = 1$。因为 $i+1$ 是最大的。设 $nxt_{s,i}$ 表示状态 $s$ 中的第 $i$ 的下一个 $1$ 的位置，那么有 $dif_{s,nxt_{s,k}+1} = 0$，因为这个 $1$ 在 $dif_{k+1}$ 加了。

$f$ 的转移枚举插入位置即可。

现在在考虑第二个条件。

这是简单的，我们新建一维表示上一个关键点插入的位置，转移类似。

```cpp
#include <bits/stdc++.h>
#define int long long
using namespace std;
#define rint register int
const int N = 2e5 + 5;
int n;
int f[ 2 ][ 1 << 15 ][ 16 ] , s[ 1 << 15 ];
void add ( int & x , int y ) { x += y; }
int k; bool vis[ N ];
signed main ()
{ 
  cin >> n;
  cin >> k;
  for ( rint i = 1 ; i <= k ; i ++ )
  {
    int p; cin >> p;
    vis[ p ] = 1;
  }
  f[ 0 ][ 0 ][ 0 ] = 1;
  int ans = 0;
  for ( rint i = 1 ; i <= n ; i ++ )
  {
    int c = i & 1;
    for ( rint j = 0 ; j < 1 << i ; j ++ ) for ( rint k = 0 ; k <= i ; k ++ ) f[ c ][ j ][ k ] = 0;
    for ( rint j = 0 ; j < 1 << i - 1 ; j ++ )
    {
      for ( rint l = 0 ; l <= i - 1 ; l ++ ) if ( f[ c ^ 1 ][ j ][ l ] )
      {
        if ( ! vis[ i ] )
        {
          add ( f[ c ][ j << 1 ^ ( i == 1 ? 1 : 3 ) ][ l + ( l > 0 ) ] , f[ c ^ 1 ][ j ][ l ] ); int p = -1;
          for ( rint k = i - 1 ; k ; k -- )
          {
            int s = ( j >> k << k + 1 ) + ( 1 << k ) + ( j & ( 1 << k ) - 1 );
            if ( j & ( 1 << k ) ) p = k;
            if ( ~ p ) s ^= ( 1 << p + 1 );
            add ( f[ c ][ s ][ l + ( k < l ) ] , f[ c ^ 1 ][ j ][ l ] );
          }
        }
        else
        {
          if ( ! l ) add ( f[ c ][ j << 1 ^ ( i == 1 ? 1 : 3 ) ][ 1 ] , f[ c ^ 1 ][ j ][ l ] ); int p = -1;
          for ( rint k = i - 1 ; k >= l && k ; k -- )
          {
            int s = ( j >> k << k + 1 ) + ( 1 << k ) + ( j & ( 1 << k ) - 1 );
            if ( j & ( 1 << k ) ) p = k;
            if ( ~ p ) s ^= ( 1 << p + 1 );
            add ( f[ c ][ s ][ k + 1 ] , f[ c ^ 1 ][ j ][ l ] );
          }
        }
      }
    }
  }
  for ( rint i = 1 ; i < 1 << n ; i ++ ) s[ i ] = s[ i >> 1 ] + ( i & 1 );
  for ( rint i = 0 ; i < 1 << n ; i ++ ) if ( s[ i ] == k )
  {
    for ( rint j = 0 ; j <= n ; j ++ ) if ( f[ n & 1 ][ i ][ j ] )
      add ( ans , f[ n & 1 ][ i ][ j ] );
  }
  cout << ans;
  return 0;
}
```
