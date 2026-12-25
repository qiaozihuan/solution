> 对着自己说阖眼片刻陷入甜美梦乡辗转直到醒来后便会抵达想要去的地方
>
> 却不知为何即使到了如今还在愧于身后小小的自己无尽的**怅惘**
> 
> ——《夏风》

也许有些表述不清晰，如果对题解有任何问题，或者发现了错误，欢迎私信交流或联系我更正。

### solution

严格不同于其它所有题解的做法，而且是最优解？写这篇题解时最优解（我的）1.48s，次优解 1.98s

树链剖分，设计 $H_{u,i}$ 表示 $u$ 节点子树内与 $u$ 间隔 $i$ 条边的哈希。但是这里我不知道为什么我写的线段树合并 TLE 了，所以就使用了树上启发式合并。

具体地，就是显然可以把轻儿子子树的所有信息合并到长儿子链上，如轻儿子 $H_{v,i}$ 对应信息合并到 $H_{u,i+1}$ 对应位置，直接两遍 dfs，一遍统计所有集合的出现次数，另一遍统一处理所有查询。对于所求集合为空集的情况，别的题解讲的很清楚了，就不再展开。

另外这里的哈希比较神秘，其实只是不太常用，我只要给所有不同的节点的原始权值，附上一个随机数权值，对一个集合只需要对所有元素的原始权值所附的随机数权值求和就行。

期望复杂度 $O(n+q)$。

```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long i64;
typedef unsigned long long u64;
typedef long double ld;
typedef pair<int, int> PII;
#define int i64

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

const int N = 1e5 + 10;
int n, q, a [ N ], mxd, tot;
int dep [ N ], mxdep[ N ], son [ N ];
int dfn [ N ], times;
vector < int > g [ N ];

u64 rnd [ N ];
u64 get ( int x ) { return rnd [ x ]; }
u64 merge ( u64 x, u64 y ) { return x + y; }

void pdfs1 ( int u, int p ) {
	mxd = max ( mxd, dep [ u ] = dep [ p ] + 1 );
	for ( auto v : g [ u ] ) {
		if ( v == p ) continue;
		pdfs1 ( v, u );
		mxdep [ u ] = max ( mxdep [ u ], mxdep [ v ] + 1 );
		if ( mxdep [ v ] >= mxdep [ son [ u ] ] ) son [ u ] = v;
	}
}
void pdfs2 ( int u, int p ) {
	dfn [ u ] = ++times;
	if ( son [ u ] ) pdfs2 ( son [ u ], u );
	for ( auto v : g [ u ] ) {
		if ( v == p || v == son [ u ] ) continue;
		pdfs2 ( v, u );
	}
}
u64 hsh [ N ];
unordered_map < u64, int > mp;
void dfs ( int u, int p ) {
	if ( son [ u ] ) dfs ( son [ u ], u );
	for ( auto v : g [ u ] ) {
		if ( v == p || v == son [ u ] ) continue;
		dfs ( v, u );
		for ( int i = 0; i <= mxdep [ v ]; ++i ) {
			mp [ hsh [ dfn [ u ] + i + 1 ] ] -= dep [ u ], mp [ hsh [ dfn [ v ] + i ] ] -= dep [ u ];
			hsh [ dfn [ u ] + i + 1 ] = merge ( hsh [ dfn [ u ] + i + 1 ], hsh [ dfn [ v ] + i ] );
			mp [ hsh [ dfn [ u ] + i + 1 ] ] += dep [ u ];
		}
	} mp [ hsh [ dfn [ u ] ] = get ( a [ u ] ) ] += dep [ u ];
}
vector < PII > ask [ N ];
int ans [ N ];
void solve ( int u, int p ) {
	if ( son [ u ] ) solve ( son [ u ], u );
	for ( auto v : g [ u ] ) {
		if ( v == p || v == son [ u ] ) continue;
		solve ( v, u );
		for ( int i = 0; i <= mxdep [ v ]; ++i ) {
			hsh [ dfn [ u ] + i + 1 ] = merge ( hsh [ dfn [ u ] + i + 1 ], hsh [ dfn [ v ] + i ] );
		}
	}
	hsh [ dfn [ u ] ] = get ( a [ u ] );
	for ( auto ele : ask [ u ] ) {
		auto d = ele . first, id = ele . second;
		ans [ id ] = mp [ hsh [ d - dep [ u ] + dfn [ u ] ] ] - 1;
		if ( dep [ u ] + mxdep [ u ] < d || d < dep [ u ] ) ans [ id ] = n * mxd - tot - 1;
	}
}

signed main ( ) {
	mt19937_64 rng ( chrono :: steady_clock :: now ( ) . time_since_epoch ( ) . count ( ) );
	for ( int i = 1; i < N; ++i ) rnd [ i ] = rng ( );
	n = read < int > ( ), q = read < int > ( );
	for ( int i = 1; i <= n; ++i ) a [ i ] = read < int > ( );
	for ( int i = 1; i < n; ++i ) {
		int u = read < int > ( ), v = read < int > ( );
		g [ u ] . emplace_back ( v ), g [ v ] . emplace_back ( u );
	} pdfs1 ( 1, 0 ), pdfs2 ( 1, 0 ), dfs ( 1, 0 );
	for ( int i = 1; i <= n; ++i ) tot += mxdep [ i ] + 1, hsh [ i ] = 0;
	for ( int i = 1; i <= q; ++i ) {
		int u = read < int > ( ), d = read < int > ( );
		ask [ u ] . emplace_back ( d, i );
	} solve ( 1, 0 );
	for ( int i = 1; i <= q; ++i ) write ( ans [ i ] );
	flush ( );
	return 0;
}
```
