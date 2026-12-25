说句闲话：~~这题太水了~~，希望 NOIp2026 的 t2,t3 都能这么简单，++rp。如果对题解有任何问题，欢迎私信交流

### solution

好像不同于其它题解？这题让我追忆起 24 写过的一个[经典题目](https://www.luogu.com.cn/problem/P1861)。

不管了，我是物理大蛇，直接势能建模，随便选择一个零势能点，尚未停课的同学应该都知道电势能，因此直接使用电势能相关符号，过程中也使用类似电势能相关名词解释。

对于任意一点 $u$，其势为 $\varphi_u$，那么对于任何一个存在的边 $(u,v,w)$，$\varphi_v=\varphi_u+w$，如果 $v$ 点被访问过，且 $\varphi_v\neq\varphi_u+w$，就说明能量不守恒，这是所有查询的答案都是 `inf` 或 `-1`。

答案为 $-1$ 的判断是容易的。

求出 $E_0=\sum b_i\times \varphi_i$。

现在问题转化为：给定一个长度为 $n$ 的序列 $\varphi$，求最大的 $E_t=\varphi_i\times a_i$，其中 $\sum a_i=\sum b_i$，且 $\forall |a_i|\leq x $。 

这个问题是简单的，只需要先假定所有 $a_i=-x$，然后从大到小开始填，每次尽量填为 $x$，显然可以 $O(1)$ 计算，答案为 $E_t-E_0$。

时间复杂度 $O(n\log n+m+q)$。

```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long i64;
typedef long double ld;
typedef pair<int, i64> PII;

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

const int N = 3e5 + 10;
int n, m, q;
i64 b [ N ], phi [ N ];
vector < PII > g [ N ];
bool vis [ N ], flag;


void solve ( ) {
	n = read < int > ( ), m = read < int > ( ), q = read < int > ( );
	for ( int i = 1; i <= n; ++i ) g [ i ] . clear ( ), vis [ i ] = 0;
	for ( int i = 1; i <= n; ++i ) b [ i ] = read < i64 > ( );
	for ( int i = 1; i <= m; ++i ) {
		int u = read < int > ( ), v = read < int > ( );
		i64 w = read < i64 > ( );
		g [ u ] . emplace_back ( v, w ), g [ v ] . emplace_back ( u, -w );
	} queue < int > Q; Q . push ( 1 );
	phi [ 1 ] = flag = 0, vis [ 1 ] = 1;
	while ( !Q . empty ( ) ) {
		auto u = Q . front ( ); Q . pop ( );
		for ( auto edge : g [ u ] ) {
			auto v = edge . first;
			auto w = edge . second;
			if ( vis [ v ] ) {
				if ( phi [ u ] + w != phi [ v ] ) {
					flag = 1; break;
				} 
			} else {
				phi [ v ] = phi [ u ] + w;
				Q . push ( v ), vis [ v ] = 1;
			}
		}
	}
	
	i64 E = 0, sum = 0;
	for ( int i = 1; i <= n; ++i ) E += b [ i ] * phi [ i ], sum += b [ i ];
	sort ( phi + 1, phi + 1 + n, greater < i64 > ( ) );
	vector < i64 > s ( n + 1, 0 );
	for ( int i = 1; i <= n; ++i ) s [ i ] = s [ i - 1 ] + phi [ i ];
	auto calc = [&] ( int x ) -> i64 {
		if ( x == 0 ) return 0;
		i64 T = sum + 1ll * n * x;
		i64 res = -1ll * x * s [ n ];
		if ( T > 0 ) {
			i64 k = ( T + 2ll * x - 1 ) / ( 2ll * x );
			i64 delta = T - ( k - 1 ) * 2ll * x;
			res += 2ll * x * s [ ( int ) k - 1 ] + delta * phi [ ( int ) k ];
		}
		return res;
	};
	while ( q --> 0 ) {
		int x = read < int > ( );
		if ( llabs ( sum ) > 1ll * n * x ) write ( -1 );
		else if ( flag ) write ( "inf" );
		else write ( calc ( x ) - E );
	}
}

signed main ( ) {
	for ( int t = read < int > ( ); t; --t ) solve ( );
	flush ( );
	return 0;
}
```
