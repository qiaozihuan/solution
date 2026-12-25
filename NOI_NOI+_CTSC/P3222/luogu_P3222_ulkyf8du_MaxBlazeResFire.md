前言：本题 **卡常 + 卡精度**。~~我左改右改上改下改先改 eps 再改 inf 再调靶子再判斜率再判边界最后对着题解对拍改式子前前后后交了将近三十发终于过了。~~

---

答案具有单调性，容易想到二分答案。

一个靶子 $(u,v_1,v_2)$ 被 $ax^2+bx(a<0,b>0)$ 打的条件是 $v_1\leq au^2+bu\leq v_2$，也即 $\displaystyle\frac{v_1}{u}\leq au+b\leq\frac{v_2}{u}$。

令 $a,b$ 为自变量，这个限制等同于 $\displaystyle au+b-\frac{v_1}{u}\geq 0,\displaystyle au+b-\frac{v_2}{u}\leq 0$，这是两个半平面的限制，我们发现，当这两个半平面与 **第二象限** 有交时，这个限制才满足。

于是问题转化为求 $2\times\rm mid$ 个半平面与第二象限的交的问题，复杂度 $O(n\log n)$。

---

如果你写完了上面的东西就过了，那我必须祝贺你。

接下来是卡题时间！

首先为了求出和第二象限的交，我们用以下直线把第二象限围起来：

```cpp
segment( vec2( -eps2 , eps2 ) , vec2( -eps2 , INF ) ) 
segment( vec2( -eps2 , INF ) , vec2( -INF , INF ) ) 
segment( vec2( -INF , INF ) , vec2( -INF , eps2 ) ) 
segment( vec2( -INF , eps2 ) , vec2( -eps2 , eps2 ) )
```

注意向量的方向问题；同理地，若我们在这里选择左侧半平面，上面所有不等号为 $\geq$ 的不等式，我们需要将其左边取反后变为 $\leq$。

然后，我们需要将不等式变为向量。可以简单地选择直线上的两个点，一开始我选择了 $\displaystyle(0,\frac{v_1}{u})$ 与 $\displaystyle(\frac{v_1}{u^2},0)$，然后死活被卡精度。于是为了减少浮点数多次计算带来可能的风险，我最终选择了某题解的取值 $\displaystyle(0,\frac{v_1}{u})$ 与 $\displaystyle(1,\frac{v_1}{u}-u)$。同样注意方向的问题。

然后就是注意极角问题。求半平面交时按照极角排序，若当前斜极角与队尾极角相同并且位于队尾直线右侧，不要把它加入队列中。

注意本题的范围达到了 $10^9$，并且可能出现极其毒瘤的半平面交于一个点的情况，可以考虑：

将 eps 开到 $10^{-18}$，inf 开到 $10^{17}$；

最开始对靶子上下界进行微小扰动。

注意额外的边界问题。队列中可能含有极大的包围第二象限平面的直线，注意特判。

最后，祝大家早日卡过此题。

```cpp
#include<bits/stdc++.h>
using namespace std;

#define int long long
#define double long double
#define MAXN 400005
#define eps 1e-18
#define eps2 1e-18
#define INF 1e17

struct vec2{
	double x,y;
	vec2( double a = 0 , double b = 0 ): x(a),y(b){}
	inline vec2 operator +( vec2 B ){ return vec2( x + B.x , y + B.y ); }
	inline vec2 operator -( vec2 B ){ return vec2( x - B.x , y - B.y ); }
	inline vec2 operator *( double k ){ return vec2( x * k , y * k ); }
};

struct segment{
	vec2 s,t,v;
	double ang;
	segment(){}
	segment( vec2 S , vec2 T ){ s = S,t = T,v = T - S,ang = atan2( v.y , v.x ); }
};

struct trap{
	segment s;
	int id;
	trap(){}
	trap( segment S , int Id ): s(S),id(Id){}
}Q[MAXN];

inline double Cross( vec2 A , vec2 B ){ return A.x * B.y - A.y * B.x; }
inline bool Right( vec2 P , segment S ){ return Cross( P - S.s , S.v ) > eps; }
inline vec2 interp( segment A , segment B ){
	vec2 u = A.s - B.s; double t = Cross( B.v , u ) / Cross( A.v , B.v );
	return A.s + A.v * t;
}
inline bool cmp( segment A , segment B ){ return fabs( A.ang - B.ang ) < eps ? Right( B.s , A ) : A.ang < B.ang; }
inline bool cmptrap( trap A , trap B ){ return cmp( A.s , B.s ); }

inline bool Halfplane( vector<trap> Sv , int mid ){
	int f = 1,r = 0,len = Sv.size();
	for( int i = 0 ; i < len ; i ++ ){
		if( Sv[i].id > mid ) continue;
		while( f < r && Right( interp( Q[r].s , Q[r - 1].s ) , Sv[i].s ) ) r --;
		while( f < r && Right( interp( Q[f].s , Q[f + 1].s ) , Sv[i].s ) ) f ++;
		if( fabs( Sv[i].s.ang - Q[r].s.ang ) > eps ) Q[++r] = Sv[i];
	}
	while( f < r && Right( interp( Q[r].s , Q[r - 1].s ) , Q[f].s ) ) r --;
	return r - f + 1 >= 3;
}

int n;

signed main(){
	scanf("%lld",&n);
	vector<trap> T;
	for( int i = 1 ; i <= n ; i ++ ){
		int x,y_1,y_2; scanf("%lld%lld%lld",&x,&y_1,&y_2);
		double a = x,b = y_1,c = y_2;
		T.emplace_back( trap( segment( vec2( 0 , 1.0 * b / a ) , vec2( 1 , 1.0 * b / a - a ) ) , i ) );
		T.emplace_back( trap( segment( vec2( 1 , 1.0 * c / a - a ) , vec2( 0 , 1.0 * c / a ) ) , i ) );
	}
	T.emplace_back( trap( segment( vec2( -eps2 , eps2 ) , vec2( -eps2 , INF ) ) , 0 ) );
	T.emplace_back( trap( segment( vec2( -eps2 , INF ) , vec2( -INF , INF ) ) , 0 ) );
	T.emplace_back( trap( segment( vec2( -INF , INF ) , vec2( -INF , eps2 ) ) , 0 ) );
	T.emplace_back( trap( segment( vec2( -INF , eps2 ) , vec2( -eps2 , eps2 ) ) , 0 ) );
	sort( T.begin() , T.end() , cmptrap );
	int l = 1,r = n,Ans = 0;
	while( l <= r ){
		int mid = ( l + r ) >> 1;
		if( Halfplane( T , mid ) ) Ans = mid,l = mid + 1;
		else r = mid - 1;
	}
	printf("%lld\n",Ans);
	return 0;
}
```
