[qoj 最优解](https://qoj.ac/submission/3276639)。

upd：修正了一些笔误。其他笔误暂未发现，这里确保代码部分正确，如果仍有错误，欢迎指出。

考虑如何构造，注意到只要有长度为 $3$ 的链，假设这个长为 $3$ 的链节点为 $x\to y\to z$，且最终停在了 $z$，对于 $a_2$ 部分，可以全连在 $y$ 上，对于 $a_3$ 部分，可以交替连在 $x,y$ 上，那么就能构造出所求的树，假设最终的排列为 ${1,2,3,4,\cdots,n}$。

考虑 $7$ 种情况。

+ $a_1\geq 2$，显然可以构造，$x=a_1-1,y=a_1$。
+ $a_1=1$ 且 $a_2\geq 1$，可以链接 $(1,2),(1,3)$，有 $x=2,y=1$。
+ $a_1=1$ 且 $a_3\geq 4$，可以连接 $(1,2),(2,5),(1,6),(6,3),(1,4)$，有 $x=2,y=1$。
+ $a_1=0,a_2\geq2,a_3\geq1$，可以连接 $(1,4),(4,2),(1,3)$，有 $x=3,y=1$。
+ $a_1=0,a_2=1,a_3\geq4$，可以连接 $(1,5),(5,2),(1,3),(3,6),(1,7),(7,4)$，有 $x=3,y=1$。
+ $a_1=0,a_2=0,a_3\geq7$，可以连接 $(1,8),(8,5),(5,2),(8,3),(1,6),(1,4),(4,7)$，有 $x=4,y=1$。
+ 否则无解。

```cpp
void we ( int u, int v ) { write ( u, ' ' ), write ( v ); }
void sol1 ( int a, int b, int c ) {
	int tot = 1, cur = a - 1 , nex = a;
	for ( int i = 1; i <= a; ++i ) ++tot, we ( tot - 1, tot );
	for ( int i = 1; i <= b; ++i ) we ( nex, ++tot );
	for ( int i = 1; i <= c; ++i ) we ( cur, ++tot ), swap ( cur, nex );
	for ( int i = 1; i <= tot; ++i ) write ( i, ' ' ); outbuf [ outpos++ ] = '\n';
}
void sol2 ( int a, int b, int c ) {
	int tot = 3, cur = 2, nex = 1;
	we ( 1, 2 ), we ( 1, 3 ), --b, --a;
	for ( int i = 1; i <= b; ++i ) we ( nex, ++tot );
	for ( int i = 1; i <= c; ++i ) we ( cur, ++tot ), swap ( cur, nex );
	for ( int i = 1; i <= tot; ++i ) write ( i, ' ' ); outbuf [ outpos++ ] = '\n';
}
void sol3 ( int a, int b, int c ) {
	int tot = 6, cur = 2, nex = 1; --a, c -= 4;
	we ( 1, 2 ), we ( 2, 5 ), we ( 1, 6 ), we ( 6, 3 ), we ( 1, 4 );
	for ( int i = 1; i <= b; ++i ) we ( nex, ++tot );
	for ( int i = 1; i <= c; ++i ) we ( cur, ++tot ), swap ( cur, nex );
	for ( int i = 1; i <= tot; ++i ) write ( i, ' ' ); outbuf [ outpos++ ] = '\n';
}
void sol4 ( int a, int b, int c ) {
	int tot = 4, cur = 3, nex = 1; b -= 2, --c;
	we ( 1, 4 ), we ( 4, 2 ), we ( 1, 3 );
	for ( int i = 1; i <= b; ++i ) we ( nex, ++tot );
	for ( int i = 1; i <= c; ++i ) we ( cur, ++tot ), swap ( cur, nex );
	for ( int i = 1; i <= tot; ++i ) write ( i, ' ' ); outbuf [ outpos++ ] = '\n';
}
void sol5 ( int a, int b, int c ) {
	int tot = 7, cur = 3, nex = 1; --b, c -= 5;
	we ( 1, 5 ), we ( 5, 2 ), we ( 1, 3 ), we ( 3, 6 ), we ( 1, 7 ), we ( 7, 4 );
	for ( int i = 1; i <= b; ++i ) we ( nex, ++tot );
	for ( int i = 1; i <= c; ++i ) we ( cur, ++tot ), swap ( cur, nex );
	for ( int i = 1; i <= tot; ++i ) write ( i, ' ' ); outbuf [ outpos++ ] = '\n';
}
void sol6 ( int a, int b, int c ) {
	int tot = 8, cur = 4, nex = 1; c -= 7;
	we ( 1, 8 ), we ( 8, 5 ), we ( 5, 2 ), we ( 8, 3 ), we ( 1, 6 ), we ( 1, 4 ), we ( 4, 7 );
	for ( int i = 1; i <= b; ++i ) we ( nex, ++tot );
	for ( int i = 1; i <= c; ++i ) we ( cur, ++tot ), swap ( cur, nex );
	for ( int i = 1; i <= tot; ++i ) write ( i, ' ' ); outbuf [ outpos++ ] = '\n';
}

signed main ( ) {
	for ( int tt = read < int > ( ); tt; --tt ) {
		int n = read < int > ( ), a = read < int > ( );
		int b = read < int > ( ), c = read < int > ( );
		if ( a >= 2 ) sol1 ( a, b, c );
		else if ( a == 1 && b >= 1 ) sol2 ( a, b, c );
		else if ( a == 1 && c >= 4 ) sol3 ( a, b, c );
		else if ( a == 0 && b >= 2 && c >= 1 ) sol4 ( a, b, c );
		else if ( a == 0 && b == 1 && c >= 5 ) sol5 ( a, b, c );
		else if ( a == 0 && b == 0 && c >= 7 ) sol6 ( a, b, c );
		else write ( -1 );
	} flush ( );
	return 0;
}

```
