直接 $4.00 s$ 过了好吧。

首先发现到保证 $x$ 是偶数，考虑这个限制有什么用。

你发现每个偶数都包含一个 $2$，而答案要模 $2^{20}$，更具体的，我们将每个 $a_i$ 拆分成 $(1 + b_i)$ 的形式，那么 $\prod a_i$ 就是：

$$\prod (1 + b_i)$$

考虑这个式子的意义就是，每次对每个 $i$，选择 $1$ 或者 $b_i$ 乘上，所有情况的总和。而我们知道 $b_i$ 都是偶数，所以最多选择 $19$ 个 $b_i$ 乘上，我们就只需要对于每个 $0 \le j \le 19$，维护如下：

$$v_j = \sum_{|S| = j} \prod_{p \in S} b_p$$

然后对于每个 $j$ 求和就是答案了。

操作的话，考虑打懒标记，根据如上计算方法，一样的可以合并 $v$ 的信息，这一步是简单的。

发现合并信息就是一个大小为 $20$ 的卷积，暴力卷积即可。

时间复杂度 $O(nt^2\log n)$，$t = 20$。

## Code

Code：

```cpp
#include <bits/stdc++.h>
 
using namespace std;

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

const int N = 2e5 + 5;
const int mod = 1 << 20;

int n, m;
int a[N], C[N][20];

struct Node {
  int tag, v[20];

  Node () {
    memset ( v, 0, sizeof ( v ) );
  }
} tree[N << 2];

inline void merge ( Node &res, Node ls, Node rs ) {
  memset ( res.v, 0, sizeof ( res.v ) );
  for ( int i = 0; i <= 19; i ++ ) {
    for ( int j = 0; i + j <= 19; j ++ ) {
      res.v[i + j] += 1ll * ls.v[i] * rs.v[j] % mod;
      res.v[i + j] %= mod;
    }
  }
}

void build ( int node, int lt, int rt ) {
  if ( lt == rt ) {
    tree[node].v[0] = 1;
    tree[node].v[1] = a[lt] - 1;
    return ;
  }
  int mid = lt + rt >> 1;
  build ( node << 1, lt, mid ), build ( node << 1 | 1, mid + 1, rt );
  merge ( tree[node], tree[node << 1], tree[node << 1 | 1] );
}

inline void addtag ( int node, int lt, int rt, int k ) {
  ll res = 1;
  Node lst = tree[node];
  for ( int i = 0; i <= 19; i ++ ) {
    tree[node].v[i] = 0;
  }
  for ( int i = 0; i <= min ( 19, rt - lt + 1 ); i ++ ) {
    for ( int j = 0; i + j <= 19; j ++ ) {
      tree[node].v[i + j] += 1ll * C[rt - lt + 1 - j][i] * res * lst.v[j] % mod;
      tree[node].v[i + j] %= mod;
    }
    res *= k;
    res %= mod;
  }
  tree[node].tag += k;
  tree[node].tag %= mod;
}

inline void pushdown ( int node, int lt, int rt ) {
  if ( tree[node].tag ) {
    int mid = lt + rt >> 1;
    addtag ( node << 1, lt, mid, tree[node].tag ), addtag ( node << 1 | 1, mid + 1, rt, tree[node].tag );
    tree[node].tag = 0;
  }
}

void update ( int node, int lt, int rt, int x, int y, int k ) {
  if ( x <= lt && rt <= y ) {
    addtag ( node, lt, rt, k );
    return ;
  }
  pushdown ( node, lt, rt );
  int mid = lt + rt >> 1;
  if ( x <= mid ) {
    update ( node << 1, lt, mid, x, y, k );
  }
  if ( mid + 1 <= y ) {
    update ( node << 1 | 1, mid + 1, rt, x, y, k );
  }
  merge ( tree[node], tree[node << 1], tree[node << 1 | 1] );
}

Node query ( int node, int lt, int rt, int x, int y ) {
  if ( x <= lt && rt <= y ) {
    return tree[node];
  }
  pushdown ( node, lt, rt );
  int mid = lt + rt >> 1;
  Node res;
  if ( x <= mid && mid + 1 <= y ) {
    merge ( res, query ( node << 1, lt, mid, x, y ), query ( node << 1 | 1, mid + 1, rt, x, y ) );
    return res;
  }
  else if ( x <= mid ) {
    return query ( node << 1, lt, mid, x, y );
  }
  else {
    return query ( node << 1 | 1, mid + 1, rt, x, y );
  }
}

void Solve () {
  read ( n ), read ( m );
  for ( int i = 1; i <= n; i ++ ) {
    read ( a[i] );
  }
  C[0][0] = 1;
  for ( int i = 1; i <= n; i ++ ) {
    C[i][0] = 1;
    for ( int j = 1; j <= min ( i, 20 ); j ++ ) {
      C[i][j] = C[i - 1][j - 1] + C[i - 1][j];
      C[i][j] %= mod;
    }
  }
  build ( 1, 1, n );
  while ( m -- ) {
    int op;
    read ( op );
    if ( op == 1 ) {
      int l, r, x;
      read ( l ), read ( r ), read ( x );
      if ( x ) {
        update ( 1, 1, n, l, r, x );
      }
    }
    else {
      int l, r;
      read ( l ), read ( r );
      Node res = query ( 1, 1, n, l, r );
      int ans = 0;
      for ( int i = 0; i <= 19; i ++ ) {
        ans += res.v[i];
        ans %= mod;
      }
      write ( ans );
      putchar ( '\n' );
    }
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
