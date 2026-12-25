首先将一杯体积为 $V$ 的水分为 $V$ 杯体积为 $1$ 的水。

考虑两杯水，两杯温度分别为 $a,b(a<b)$，现在我们考虑一种操作使得两杯水温度分别变为 $a + 1, b - 1$，体积保持不变。

设 $m(m \leq 1)$ 为温度为 $a$ 的向温度为 $b$ 转移的体积，有方程如下

$$
\frac{m \cdot a+b}{m+1}=b-1
$$

通过恒等变换，发现 $m$ 一定小于等于 $1$ 的，所以方程一定有解。现在我们拥有了一杯体积为 $1+m$ 温度为 $b-1$ 和一杯体积为 $1-m$ 温度为 $a$ 的，将体积为 $1+m$ 的中多出的 $m$ 移回去，根据热量守恒，另一杯会变为体积为 $1$，温度为 $a+1$ 的。

现在，我们实现了一种在两个体积为 $1$ 中的单位温度的转移，考虑贪心，我们将原题中体积为 $V$，温度为 $A$，目标温度为 $B$ ，拆分为 $V$ 杯体积为 $1$ 的，发现对于一杯水 $i$，若 $A_i<B_i$，只有满足 $A_i<A_j$ 且 $A_j>B_j$ 的才可以分出一部分热量分给 $i$，于是将 $A$ 从大到小排序即可。

补充：在实际实现中并不会拆分为 $V$ 杯，而是一起打包处理。 

```cpp
#include <bits/stdc++.h>
using namespace std;
#define ll long long
#define Re char y_y
#define rint register int
#define tam cerr << 1e3 * clock ( ) / CLOCKS_PER_SEC << 'm' << 's' << ' ' << ( &y_y - &x_x ) / 1024.0 / 1024.0 << 'M' << 'B' << '\n' , 0
char x_x;
const int N = 1e6 + 5;
char buf[ 1 << 23 ] , *p1 = buf , *p2 = buf , obuf[ 1 << 1 ] , *p3 = obuf;
#define getchar( ) ( p1 == p2 && ( p2 = ( p1 = buf ) + fread( buf , 1 , 1 << 23 , stdin ) , p1 == p2 ) ? EOF : *p1 ++ )
#define putchar( x ) ( p3 - obuf < 1 << 1 ) ? ( *p3 ++ = x ) : ( fwrite ( obuf , p3 - obuf , 1 , stdout ) , p3 = obuf , * p3 ++ = x )
template < class T >
inline void read ( T & s )
{
  s = 0; 
  bool q = false;
  char c = getchar ();
  while ( ! isdigit ( c ) ) { if (c == '-') q = true; c = getchar (); }
  while (isdigit (c) ) { s = (s << 1) + (s << 3) + (c ^ 48); c = getchar (); }
  if (q) s = -s;
}
template < class T , class ...Args >
inline void read ( T &s , Args &...x ) { read ( s ) , read ( x... ); }
#define pc putchar
stack < char > so;
template <class S>
inline void print ( S x )
{
  if ( x == 0 ) return pc ( '0' ) , pc ( ' ' ) , void ();
  if ( x < 0 ) x = - x , pc ( '-' );
  while ( x ) { so. push ( x % 10 + 48 ) , x /= 10; }
  while ( ! so. empty () ) pc ( so. top () ) , so. pop ();
  putchar ( ' ' );
}
template <class S , class ...Args>
inline void print ( S x , Args ...y ) { print ( x ) , print ( y ... ); }
#undef pc
inline void flush ( ) { fwrite ( obuf , p3 - obuf , 1 , stdout ) , p3 = obuf; }
#define endl putchar ( '\n' )
int n;
pair < int , int > a[ N ] , b[ N ];
void solve ( )
{
  read ( n ); ll sum = 0;
  for ( rint i = 1 ; i <= n ; i ++ )
  {
    int m , x , y; read ( m , x , y );
    a[ i ] = { x , m } , b[ i ] = { y , m };
    sum += 1ll * x * m - 1ll * y * m;
  } 
  if ( sum ) { puts ( "NIE" ); return; }
  sort ( a + 1 , a + n + 1 );
  sort ( b + 1 , b + n + 1 );
  if ( a[ 1 ]. first > b[ 1 ]. first || a[ n ]. first < b[ n ]. first ) { puts ( "NIE" ); return; }
  int p , q; p = q = n;
  while ( q )
  {
    int l = min ( a[ p ]. second , b[ q ]. second );
    sum += 1ll * l * ( a[ p ]. first - b[ q ]. first );
    if ( sum < 0 ) { puts ( "NIE" ); return; }
    a[ p ]. second -= l , b[ q ]. second -= l;
    if ( a[ p ]. second == 0 ) p --;
    if ( b[ q ]. second == 0 ) q --;
  }
  puts ( "TAK" );
}
Re; signed main ()
{ 
  int t; read ( t );
  while ( t -- ) solve ( );
  // return flush ( ) , tam;
  return flush ( ) , 0;
}
```
