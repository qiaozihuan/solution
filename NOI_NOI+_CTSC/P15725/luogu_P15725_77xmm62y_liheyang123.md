考虑现在已知了 LCP 长度，且知道它在字典树上对应的位置 $u$，那么答案就是从根到 $u$ 所有节点的被覆盖次数之和。

考虑二分去处理这个 LCP 长度，当然，也相应地得到了节点对应的哈希，可以定位到这个节点。

于是这个题就做完了。

值得注意的是，如果两个底数分别是 $131,13331$，如果直接用 u64 自然溢出，是过不了的。

code

```cpp

const int N = 2e5 + 10;
const u64 B1 = 131, B2 = 13331;
const u64 M1 = 1000000007, M2 = 1000000009;
int n, m, q, a [ N ], slen [ N ], tlen [ N ]; 
string s [ N ], t [ N ];
u64 p1 [ N ], p2 [ N ];
int son [ N ][ 26 ], siz [ N ], idx;
i64 sum [ N ];
u64 hhsh1 [ N ], hhsh2 [ N ];
unordered_map < u64, int > mp;
vector < vector < u64 > > thsh1, thsh2;
u64 gen ( u64 h1, u64 h2 ) { return ( h1 << 32 ) | h2; }

void build ( ) {
	mp [ gen ( 0, 0 ) ] = 0;
	for ( int i = 1; i <= n; ++i ) {
		int u = 0;
		for ( int j = 0; j < slen [ i ]; ++j ) {
			auto &nex = son [ u ][ s [ i ][ j ] - 'a' ];
			if ( !nex ) {
				nex = ++idx;
				hhsh1 [ nex ] = ( hhsh1 [ u ] * B1 + s [ i ][ j ] - 'a' + 1 ) % M1;
				hhsh2 [ nex ] = ( hhsh2 [ u ] * B2 + s [ i ][ j ] - 'a' + 1 ) % M2;
				mp [ gen ( hhsh1 [ nex ], hhsh2 [ nex ] ) ] = nex;
			} u = nex, ++siz [ u ];
		}
	} 
	for ( int u = 0; u <= idx; ++u ) {
		for ( int j = 0; j < 26; ++j ) if ( son [ u ][ j ] ) {
			sum [ son [ u ][ j ] ] = sum [ u ] + siz [ son [ u ][ j ] ];
		}
	}
}

i64 query ( int k ) {
	u64 pre1 = 0, pre2 = 0;
	for ( int i = 1; i <= k; ++i ) {
		int L = 1, R = tlen [ a [ i ] ], best = 0;
		while ( L <= R ) {
			int mid = L + R >> 1; 
			u64 h1 = ( pre1 * p1 [ mid ] + thsh1 [ a [ i ] ][ mid ] ) % M1; 
			u64 h2 = ( pre2 * p2 [ mid ] + thsh2 [ a [ i ] ][ mid ] ) % M2;
			if ( mp . count ( gen ( h1, h2 ) ) ) best = mid, L = mid + 1;
			else R = mid - 1;
		} 
		pre1 = ( pre1 * p1 [ best ] + thsh1 [ a [ i ] ][ best ] ) % M1;
		pre2 = ( pre2 * p2 [ best ] + thsh2 [ a [ i ] ][ best ] ) % M2;
		if ( best < tlen [ a [ i ] ] ) break;
	} return sum [ mp [ gen ( pre1, pre2 ) ] ];
}

signed main ( ) {
	n = read < int > ( ); 
	for ( int i = 1; i <= n; ++i ) slen [ i ] = read_str ( s [ i ] );
	m = read < int > ( ), thsh1 . resize ( m + 5 ), thsh2 . resize ( m + 5 ); 
	for ( int i = 1; i <= m; ++i ) tlen [ i ] = read_str ( t [ i ] );
	p1 [ 0 ] = p2 [ 0 ] = 1;
	for ( int i = 1; i < N; ++i ) p1 [ i ] = ( p1 [ i - 1 ] * B1 ) % M1, p2 [ i ] = ( p2 [ i - 1 ] * B2 ) % M2;
	for ( int i = 1; i <= m; ++i ) {
		thsh1 [ i ] . resize ( tlen [ i ] + 1 );
		thsh2 [ i ] . resize ( tlen [ i ] + 1 );
		for ( int j = 1; j <= tlen [ i ]; ++j )
			thsh1 [ i ][ j ] = ( thsh1 [ i ][ j - 1 ] * B1 + t [ i ][ j - 1 ] - 'a' + 1 ) % M1,
			thsh2 [ i ][ j ] = ( thsh2 [ i ][ j - 1 ] * B2 + t [ i ][ j - 1 ] - 'a' + 1 ) % M2;
	} build ( ), q = read < int > ( );
	while ( q --> 0 ) {
		int k = read < int > ( );
		for ( int i = 1; i <= k; ++i ) a [ i ] = read < int > ( );
		write ( query ( k ) );
	} IO :: flush ( );
	return 0;
}

```
