最小圆覆盖板子题。

[题目传送门](https://www.luogu.com.cn/problem/P2533) [双倍经验](https://www.luogu.com.cn/problem/P1742)

## 思路

首先你应该学会使用三点定圆。\
如果不会，请出门左转 [九上数学课本](https://book.pep.com.cn/1321001301141/mobile/index.html)。

显然我们现在有了一个 $O(n^4)$ 的做法，即暴力枚举三个点，然后扫一遍检查是否全部覆盖，如果是就更新答案。

但是这样做显然是会超时的。我们想到增量法，过程如下：

一开始只有第一个点构成一个半径为 $0$ 的圆。然后枚举当前点 $i$：
1. 如果这个点在之前的最小圆中就跳过它。
2. 我们接着枚举第 $j\in[i + 1,n]$ 个点，如果这个点已经在当前最小圆中则不更新答案。否则以 $j$ 与 $i$ 所连直径为直径画圆。
3. 但是这时候有可能会导致第 $k\in[j+1,n]$ 点在圆外，这时可以以 $\triangle ijk$ 的外接圆，即以这三个点定一个圆，更新答案。

看起来这样的复杂度是 $O(n^3)$ 的（实际上也是），但可以想到使用随机化，将这 $n$ 个点任意重排，**期望复杂度** 即为 $O(n)$，证明如下：

由于一堆点最多只有 $3$ 个点确定了最小覆盖圆，因此 $n$ 个点中每个点参与确定最小覆盖圆的概率不大于 $\frac{3}{n}$，所以，每一层循环在第 $i$ 个点处跳到下一步的概率不大于 $\frac{3}{i}$。

依次设每一层循环的期望时间复杂度为 $T_1(n),T_2(n),T_3(n)$，则有：

$$
T_1(n)=O(n)+\sum^{n}_{i=1}\frac{3}{i}T_2(i)\\
T_2(n)=O(n)+\sum^{n}_{i=1}\frac{3}{i}T_3(i)\\
T_3(n)=O(n)
$$

将式子展开，不难得 $T_1(n)=T_2(n)=T_3(n)=O(n)$。

综上所述，期望的总时间复杂度为 $O(n)$。\
其实只要重排用的办法不差，是几乎不会跑出最坏情况的。

## 代码

```cpp
#include<bits/stdc++.h>

#ifndef CRT
#define endl '\n' 
#endif

using namespace std ;

typedef long long ll ;
typedef unsigned long long ull ;

const ll N = 1e6 + 5 ;

struct point 
{
	double x , y ;
	point ( double x = 0 , double y = 0 ) : x ( x ) , y ( y ) {}
	friend bool operator < ( point& a , point & b )
	{
	    return make_pair ( a.x , a.y ) < make_pair ( b.x , b.y ) ;
	}
} p [N] , ans ;

ll n ;

double r ;

double sqr ( double x )
{
	return x * x ;
}

double dis ( point a , point b )
{
	return sqrtl ( sqr ( a.x - b.x ) + sqr ( a.y - b.y ) ) ;
}

bool cmp ( double a , double b )
{
	return fabsl ( a - b ) < 1e-8 ;
}

point getans ( point a , point b , point c )
{
	double a1 , a2 , b1 , b2 , c1 , c2 ;
	point ans ;
	a1 = 2 * ( b.x - a.x ) , b1 = 2 * ( b.y - a.y ) , c1 = sqr ( b.x ) - sqr ( a.x ) + sqr ( b.y ) - sqr ( a.y ) ;
	a2 = 2 * ( c.x - a.x ) , b2 = 2 * ( c.y - a.y ) , c2 = sqr ( c.x ) - sqr ( a.x ) + sqr ( c.y ) - sqr ( a.y ) ;
	if ( cmp ( a1 , 0 ) )
	{
		ans.y = c1 / b1 ;
		ans.x = ( c2 - ans.y * b2 ) / a2 ;
	}
	else if ( cmp ( b1 , 0 ) ) 
	{
		ans.x = c1 / a1 ;
		ans.y = ( c2 - ans.x * a2 ) / b2 ;
	}
	else
	{
		ans.x = ( c2 * b1 - c1 * b2 ) / ( a2 * b1 - a1 * b2 ) ;
		ans.y = ( c2 * a1 - c1 * a2 ) / ( b2 * a1 - b1 * a2 ) ;
	}
	return ans ;
}

mt19937_64 gen ;

int main ()
{
	// freopen ( ".in" , "r" , stdin ) ;
	// freopen ( ".out" , "w" , stdout ) ;
	ios::sync_with_stdio ( 0 ) ;
	cin.tie ( 0 ) ;
	cout.tie ( 0 ) ;
	cin >> n ;
	for ( ll i = 1 ; i <= n ; i ++ )
	{
		cin >> p [i].x >> p [i].y ;
	}
	sort ( p + 1 , p + 1 + n ) ;
	ans = p [1] ;
	for ( ll i = 1 ; i <= n ; i ++ )
	{
		if ( dis ( ans , p [i] ) < r || cmp ( dis ( ans , p [i] ) , r ) ) 
		{
			continue ;
		}
		ans.x = ( p [i].x + p [1].x ) / 2 ;
		ans.y = ( p [i].y + p [1].y ) / 2 ;
		r = dis ( p [i] , p [1] ) / 2 ;
		for ( ll j = 2 ; j < i ; j ++ )
		{
			if ( dis ( ans , p [j] ) < r || cmp ( dis ( ans , p [j] ) , r ) )
			{
				continue ;
			}
			ans.x = ( p [i].x + p [j].x ) / 2 ;
			ans.y = ( p [i].y + p [j].y ) / 2 ;
			r = dis ( p [i] , p [j] ) / 2 ;
			for ( ll k = 1 ; k < j ; k ++ )
			{
				if ( dis ( ans , p [k] ) < r || cmp ( dis ( ans , p [k] ) , r ) )
				{
					continue ;
				}
				ans = getans ( p [i] , p [j] , p [k] ) ;
				r = dis ( ans , p [i] ) ;
			}
		}
	}
	printf ( "%.2lf %.2lf " , ans.x , ans.y ) ;
	printf ( "%.2lf" , r ) ;
	
	return 0 ;
}
```
