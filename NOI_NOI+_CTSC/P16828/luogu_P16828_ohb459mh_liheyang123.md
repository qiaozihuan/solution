说句闲话：~~感觉这题很唐吧？但是这题（在 NOIp2025 中）确实差点把我送退役~~，希望 NOIp2026 的 t2,t3 都能这么简单，++rp。如果对题解有任何问题，欢迎私信交流，做法与[这篇题解](https://www.luogu.com.cn/article/jl23yf6f)相似，也许可以当作一个更详细的解释？

### solution

首先考虑一个以某个节点为根，存在多少种遍历树的方案 $f_x$，显然是 $f_x=g_x\times\prod (g_i-1)!$，对于所有满足 $u>v$ 的数对 $(u,v)$，若 $u$ 为 $v$ 的祖先有 $a$ 对，那么这一部分贡献总和是 $a\times f_x$，并且在包括 $u$ 及其不包含 $v$ 的子树上所有节点计数加 $a$；若 $u$ 是 $v$ 的子孙有 $b$ 对，这一部分贡献总和是 $0$，并且在包括 $u$ 及其不包含 $v$ 的子树上所有节点计数加 $b$；若 $u,v$ 不存在祖先关系共有 $c$ 对，那么这一部分贡献是 $\frac{c\times f_x}{2}$，原因是先访问 $u$ 再访问 $v$ 在所有情况的出现频率就是 $\frac{1}{2}$。显然存在 $a+b+c=\frac{n(n-1)}{2}$，其中 $a,b$ 的计算是简单的。

考虑差分维护，求 $x,y$ 的套路应该是[P1600](https://www.luogu.com.cn/problem/P1600)，对于每一个点 $u$ 差分出以 $u$ 为根所有方向的子树内小于 $u$、大于 $u$ 的点的数量，在对应位置加上贡献，实际上用 dfn 维护就能实现每个方向做 $O(1)$ 次差分。

实现不复杂，细节上我的实现对每个 $f_u$ 的贡献是 $f_u\times(\frac{n(n-1)}{2\times2}+\frac{x-y}{2})$，其中 $x$ 是前文所述“若 $u$ 为 $v$ 的祖先有 $a$ 对”在 $u$ 处的计数次数，$y$ 是前文所述“若 $u$ 为 $v$ 的子孙有 $b$ 对”在 $u$ 处的计数次数。

::::info[code（部分命名比较诡异，使用 AI 工具进行了重命名）]
```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long i64;
typedef long double ld;
typedef pair<int, int> PII;
#define int i64

namespace IO {
	const int BUF_SIZE = 1 << 20;
	char inbuf [ BUF_SIZE ], outbuf [ BUF_SIZE ];
	char *p1 = inbuf, *p2 = inbuf;
	int outpos = 0;
// Snow Whtie and the Mermaid;which one is worth praising?
	inline char getchar ( ) {
		if ( p1 == p2 ) {
			p1 = inbuf, p2 = inbuf + fread ( inbuf, 1, BUF_SIZE, stdin );
			if ( p1 == p2 ) return EOF;
		}return *p1++;
	}
// Between a glass jellyfish and a glass;which one is meaningful?
	template < typename T > inline T read ( ) {
		T x = 0, f = 1;
		char ch = getchar ( );
		while ( ch < '0' || ch > '9' ) { if ( ch == '-' ) f = -1; ch = getchar ( ); }
		while ( ch >= '0' && ch <= '9' ) { x = ( x << 1 ) + ( x << 3 ) + ( ch - '0' ); ch = getchar ( ); }
		return x * f;
	}
// Snow Whtie and the Mermaid;which one is worth praising?
	template < typename T> inline void write ( T x, char en = '\n' ) {
		if ( outpos >= BUF_SIZE - 32 ) { fwrite ( outbuf, 1, outpos, stdout ); outpos = 0;}
		if ( x < 0 ) { outbuf [ outpos++ ] = '-'; x = -x; }
		char temp [ 64 ]; int len = 0;
		do { temp [ len++ ] = x % 10 + '0'; x /= 10; } while ( x );
		while ( len-- ) outbuf [ outpos++ ] = temp [ len ];
		outbuf [ outpos++ ] = en;
	}
	inline void flush ( ) { if ( outpos ) fwrite ( outbuf, 1, outpos, stdout ); outpos = 0;}
// Romance,ideals,friendship;which one should be remembered?
	inline int read_str ( char *s ) {
		int len = 0; char ch = getchar ( );
		while ( ch <= ' ' && ch != EOF ) ch = getchar ( );
		while ( ch > ' ' && ch != EOF ) { s [ len++ ] = ch; ch = getchar ( ); }
		s [ len ] = '\0';
		return len;
	}
// Survival,atonement,death;which one do you crave?
	inline void write ( const char *s, char en = '\n' ) {
		while ( *s ) { outbuf [ outpos++ ] = *s++; if ( outpos >= BUF_SIZE - 32 ) flush ( ); }
		outbuf [ outpos++ ] = en; if ( outpos >= BUF_SIZE - 32 ) flush ( );
	}
}using namespace IO;

const int N = 5e5 + 10, md = 1e9 + 7;
int n, f [ N ], pmul [ N ], smul [ N ], fac [ N ];
vector < int > g [ N ]; 
int c [ N ], siz [ N ], dfn [ N ], nfd [ N ], times;
i64 diff [ N ];

struct BIT {
	int tree [ N ];
	void add ( int x, int v ) {
		for ( ; x <= n; x += x & -x ) tree [ x ] += v;
	}
	int query ( int x ) {
		int sum = 0;
		for ( ; x > 0; x -= x & -x ) sum += tree [ x ];
		return sum;
	}
	int query ( int l, int r ) {
		if ( l > r ) return 0;
		return query ( r ) - query ( l - 1 );
	}
} bit;

void dfs ( int u, int fa ) {
	nfd [ dfn [ u ] = ++times ] = u;
	siz [ u ] = 1;
	for ( auto v : g [ u ] ) {
		if ( v == fa ) continue;
		dfs ( v, u ), siz [ u ] += siz [ v ];
	}
}

void add_path ( int l, int r, i64 val ) {
	if ( l > r ) return;
	diff [ l ] = ( diff [ l ] + val % md + md ) % md;
	diff [ r + 1 ] = ( diff [ r + 1 ] - val % md + md ) % md;
}

void solve ( int u, int fa ) {
	int cnt1 = bit . query ( 1, u - 1 );
	int cnt2 = bit . query ( u + 1, n );
	bit . add ( u, 1 );
	for ( auto v : g [ u ] ) {
		if ( v == fa ) continue;
		int sb = bit . query ( 1, u - 1 ), lb = bit . query ( u + 1, n );
		solve ( v, u );
		int sa = bit . query ( 1, u - 1 ), la = bit . query ( u + 1, n );
		int cs = sa - sb, cl = la - lb;
		add_path ( dfn [ v ], dfn [ v ] + siz [ v ] - 1, cl - cs );
	}
	
	int tos = bit . query ( 1, u - 1 ) - cnt1;
	int tol = bit . query ( u + 1, n ) - cnt2;
	int os = ( u - 1 ) - tos;
	int ol = ( n - u ) - tol;
	add_path ( 1, dfn [ u ] - 1, ol - os );
	add_path ( dfn [ u ] + siz [ u ], n, ol - os );
}

signed main ( ) {
	n = read < int > ( );
	for ( int i = 1; i < n; ++i ) {
		int u = read < int > ( ), v = read < int > ( );
		g [ u ] . emplace_back ( v ), g [ v ] . emplace_back ( u );
	} pmul [ 0 ] = 1, smul [ n + 1 ] = 1, fac [ 0 ] = 1;
	for ( int i = 1; i <= n; ++i ) fac [ i ] = fac [ i - 1 ] * i % md;
	for ( int i = 1; i <= n; ++i ) pmul [ i ] = pmul [ i - 1 ] * fac [ g [ i ] . size ( ) - 1 ] % md;
	for ( int i = n; i; --i ) smul [ i ] = smul [ i + 1 ] * fac [ g [ i ] . size ( ) - 1 ] % md;
	for ( int i = 1; i <= n; ++i ) f [ i ] = fac [ g [ i ] . size ( ) ] * pmul [ i - 1 ] % md * smul [ i + 1 ] % md;
	dfs ( 1, 1 ), solve ( 1, 1 );
	
	i64 cur = 0, ans = 0, inv2 = 500000004;
	i64 tot = 1LL * n * ( n - 1 ) % md * inv2 % md;

	for ( int i = 1; i <= n; ++i ) {
		cur = ( cur + diff [ i ] ) % md;
		int u = nfd [ i ];
		i64 val = ( cur * inv2 % md + tot * inv2 % md ) % md;
		ans = ( ans + val * f [ u ] ) % md;
	}
	write ( ( ans % md + md ) % md ), flush ( );
	return 0;
}
```
