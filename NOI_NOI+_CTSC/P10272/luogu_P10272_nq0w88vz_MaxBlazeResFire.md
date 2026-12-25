设原串为 $x+R+x$ 的形式，第一次扩展成 $x+R+x+x$。

Observation1：下一次扩展的长度介于 $[|x|,2|x|]$ 之间；

Observation2：下一次扩展的长度若为 $|x|+k$，则 $k$ 必然是 $|x|$ 最小整周期的倍数。

当原串有最小整周期时答案可以快速幂计算；当原串没有最小整周期时，先将其扩展一步，整个串一定可以写作以原串最长 $\rm border$ 的最小整周期为单位 $X$ 的串 $[aX]+R+[b_0X]+[b_1X]+...$，其中 $R$ 为任意杂串。

这个时候暴力模拟 $\rm log$ 次，求得若干个 $b$，当 $b>a$ 之后每次扩展的长度就是 $a$。

复杂度 $O(n+\log V)$。

```
#include<bits/stdc++.h>
using namespace std;

#define int long long
#define MAXN 2000005
#define mod 998244353

char s[MAXN],t[MAXN];
int n,L,R,border[MAXN];

inline int fp( int x , int p ){ int res = 1; while( p ){ if( p & 1 ) res = res * x % mod; x = x * x % mod; p >>= 1; } return res; }
inline void chkadd( int &x , int k ){ x += k; if( x >= mod ) x -= mod; }
inline int reduce( int x ){ return x + ( x >> 31 & mod ); }

inline int getS( int R , int id ){
	int v1 = ( fp( 2 , R ) - 1 + mod ) % mod,v2 = ( fp( 2 , R ) - 2 - R + mod ) % mod;
	v1 = v1 * id % mod; return reduce( v1 - v2 );
}

inline int getV( int X , int P , int S ){
	if( !X ) return 0;
	int res = P + S; X --;
	while( S < P && X ) X --,S *= 2,chkadd( res , P + S );
	chkadd( res , X * ( X + 1 ) / 2 % mod * P % mod );
	chkadd( res , X * ( P + S ) % mod );
	return res;
}

signed main(){
	scanf("%s%lld%lld",s + 1,&L,&R); n = strlen( s + 1 );
	if( n == 1 ){ printf("%lld\n",( R - L + 1 ) % mod); return 0; }
	for( int i = 2 , j = 0 ; i <= n ; i ++ ){
		while( j && s[j + 1] != s[i] ) j = border[j];
		if( s[j + 1] == s[i] ) j ++; border[i] = j;
	}
	if( n % ( n - border[n] ) == 0 ){
		int k = n - border[n],c = n / k;
		int res = reduce( getS( R + 1 , c ) - getS( L , c ) );
		res = res * k % mod;
		printf("%lld\n",res);
		return 0;
	}
	else{
		for( int i = 1 ; i <= n ; i ++ ) t[i] = s[i];
		for( int i = 1 ; i <= border[n] ; i ++ ) t[n + i] = s[i];
		n = n + border[n];
		memset( border , 0 , sizeof( border ) );
		for( int i = 2 , j = 0 ; i <= n ; i ++ ){
			while( j && t[j + 1] != t[i] ) j = border[j];
			if( t[j + 1] == t[i] ) j ++; border[i] = j;
		}
		int A = 0;
		if( border[n] % ( border[n] - border[border[n]] ) == 0 ) A = border[n] - border[border[n]];
		else A = border[n];
		int P = 0,S = 0;
		for( P = 0 ; ; P ++ ){
			bool flag = 1;
			for( int i = 1 ; i <= A ; i ++ )
				if( t[P * A + i] != t[i] ){ flag = 0; break; }
			if( !flag ) break;
		}
		for( S = 0 ; ; S ++ ){
			bool flag = 1;
			for( int i = 1 ; i <= A ; i ++ )
				if( t[n - ( S + 1 ) * A + i] != t[i] ){ flag = 0; break; }
			if( !flag ) break;
		}
		int rem = n - ( P + S ) * A;
		int res1 = getV( R , P , S ) * A % mod;
		chkadd( res1 , R * rem % mod );
		int res2 = getV( L - 1 , P , S ) * A % mod;
		chkadd( res2 , ( L - 1 ) * rem % mod );
		printf("%lld\n",reduce( res1 - res2 ));
	}
	return 0;
}
```
