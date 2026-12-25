## 前言：

联考笑传我还是不会超速检测，只能说这题还是很妙的。

## 分析：

首先显然你得离散化，不然 $m$ 的范围直接让你飞起来。

若无特殊说明，下文的位置都建立在离散化后的体系上。

然后离散化之后我们想想这两问分别怎么转移：对于第一问，我们设一个 $f_i$ 表示 $i$ 位置强制选择的答案，转移的话可以枚举一个 $j$，如果 $i$ 和 $j$ 中间没有其他覆盖不到的区间则可以转移，设 $p_i=\max\limits_{b_k\leq i}a_k$，有 $j\ge p_i$。

那么第一问有了这个其实就可以直接线性做了，因为 $[1,p_i]$ 的每一个能转移的点都是等价的，你直接取 $p_i$ 转移就做完第一问了。

那么第二问也很简单，设 $g_i$ 表示第二问的答案，那么我们有 $g_i=L\times\sum\limits_{j=p_i}^{i-1}g_j$，其中 $L$ 表示当前段长度。

```cpp
# include <bits/stdc++.h>
# define int long long 
using namespace std ; 
constexpr int N = 1e6 + 5 , mod = 1e9 + 7 ; 
int T , m , n , cnt , lsh[N] , pos[N] , f[N] , g[N] ;
struct node { int l , r ; } a[N] ; 
int gp ( int x ) { return lower_bound ( lsh + 1 , lsh + cnt + 1 , x ) - lsh ; }
void clr () { for ( int i = 1;i <= cnt;++i ) pos[i] = f[i] = g[i] = 0 ; cnt = 0 ; }
void solve () {
	g[0] = 1 , f[0] = 0 ; 
	cin >> m >> n ; 
	for ( int i = 1;i <= n;++i ) {
		cin >> a[i].l >> a[i].r ; 
		lsh[++cnt] = a[i].l ;
		lsh[++cnt] = a[i].r ; 
	} 
	sort ( lsh + 1 , lsh + cnt + 1 ) ,
	cnt = unique ( lsh + 1 , lsh + cnt + 1 ) - lsh - 1 ; 
	for ( int i = 1;i <= n;++i ) 
	pos[ gp ( a[i].r ) ] = max ( pos[ gp ( a[i].r ) ] , gp ( a[i].l ) ) ; 
	for ( int i = 1;i <= cnt;++i ) pos[i] = max ( pos[i] , pos[i - 1] ) ; 
	for ( int i = 1;i <= cnt;++i ) f[i] = f[pos[i]] + 1 ; // 注意这样会导致多放一个，输出时减掉即可。
	for ( int i = 1;i < cnt;++i ) {
		for ( int j = pos[i];j < i;++j ) {
			if ( f[j] + 1 != f[i] ) continue ; 
			g[i] = ( g[i] % mod + g[j] ) % mod ; 
		}
		g[i] = ( g[i] * ( lsh[i + 1] - lsh[i] ) % mod ) % mod ; // 注意区间长度。
	}
	for ( int j = pos[cnt];j < cnt;++j ) if ( f[j] + 1 == f[cnt] ) g[cnt] = ( g[cnt] % mod + g[j] ) % mod ; 

 	return ( cout << f[cnt] - 1 << " " << g[cnt] << '\n' , clr () )  , void () ; 
} 
signed main () {
	cin >> T ; while ( T-- ) solve () ;
	return 0 ; 
}
```

然后有些同学可能直接啪的一个线段树糊上去优化 $g_i$。确实，这样也可以。但我们可以做到线性。

发现一个惊人的事实：**$f_i$ 单调不降！**，也就是说，你的**转移区间也是单调不降且连续的！**

那么我们可以考虑这样子：每次转移先更新当前转移区间，然后使用前缀和加速计算一段区间的 $g_i$ 之和即可，由于你转移区间在当前点前面，所以前缀和时已经更新完了的。显然，由于区间单调不降，因此这么做是 $\mathcal{O(n)}$ 的。

```cpp
	int L = 0 , R = 0 ; 
	for ( int i = 1;i < cnt;++i ) {
		if ( f[i] != f[i - 1] ) {
			while ( f[L] + 1 < f[i] ) ++ L ;
			while ( f[R] + 1 <= f[i] ) ++ R ; -- R ;
		}
		L = max ( L , pos[i] ) , R = min ( R , i - 1 ) ; 
		g[i] = ( pre[R] % mod - pre[L - 1] % mod + mod ) % mod * ( lsh[i + 1] - lsh[i] ) % mod ;
		pre[i] = ( pre[i - 1] + g[i] ) % mod ; 
	}
	for ( int j = pos[cnt];j < cnt;++j ) if ( f[j] + 1 == f[cnt] ) g[cnt] = ( g[cnt] % mod + g[j] ) % mod ;
```
