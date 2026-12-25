显然，将 $a$ 在数轴上排列开，答案是两两距离和减去最大的重排后邻项距离和。

所有相关值离线下来后离散化，开两棵树状数组容易维护两两距离和，直接考察拿走一个元素或者添加一个元素，对答案的改变量只与值域前后缀上的个数或总和有关。

至于最大的重排后邻向距离和，稍微画画图或者根据 CF2122C，CF2121G 以及各种类似的题目可以知道这个东西显然有个上界是较大的 $\displaystyle\lfloor\frac{n}{2}\rfloor$ 项和减去较小的 $\displaystyle\lfloor\frac{n}{2}\rfloor$ 项和，再减去修正项。如果 $n$ 是偶数，就是中间两个数的距离；如果 $n$ 是奇数，就是中间三个数形成两段缝隙的较小者。

值域线段树上二分容易维护查询 rk 前后缀和，单点修改，单点查询所有功能。

$O((n+m)\log n)$。

```cpp
#include<bits/stdc++.h>
using namespace std;

#define int long long
#define MAXN 500005
#define mod 998244353

int n,q,a[MAXN],id[MAXN],delt[MAXN],xss[MAXN],A[MAXN],cnt;
int vcnt[MAXN << 2],sum[MAXN << 2];

int tr1[MAXN],tr2[MAXN];

inline void Add( int *tr , int x , int k ){ for( ; x <= cnt ; x += x & -x ) tr[x] += k; }
inline int Sum( int *tr , int x ){ int ret = 0; for( ; x ; x -= x & -x ) ret += tr[x]; return ret; }

void modify( int t , int l , int r , int x , int k ){
	if( l == r ){ vcnt[t] += k,sum[t] = vcnt[t] * xss[l]; return; }
	int mid = ( l + r ) >> 1;
	if( x <= mid ) modify( t << 1 , l , mid , x , k );
	else modify( t << 1 | 1 , mid + 1 , r , x , k );
	vcnt[t] = vcnt[t << 1] + vcnt[t << 1 | 1];
	sum[t] = sum[t << 1] + sum[t << 1 | 1];
}

int queryMax( int t , int l , int r , int rem ){
	if( l == r ) return rem * xss[l];
	int mid = ( l + r ) >> 1;
	if( rem <= vcnt[t << 1 | 1] ) return queryMax( t << 1 | 1 , mid + 1 , r , rem );
	else return sum[t << 1 | 1] + queryMax( t << 1 , l , mid , rem - vcnt[t << 1 | 1] );
}

int queryMin( int t , int l , int r , int rem ){
	if( l == r ) return rem * xss[l];
	int mid = ( l + r ) >> 1;
	if( rem <= vcnt[t << 1] ) return queryMin( t << 1 , l , mid , rem );
	else return sum[t << 1] + queryMin( t << 1 | 1 , mid + 1 , r , rem - vcnt[t << 1] );
}

int qsingle( int t , int l , int r , int rk ){
	if( l == r ) return xss[l];
	int mid = ( l + r ) >> 1;
	if( rk <= vcnt[t << 1] ) return qsingle( t << 1 , l , mid , rk );
	return qsingle( t << 1 | 1 , mid + 1 , r , rk - vcnt[t << 1] );
}

void clear( int t , int l , int r ){
	vcnt[t] = sum[t] = 0;
	if( l == r ) return;
	int mid = ( l + r ) >> 1;
	clear( t << 1 , l , mid ),clear( t << 1 | 1 , mid + 1 , r );
}

inline void solve(){
	scanf("%lld%lld",&n,&q);
	for( int i = 1 ; i <= n ; i ++ ) scanf("%lld",&a[i]),xss[++cnt] = a[i],A[i] = a[i];
	for( int i = 1 ; i <= q ; i ++ ){
		scanf("%lld%lld",&id[i],&delt[i]);
		a[id[i]] += delt[i]; xss[++cnt] = a[id[i]];
	}
	for( int i = 1 ; i <= n ; i ++ ) a[i] = A[i];
	sort( xss + 1 , xss + cnt + 1 );
	cnt = unique( xss + 1 , xss + cnt + 1 ) - ( xss + 1 );
	for( int i = 1 ; i <= n ; i ++ ){
		int v = lower_bound( xss + 1 , xss + cnt + 1 , a[i] ) - xss;
		modify( 1 , 1 , cnt , v , 1 );
		Add( tr2 , v , xss[v] ),Add( tr1 , v , 1 );
	}
	int S = 0;
	for( int i = 1 ; i <= n ; i ++ ){
		int v = lower_bound( xss + 1 , xss + cnt + 1 , a[i] ) - xss;
		S += Sum( tr1 , v - 1 ) * xss[v] - Sum( tr2 , v - 1 );
	}
	for( int i = 1 ; i <= q ; i ++ ){
		int v = lower_bound( xss + 1 , xss + cnt + 1 , a[id[i]] ) - xss;
		S -= Sum( tr1 , v - 1 ) * xss[v] - Sum( tr2 , v - 1 );
		S -= ( Sum( tr2 , cnt ) - Sum( tr2 , v ) ) - ( n - Sum( tr1 , v ) ) * xss[v];
		modify( 1 , 1 , cnt , v , -1 ),Add( tr1 , v , -1 ),Add( tr2 , v , -xss[v] );
		a[id[i]] += delt[i];
		v = lower_bound( xss + 1 , xss + cnt + 1 , a[id[i]] ) - xss;
		modify( 1 , 1 , cnt , v , 1 ),Add( tr1 , v , 1 ),Add( tr2 , v , xss[v] );
		S += Sum( tr1 , v - 1 ) * xss[v] - Sum( tr2 , v - 1 );
		S += ( Sum( tr2 , cnt ) - Sum( tr2 , v ) ) - ( n - Sum( tr1 , v ) ) * xss[v];
		// cerr << S << "\n";
		int ans = S - 2 * ( queryMax( 1 , 1 , cnt , n / 2 ) - queryMin( 1 , 1 , cnt , n / 2 ) );
		// cerr << ans << "\n";
		if( n % 2 ){
			int l = qsingle( 1 , 1 , cnt , n / 2 );
			int m = qsingle( 1 , 1 , cnt , n / 2 + 1 );
			int r = qsingle( 1 , 1 , cnt , n / 2 + 2 );
			ans += min( m - l , r - m );
		}
		else{
			int l = qsingle( 1 , 1 , cnt , n / 2 );
			int m = qsingle( 1 , 1 , cnt , n / 2 + 1 );
			ans += m - l;
		}
		printf("%lld\n",ans);
	}
	for( int i = 1 ; i <= cnt ; i ++ ) tr1[i] = tr2[i] = 0;
	clear( 1 , 1 , cnt );
	S = cnt = 0;
	for( int i = 1 ; i <= n ; i ++ ) a[i] = A[i] = 0;
	for( int i = 1 ; i <= q ; i ++ ) id[i] = delt[i] = 0;
	return;
}

signed main(){
	int t; scanf("%lld",&t);
	while( t -- ) solve();
	return 0;
}
```
