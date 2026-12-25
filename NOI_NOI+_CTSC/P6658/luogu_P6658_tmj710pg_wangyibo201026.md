迫于上级压力，完成这个联考令我火大题。

显然，题目中的边三连通分量的描述，等价于在连通块中不存在 $2$ 条边，使得删完后这个连通块不连通。

发现边三连通分量是严格强于边双连通分量的，所以边双的割边一定是边三的割边。

现在原图被分割成了若干个连通块，我们对于每个连通块进行考虑。

通过上述描述，我们希望每次都能删去两条边，使得独立出来一个连通块

建出 DFS 树（显然是只有树边和返祖边），如果存在一条树边 $u \to v$，且只被一条非树边覆盖或者没有被非树边覆盖，那么这条边一定会被纳入边三的割边，唯一一条非树边也会被纳入边三的割边。显然割掉这最多两条边能使 $u$ 连通块和 $v$ 连通块断开。

考虑设 $u \to v$ 这条边有集合 $S_{u \to v}$，表示经过其非树边集合，假设 DFS 回溯过程中，$u$ 子树内有一条边 $i \to j(i \ne u)$，且 $S_{u \to v} = S_{i \to j}$，那么删去 $u \to v, i \to j$ 这两条边，一定能使 $v \sim i$ 中间这些部分独立出来，因为内部不存在跳出去的非树边。

这个过程是可以连续做的，我们当我们删去 $u \to v, i \to j$ 时，我们可以隐式的认为新建了 $u \to j$ 这条边，且 $S_{u \to j} = S_{u \to v}$，连续进行这个过程，不难发现是没有问题的。

当连通块不能再进行如上操作时，我们断言，不存在一个连通块，使得其中非树边只在内部消化，也就是不存在一个点集，使得其与其他部分只有两条连边。

当然，在实际代码中，我们可以显式的建新边出来，需要考虑一下重边的问题。

Code: 

```cpp
#include <bits/stdc++.h>
 
using namespace std;

// #define int long long
#define fir first
#define sec second
#define mkp make_pair 
#define pb push_back
#define lep( i, l, r ) for ( int i = ( l ); i <= ( r ); ++ i )
#define rep( i, r, l ) for ( int i = ( r ); i >= ( l ); -- i )
 
typedef long long ll;
typedef long double ld;
typedef unsigned long long ull;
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
mt19937_64 rnd ( time ( 0 ) );

const int N = 5e5 + 5;

int n, m, cnt, idx;
int dfn[N], low[N], diff[N], rd[N << 1], dad[N];
bool vis[N << 1], used[N];
ull hsh[N];
vector < int > g[N], rt;

int head[N], tot = 1;

struct Node {
  int to, next;
} edges[N << 1];

void add ( int u, int v ) {
  tot ++;
  edges[tot].to = v;
  edges[tot].next = head[u];
  head[u] = tot;
}

void tarjan ( int x, int lst ) {
  dfn[x] = low[x] = ++ idx;
  for ( int i = head[x]; i; i = edges[i].next ) {
    if ( !dfn[edges[i].to] ) {
      tarjan ( edges[i].to, i );
      low[x] = min ( low[x], low[edges[i].to] );
      if ( low[edges[i].to] > dfn[x] ) {
        vis[i] = vis[i ^ 1] = 1;
      }
    }
    else if ( i != ( lst ^ 1 ) ) {
      low[x] = min ( low[x], dfn[edges[i].to] );
    }
  }
}

void dfs ( int x, int lst ) {
  dfn[x] = ++ idx, used[x] = 1;
  for ( int i = head[x]; i; i = edges[i].next ) {
    if ( i != ( lst ^ 1 ) && !vis[i] ) {
      if ( !used[edges[i].to] ) {
        dfs ( edges[i].to, i );
        if ( diff[edges[i].to] > 1 ) {
          dad[edges[i].to] = x;
          g[x].push_back ( edges[i].to );
        }
        else {
          rt.push_back ( edges[i].to );
        }
        hsh[x] += hsh[edges[i].to], diff[x] += diff[edges[i].to];
      }
      else if ( dfn[edges[i].to] < dfn[x] ) {
        hsh[edges[i].to] -= rd[i], hsh[x] += rd[i];
        diff[edges[i].to] --, diff[x] ++;
      }
    }
  }
}

map < ull, int > mp;
vector < int > tmp, ans[N];

void dfs3 ( int x ) {
  tmp.push_back ( x );
  for ( int v : g[x] ) {
    dfs3 ( v );
  }
}

void dfs2 ( int x ) {
  for ( int &v : g[x] ) { 
    dfs2 ( v );
    if ( mp[hsh[v]] ) {
      int node = mp[hsh[v]], pos = node;
      tmp.clear ();
      while ( node != v ) {
        for ( int v2 : g[dad[node]] ) {
          if ( v2 != node ) {
            dfs3 ( v2 );
          }
        }
        tmp.push_back ( dad[node] );
        node = dad[node];
      }
      ans[++ idx] = tmp;
      v = pos, dad[pos] = x;
    }
    mp[hsh[v]] = v;
  }
}

void Solve () {
  read ( n ), read ( m );
  for ( int i = 1; i <= m; i ++ ) {
    int u, v;
    read ( u ), read ( v );
    add ( u, v ), add ( v, u );
  }
  for ( int i = 2; i <= 2 * m + 1; i ++ ) {
    rd[i] = rnd ();
  }
  for ( int i = 1; i <= n; i ++ ) {
    if ( !dfn[i] ) {
      tarjan ( i, 0 );
    }
  }
  idx = 0;
  memset ( dfn, 0, sizeof ( dfn ) );
  for ( int i = 1; i <= n; i ++ ) {
    if ( !dfn[i] ) {
      rt.push_back ( i );
      dfs ( i, 0 );
    }
  }
  idx = 0;
  for ( int x : rt ) {
    mp.clear ();
    dfs2 ( x );
  }
  for ( int x : rt ) {
    tmp.clear ();
    dfs3 ( x );
    ans[++ idx] = tmp;
  }
  for ( int i = 1; i <= idx; i ++ ) {
    sort ( ans[i].begin (), ans[i].end () );
  }
  sort ( ans + 1, ans + 1 + idx, [] ( vector < int > x, vector < int > y ) { return x[0] < y[0]; } );
  cout << idx << '\n';
  for ( int i = 1; i <= idx; i ++ ) {
    for ( int x : ans[i] ) {
      write ( x );
      putchar ( ' ' );
    }
    putchar ( '\n' );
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
