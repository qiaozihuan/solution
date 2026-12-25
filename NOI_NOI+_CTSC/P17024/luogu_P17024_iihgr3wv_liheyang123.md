说句闲话：~~这题太水了~~，题解讲得没有官方题解详细，也许有些表述不清晰，如果对题解有任何问题，或者发现了错误，欢迎私信交流或联系我更正。

### solution

显然在一段前缀中，是不合法的，也就是这一段前缀的答案是 `-1`。

类似整体二分地进行分治，对于分治地每一个段 $[L,R]$，假设当前从高到低处理到了第 $k$ 位，必然存在一个分割点 $M$，满足 $[L,M)$，第 $k$ 位必须填 $1$，$[M,R]$ 可以填为 $0$。

具体地，就是分治的函数维护的信息是当前分支的区间 $[L,R]$、当前处理的位 $t$、高位的状态 $msk$，$[1,L)$ 符合高位状态的所有低位情况的和 $cnt$。

设一个计数器 $s$，先把 $s\leftarrow \sum\limits_{i=0}^{2^{t-1}-1}cnt_i$，然后在 $[L,R]$ 从小到大寻找这样的一个位置 $p$，满足这个位置符合所有高位要求，同时还在第 $t$ 位为 $0$，且 $[L,p]$ 所有满足要求的位置上的权值之和大于 $C$。

代码是简单的，显然分治每一层所有循环次数总和为 $n+2^k$，时间复杂度 $O(k(n+2^k))$。

```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long i64;
typedef long double ld;
typedef pair<int, int> PII;

namespace IO {
	const int BUF_SIZE = 1 << 20;
	char inbuf [ BUF_SIZE ], outbuf [ BUF_SIZE ];
	char *p1 = inbuf, *p2 = inbuf;
	int outpos = 0;
	inline char getchar ( ) {
		if ( p1 == p2 ) {
			p1 = inbuf, p2 = inbuf + fread ( inbuf, 1, BUF_SIZE, stdin );
			if ( p1 == p2 ) return EOF;
		}return *p1++;
	}
	template < typename T > inline T read ( ) {
		T x = 0, f = 1;
		char ch = getchar ( );
		while ( ch < '0' || ch > '9' ) { if ( ch == '-' ) f = -1; ch = getchar ( ); }
		while ( ch >= '0' && ch <= '9' ) { x = ( x << 1 ) + ( x << 3 ) + ( ch - '0' ); ch = getchar ( ); }
		return x * f;
	}
	template < typename T> inline void write ( T x, char en = '\n' ) {
		if ( outpos >= BUF_SIZE - 32 ) { fwrite ( outbuf, 1, outpos, stdout ); outpos = 0;}
		if ( x < 0 ) { outbuf [ outpos++ ] = '-'; x = -x; }
		char temp [ 64 ]; int len = 0;
		do { temp [ len++ ] = x % 10 + '0'; x /= 10; } while ( x );
		while ( len-- ) outbuf [ outpos++ ] = temp [ len ];
		outbuf [ outpos++ ] = en;
	}
	inline void flush ( ) { if ( outpos ) fwrite ( outbuf, 1, outpos, stdout ); outpos = 0;}
	inline int read_str ( char *s ) {
		int len = 0; char ch = getchar ( );
		while ( ch <= ' ' && ch != EOF ) ch = getchar ( );
		while ( ch > ' ' && ch != EOF ) { s [ len++ ] = ch; ch = getchar ( ); }
		s [ len ] = '\0';
		return len;
	}
	inline void write ( const char *s, char en = '\n' ) {
		while ( *s ) { outbuf [ outpos++ ] = *s++; if ( outpos >= BUF_SIZE - 32 ) flush ( ); }
		outbuf [ outpos++ ] = en; if ( outpos >= BUF_SIZE - 32 ) flush ( );
	}
}using namespace IO;

const int N = 2e6 + 10;
int n, k, w [ N ], ans [ N ];
i64 C, c [ N ];
void solve ( int L, int R, int t, int msk, vector < i64 > cnt ) {
	if ( L > R ) return;
	if ( t == 0 ) {	for ( int i = L; i <= R; ++i ) ans [ i ] = msk; return; }
	int half = 1 << ( t - 1 ); i64 S0 = 0;
	for ( int s = 0; s < half; ++s ) S0 += cnt [ s ];
	vector < i64 > next0 ( half );
	for ( int s = 0; s < half; ++s ) next0 [ s ] = cnt [ s ];
	int M = R + 1;
	if ( S0 >= C ) M = L;
	else {
		for ( int i = L; i <= R; ++i ) {
			bool flag = ( ( ( w [ i ] >> t ) & ~ ( msk >> t ) ) == 0 );
			if ( flag ) {
				if ( ! ( w [ i ] & ( 1 << ( t - 1 ) ) ) ) {
					int low = w [ i ] & ( half - 1 );
					if ( S0 + c [ i ] >= C ) { M = i; break; }
					S0 += c [ i ], next0 [ low ] += c [ i ];
				}
			}
		}
	}
	vector < i64 > next1 ( half );
	for ( int s = 0; s < half; ++s ) next1 [ s ] = cnt [ s ] + cnt [ s + half ];
	solve ( L, M - 1, t - 1, msk | ( 1 << ( t - 1 ) ), move ( next1 ) );
	solve ( M, R, t - 1, msk, move ( next0 ) );
}

signed main ( ) {
	n = read < int > ( ), k = read < int > ( ), C = read < i64 > ( );
	for ( int i = 1; i <= n; ++i ) w [ i ] = read < int > ( ), c [ i ] = read < i64 > ( );
	int idx = -1; i64 sum = 0;
	for ( int i = 1; i <= n; ++i ) {
		sum += c [ i ];
		if ( sum >= C ) { idx = i; break; }
	}
	if ( idx == -1 ) { for ( int i = 1; i <= n; ++i ) write ( -1 ); flush ( ); return 0; }
	for ( int i = 1; i < idx; ++i ) ans [ i ] = -1;
	vector < i64 > cnt ( 1 << k, 0 );
	for ( int i = 1; i < idx; ++i ) cnt [ w [ i ] ] += c [ i ];
	solve ( idx, n, k, 0, move ( cnt ) );
	for ( int i = 1; i <= n; ++i ) write ( ans [ i ] );
	flush ( );
	return 0;
}
```
