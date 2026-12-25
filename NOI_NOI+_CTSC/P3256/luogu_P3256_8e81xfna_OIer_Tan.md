[题目传送门](https://www.luogu.com.cn/problem/P3256)

## 思路

一看啊，这题很板啊，每个车的位置可以直接转成一个一次函数。

再看看，诶，只要出现在最上方过就行，那不就是 [	[HNOI2008] 水平可见直线](https://www.luogu.com.cn/problem/P3194) 了吗。

然后可以发现因为只考虑第一象限的部分，所以可以加一条 $y=0$ 的直线，或者直接特判。以及有可能会有直线共线，这个随便乱搞一下就行了。

## 代码

```cpp
#include <bits/stdc++.h>

#ifndef CRT
#define endl '\n'
#endif

using namespace std ;

typedef long long ll ;
typedef unsigned long long ull ;
typedef long double ld ;

const ll N = 50005 ;

struct node
{
	ll a , b , i ;
	friend bool operator < ( const node & a , const node & b )
	{
		if ( a.a != b.a )
		{
			return a.a < b.a ;
		}
		return a.b < b.b ;
	}
} l [N] ;

ll n ;

struct point 
{
	ld x , y ;
	explicit point ( const ld & a = 0 , const ld & b = 0 ) : x ( a ) , y ( b ) {}
} p1 [N] , p2 [N] ;

ld slope ( ll a , ll b )
{
	if ( l [a].a == l [b].a )
	{
		return 1e18 ;
	}
	return 1.0l * ( l [a].b - l [b].b ) / ( l [b].a - l [a].a ) ;
}

ll stk [N] , top = 0 ;

ll ans [N] ;

ld k [N] , v [N] ;

int main ()
{
#if not defined ( CRCC ) and not defined ( ONLINE_JUDGE )
	freopen ( ".in" , "r" , stdin ) ;
	freopen ( ".out" , "w" , stdout ) ;
#endif
	ios::sync_with_stdio ( 0 ) ;
	cin.tie ( 0 ) ;
	cout.tie ( 0 ) ;
	cin >> n ;
	for ( ll i = 1 ; i <= n ; i ++ )
	{
		cin >> k [i] ;
	}
	for ( ll i = 1 ; i <= n ; i ++ )
	{
		cin >> v [i] ;
	}
	for ( ll i = 1 ; i <= n ; i ++ )
	{
		l [i].b = k [i] ;
		l [i].a = v [i] ;
		l [i].i = i ;
	}
	// l [n + 1] = { 0 , 0 , n + 1 } ;
	sort ( l + 1 , l + 1 + n ) ;
	stk [++ top] = 1 ;
	for ( ll i = 2 ; i <= n ; i ++ )
	{
		while ( top && 
			( ( l [i].b > l [stk [top]].b ) || 
			( top > 1 && slope ( stk [top] , i ) < slope ( stk [top - 1] , stk [top] ) ) ) ) 
		{
			top -- ;
		}
		stk [++ top] = i ;
	}
	cerr << top << endl ;
	for ( ll i = 1 ; i <= top ; i ++ )
	{
		ans [i] = l [stk [i]].i ;
	}
	// for ( ll i = 1 ; i <= top ; i ++ )
	// {
	// 	if ( ans [i] == n + 1 )
	// 	{
	// 		swap ( ans [i] , ans [top] ) ;
	// 		top -- ;
	// 	}
	// }
	sort ( ans , ans + top + 1 ) ;
	cout << top << endl ;
	for ( ll i = 1 ; i <= top ; i ++ )
	{
		cout << ans [i] << " " ;
	}
	return 0 ;
}
```
