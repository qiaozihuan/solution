很少碰见这种不需要任何性质就是硬做的题目了，导致刚拿到手有点懵。

我们考察路径形态，将 $1 \to i$ 的路径拎出来，我们每次向一个邻域跳设置成可以走一条路径，合理设置断点。然后，我们每次以 $1$ 为根向下跳，唯一可以增加剩余可跳空间的操作是找到非目标结点子树中距离其最近的白点，跳过去再跳回来，这样子增加的可跳空间是最多的。

然后就是直接模拟了，实在不行没地方跳说明是真没招了，必须给答案 $+ 1$。

所以说邻域跳是假的，实际只是维护一个可跳量信息而已。

Code：

```cpp
#include <bits/stdc++.h>

using namespace std;

#define int long long
#define fir first
#define sec second
#define mkp make_pair 
#define pb push_back
#define lep( i, l, r ) for ( int i = ( l ); i <= ( r ); ++ i )
#define rep( i, r, l ) for ( int i = ( r ); i >= ( l ); -- i )

typedef unsigned long long ull;
typedef long long ll;
typedef long double ld;
typedef pair < int, int > pii;

char _c; bool _f; template < class type > inline void read ( type &x ) {
	_f = 0, x = 0;
	while ( _c = getchar (), !isdigit ( _c ) ) if ( _c == '-' ) _f = 1;
	while ( isdigit ( _c ) ) x = x * 10 + _c - '0', _c = getchar (); if ( _f ) { x = -x; }
}

template < class type > inline void chkmin ( type &x, type y ) { x = ( x <= y ? x : y ); }
template < class type > inline void chkmax ( type &x, type y ) { x = ( x >= y ? x : y ); }

const int N = 5e5 + 5;

int t, n, k;
int f[N], out[N]; // 每个结点离得最近的白点
string s;
vector < int > g[N];

void dfs ( int x, int fa ) {
  f[x] = ( s[x] == '1' ? 0 : 1e9 );
  for ( int v : g[x] ) {
    if ( v != fa ) {
      dfs ( v, x );
      f[x] = min ( f[x], f[v] + 1 );
    }
  }
}

void dfs2 ( int x, int fa, int val, int ans ) {
  multiset < int > p;
  p.insert ( 1e9 );
  for ( int v : g[x] ) {
    if ( v != fa ) {
      p.insert ( f[v] + 1 );
    }
  }
  if ( s[x] == '1' ) {
    val = k;
  }
  for ( int v : g[x] ) {
    if ( v != fa ) {
      p.erase ( p.find ( f[v] + 1 ) );
      int tmp = val;
      if ( *p.begin () <= val ) {
        tmp = max ( tmp, k - *p.begin () );
      }
      if ( tmp - 1 == -1 ) {
        dfs2 ( v, x, k - 1, ans + 1 );
      }
      else {
        dfs2 ( v, x, tmp - 1, ans );
      }
      p.insert ( f[v] + 1 );
    }
  }
  out[x] = ans + ( s[x] == '0' );
}

void Solve () {
  ios :: sync_with_stdio ( false );
  cin.tie ( 0 ), cout.tie ( 0 );
  cin >> t;
  while ( t -- ) {
    cin >> n >> k;
    cin >> s;
    s = " " + s;
    for ( int i = 1; i <= n; i ++ ) {
      g[i].clear ();
    }
    for ( int i = 1; i < n; i ++ ) {
      int u, v;
      cin >> u >> v;
      g[u].push_back ( v ), g[v].push_back ( u );
    }
    dfs ( 1, 0 );
    dfs2 ( 1, 0, k, 0 );
    for ( int i = 2; i <= n; i ++ ) {
      cout << out[i] << " ";
    }
    cout << '\n';
  }
}

signed main () {
#ifdef judge
  freopen ( "Code.in", "r", stdin );
  freopen ( "Code.out", "w", stdout );
  freopen ( "Code.err", "w", stderr );
#endif
  Solve ();
	return 0;
}
```
