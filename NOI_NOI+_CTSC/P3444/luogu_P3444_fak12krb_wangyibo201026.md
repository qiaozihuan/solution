写了个贪心发现是假的，然后想一些 DP。

你发现当你拿到一个矩阵状态，你要么就是删很多次行，要么就是删很多次列，我们现在以删很多次行为例。那么删很多次行后，肯定只有到了不能继续删的时候会删列，我们设一个 pair 的 DP 状态 $f_{i, j}$ 表示删到还剩第 $i \sim j$ 列时你的行删到哪个区间了，不难发现这个区间根据贪心删应该是唯一的。

然后删的时候，我们从大往小转移，每次看能从左右两边哪个转移过来，然后不断的删除可以删除的行，得到最后的答案。如果存在某个状态删空了，我们记一个 $g_{i, j}$ 表示需要的步数，对其取 $\min$ 即可。最后别忘记对列做一遍即可。

code：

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
 
namespace IO{
	const int SIZE=1<<21;
	static char ibuf[SIZE],obuf[SIZE],*iS,*iT,*oS=obuf,*oT=oS+SIZE-1;
    int qr;
    char qu[55],c;
    bool f;
	#define getchar() (IO::iS==IO::iT?(IO::iT=(IO::iS=IO::ibuf)+fread(IO::ibuf,1,IO::SIZE,stdin),(IO::iS==IO::iT?EOF:*IO::iS++)):*IO::iS++)
	#define putchar(x) *IO::oS++=x,IO::oS==IO::oT?flush():0
	#define flush() fwrite(IO::obuf,1,IO::oS-IO::obuf,stdout),IO::oS=IO::obuf
	#define puts(x) IO::Puts(x)
	template<typename T>
    inline void read(T&x){
    	for(f=1,c=getchar();c<48||c>57;c=getchar())f^=c=='-';
    	for(x=0;c<=57&&c>=48;c=getchar()) x=(x<<1)+(x<<3)+(c&15); 
    	x=f?x:-x;
    }
    template<typename T>
    inline void write(T x){
        if(!x) putchar(48); if(x<0) putchar('-'),x=-x;
        while(x) qu[++qr]=x%10^48,x/=10;
        while(qr) putchar(qu[qr--]);
    }
    inline void Puts(const char*s){
    	for(int i=0;s[i];i++)
			putchar(s[i]);
		putchar('\n');
	}
	struct Flusher_{~Flusher_(){flush();}}io_flusher_;
}
using IO::read;
using IO::write;
 
template < class type > inline void chkmin ( type &x, type y ) { x = ( x <= y ? x : y ); }
template < class type > inline void chkmax ( type &x, type y ) { x = ( x >= y ? x : y ); }

const int N = 2005;

int k, n, m, ans = 1e18;
int sum[N][N];
pair < short, short > f[N][N];
short g[N][N];

int query ( int x, int y, int x2, int y2 ) {
  return sum[x2][y2] - sum[x - 1][y2] - sum[x2][y - 1] + sum[x - 1][y - 1];
}

void Solve () {
  ios :: sync_with_stdio ( false );
  cin.tie ( 0 ), cout.tie ( 0 );
  cin >> k >> m >> n;
  for ( int i = 1; i <= n; i ++ ) {
    for ( int j = 1; j <= m; j ++ ) {
      int x;
      cin >> x;
      sum[i][j] = sum[i - 1][j] + sum[i][j - 1] - sum[i - 1][j - 1] + x;
    }
  }
  f[1][m] = { 1, n };
  for ( int len = m; len >= 1; len -- ) {
    for ( int i = 1; i + len - 1 <= m; i ++ ) {
      int j = i + len - 1;
      if ( i - 1 >= 1 && f[i - 1][j].first > 0 && query ( f[i - 1][j].first, i - 1, f[i - 1][j].second, i - 1 ) <= k ) {
        f[i][j] = f[i - 1][j], g[i][j] = g[i - 1][j] + 1;
      }
      if ( j + 1 <= m && f[i][j + 1].first > 0 && query ( f[i][j + 1].first, j + 1, f[i][j + 1].second, j + 1 ) <= k ) {
        f[i][j] = f[i][j + 1], g[i][j] = g[i][j + 1] + 1;
      }
      if ( f[i][j].first > 0 ) {
        while ( f[i][j].first <= f[i][j].second && query ( f[i][j].first, i, f[i][j].first, j ) <= k ) {
          f[i][j].first ++, g[i][j] ++;
        }
        if ( f[i][j].first > f[i][j].second ) {
          f[i][j].first = f[i][j].second = -1;
          continue;
        }
        while ( f[i][j].first <= f[i][j].second && query ( f[i][j].second, i, f[i][j].second, j ) <= k ) {
          f[i][j].second --, g[i][j] ++;
        }
        if ( f[i][j].first > f[i][j].second ) {
          f[i][j].first = f[i][j].second = -1;
          continue;
        }
      }
    }
  }
  for ( int i = 1; i <= m; i ++ ) {
    for ( int j = 1; j <= m; j ++ ) {
      if ( f[i][j].first == -1 ) {
        ans = min ( ans, 1ll * g[i][j] );
      }
      f[i][j].first = f[i][j].second = g[i][j] = 0;
    }
  }
  f[1][n] = { 1, m };
  for ( int len = n; len >= 1; len -- ) {
    for ( int i = 1; i + len - 1 <= n; i ++ ) {
      int j = i + len - 1;
      if ( i - 1 >= 1 && f[i - 1][j].first > 0 && query ( i - 1, f[i - 1][j].first, i - 1, f[i - 1][j].second ) <= k ) {
        f[i][j] = f[i - 1][j], g[i][j] = g[i - 1][j] + 1;
      }
      // cout << i << " " << j << " " << i << " " << j + 1 << " " << query ( j + 1, f[i][j + 1].first, j + 1, f[i][j + 1].second ) << '\n';
      if ( j + 1 <= n && f[i][j + 1].first > 0 && query ( j + 1, f[i][j + 1].first, j + 1, f[i][j + 1].second ) <= k ) {
        f[i][j] = f[i][j + 1], g[i][j] = g[i][j + 1] + 1;
      }
      if ( f[i][j].first > 0 ) {
        while ( f[i][j].first <= f[i][j].second && query ( i, f[i][j].first, j, f[i][j].first ) <= k ) {
          f[i][j].first ++, g[i][j] ++;
        }
        if ( f[i][j].first > f[i][j].second ) {
          f[i][j].first = f[i][j].second = -1;
          continue;
        }
        while ( f[i][j].first <= f[i][j].second && query ( i, f[i][j].second, j, f[i][j].second ) <= k ) {
          f[i][j].second --, g[i][j] ++;
        }
        if ( f[i][j].first > f[i][j].second ) {
          f[i][j].first = f[i][j].second = -1;
          continue;
        }
      }
    }
  }
  for ( int i = 1; i <= n; i ++ ) {
    for ( int j = i; j <= n; j ++ ) {
      // cout << i << " " << j << " " << g[i][j] << '\n';
      if ( f[i][j].first == -1 ) {
        ans = min ( ans, 1ll * g[i][j] );
      }
    }
  }
  cout << ans;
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

注意一下空间大小之类的。
