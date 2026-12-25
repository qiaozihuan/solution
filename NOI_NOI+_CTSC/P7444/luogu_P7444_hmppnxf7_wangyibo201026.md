卡不过去最后两个点了，来写篇题解qwq。

以下将 $a$ 的下标全部减一，从 $0$ 开始。

首先发现一个关键的事情是，$0$ 的位置只有两种可能，你可以将这两个位置拿出来。

你发现 mex 为 $i$ 时只和 $0 \sim i$ 这些数所在最短区间位置和 $i + 1$ 的位置有关，与 $> i + 1$ 的数全都没有关系，这启发我们设计一个 DP。

设 $f_{i, j, k}$ 表示填入 $0 \sim i - 1$ 这 $i$ 个数，其包含所有数所在位置的最短区间为 $[j, k]$ 的方案数，注意此时我们已经确定了 mex 值 $< i$ 的合法性，只需要保证 mex 为 $i$ 时合法即可。

转移是简单的，具体来说分两种情况：

- $a_i = 0$，此时 $i$ 必须填入 $[j, k]$ 里面，任选一个即可。

- $a_i \ne 0$，要分将 $i$ 填入 $[1, j - 1]$ 和 $[k + 1, n]$ 两种情况，必须满足两边的区间长度整除 $a_i$，因此填入的位置最多只有两个。

此时我们得到 $O(n^3)$ 做法，可以获得 $28$ 分。

你发现这个转移的限制其实是特别强的，不会有一步转移转移到两个相同的左端点而右端点不同，因此实际上对于所有 $i$ 的每个左端点，最多只有一个合法的右端点，我们利用一些记忆化手法可以做到 $O(n^2)$。

这里还是说一下具体的记忆化手法，将 DP 数组更改为 $f_{i, j}$，其中只存储一个值，再开一个 $r_{i, j}$ 表示此时 $j$ 对应的 $k$。

此时的瓶颈在与记录的空间大小而不是状态数大小，我们可以使用更加高超的记忆化手法将复杂度优化到状态数级别。具体来说，将 $f_{i, j}$ 的第一维给滚掉，然后将 $r_{i, j}$ 的第一维滚掉，将 $r$ 换成一个 map 类的东西，这样你的时间复杂度就优化到状态数级别了。

然后你提交一下就会发现这份代码拿到了 $80$ 分的高分并且最后一个 sub 过了三个点，猜测这个东西状态数是可控的，开始卡常，~~然而并没有卡出来~~。

提到因为要求整除所以状态数类似于 $\sum \sqrt a_i$，这东西可以用数学技巧分析出来是 $O(n \sqrt n)$ 级别的，于是我们可以通过本题。

code（这里放一下自己的 $80$ 分代码）：

```cpp
#include <bits/stdc++.h>
#include <bits/extc++.h>

using namespace std;
 
// #define int long long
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

const int N = 5e5 + 5;
const int mod = 998244353;

int n;
ll a[N];
int f[2][N]; // 填了 0 ~ i - 1，包含所有数的最短区间为 [l, r] 的方案数（仅针对 j <= i - 1 的 aj 合法）
__gnu_pbds :: gp_hash_table < int, int > r[3]; // 记忆化有值的右端点

void Solve () {
  ios :: sync_with_stdio ( false );
  cin.tie ( 0 ), cout.tie ( 0 );
  cin >> n;
  for ( int i = 0; i < n; i ++ ) {
    cin >> a[i];
  }
  for ( int i = 1; i <= n; i ++ ) { // 考虑值为 0 的位置
    if ( 1ll * ( i - 1 ) * i / 2ll + 1ll * ( n - i ) * ( n - i + 1 ) / 2ll == a[0] ) {
      f[1][i] = 1, r[1][i] = i;
    }
  }
  for ( int i = 1; i < n; i ++ ) { // 填了 0 ~ i - 1 -> 填了 0 ~ i
    for ( pii v : r[( i - 1 ) % 3] ) {
      f[i + 1 & 1][v.first] = 0;
    }
    r[( i + 1 ) % 3].clear ();
    for ( pii v : r[i % 3] ) {
      int j = v.first, k = v.second;
      if ( !k ) {
        continue;
      }
      if ( a[i] == 0 ) {
        f[i + 1 & 1][j] += 1ll * f[i & 1][j] * ( k - j + 1 - i ) % mod;
        f[i + 1 & 1][j] %= mod;
        r[( i + 1 ) % 3][j] = k;
      }
      else {
        // 填入 [1, j - 1]
        if ( a[i] % ( n - k + 1 ) == 0 && a[i] / ( n - k + 1 ) < j ) {
          f[i + 1 & 1][j - a[i] / ( n - k + 1 )] += f[i & 1][j];
          f[i + 1 & 1][j - a[i] / ( n - k + 1 )] %= mod;
          r[( i + 1 ) % 3][j - a[i] / ( n - k + 1 )] = k;
        }
        // 填入 [k + 1, n]
        if ( a[i] % j == 0 && a[i] / j < n - k + 1 ) {
          f[i + 1 & 1][j] += f[i & 1][j];
          f[i + 1 & 1][j] %= mod;
          r[( i + 1 ) % 3][j] = k + a[i] / j;
        }
      }
    }
  }
  cout << f[n & 1][1];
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
