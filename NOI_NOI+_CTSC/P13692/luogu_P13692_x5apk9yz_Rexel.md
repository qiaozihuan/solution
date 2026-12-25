分享一种不需要 DS 的神秘做法。

考虑暴力 DP。

设 $f_{i,j}$ 表示考虑前 $i$ 条通道，剩余 $j$ 的容量，转移是简单的。 

发现有效的状态数量不是很多。

具体的对于 $i$，如果 $j < k$，且 $f_{i,j} > f_{i,k}$，那么 $f_{i,j}$ 状态无效。

类似的，如果 $f_{i,j} > \min_{k=1}^{c} f_{i,k} + b$，那么 $f_{i,j}$ 状态也无效。

我们维护每个有效的状态转移即可。

```cpp
#include <bits/stdc++.h>
using namespace std;
#define fi first
#define se second
#define rint register int
long long fmain ();
const long long N = 2e5 + 5;
int n , c , b;
struct node { int a , v; } x[ N ];
long long mow ( int n , int c , int b , vector < int > & a , vector < int > & v ) 
{
  :: n = n , :: c = c , :: b = b;
  for ( rint i = 1 ; i <= n ; i ++ )
    x[ i ]. a = a[ i - 1 ];
  for ( rint i = 1 ; i <= n ; i ++ )
    x[ i ]. v = v[ i - 1 ];
  return fmain ();
}
long long mn[ N ];
vector < pair < int , long long > > f[ 2 ] , v;
long long fmain ()
{ 
  f[ 0 ]. push_back ( { c , 0 } );
  for ( rint i = 1 ; i <= n ; i ++ )
  {
    f[ i & 1 ]. clear (); f[ i & 1 ]. shrink_to_fit (); int d = i - 1 & 1;
    for ( rint j = 0 ; j < f[ d ]. size () ; j ++ )
    {
      if ( x[ i ]. v <= f[ d ][ j ]. fi )
        f[ d ^ 1 ]. push_back ( { f[ d ][ j ]. fi - x[ i ]. v , f[ d ][ j ]. se + x[ i ]. a } );
      else 
      {
        int k = ( x[ i ]. v - f[ d ][ j ]. fi ) / c;
        if ( c * k + f[ d ][ j ]. fi < x[ i ]. v ) k ++;
        f[ d ^ 1 ]. push_back ( { f[ d ][ j ]. fi + c * k - x[ i ]. v , f[ d ][ j ]. se + 1ll * ( k + 1 ) * x[ i ]. a + 1ll * k * b } );
      }
    } 
    v. clear ();
    mn[ i ] = 1e18;
    for ( rint j = 0 ; j < f[ d ^ 1 ]. size () ; j ++ )
      mn[ i ] = min ( mn[ i ] , f[ d ^ 1 ][ j ]. se );
    f[ d ^ 1 ]. push_back ( { c , mn[ i ] + b } );
    for ( rint j = 0 ; j < f[ d ^ 1 ]. size () ; j ++ )
      if ( f[ d ^ 1 ][ j ]. se <= mn[ i ] + b )
        v. push_back ( f[ d ^ 1 ][ j ] );
    f[ d ^ 1 ]. clear (); sort ( v. begin () , v. end () );
    for ( rint i = v. size () - 1 ; ~ i ; i -- )
    {
      if ( f[ d ^ 1 ]. size () && f[ d ^ 1 ]. back (). se <= v[ i ]. se ) continue;
      f[ d ^ 1 ]. push_back ( v[ i ] );
    }
  }
  long long ans = 1e18;
  for ( rint i = 0 ; i < f[ n & 1 ]. size () ; i ++ ) ans = min ( ans , f[ n & 1 ][ i ]. se + ( f[ n & 1 ][ i ]. fi == c ? 0 : b ) );
  return ans;
}
```
