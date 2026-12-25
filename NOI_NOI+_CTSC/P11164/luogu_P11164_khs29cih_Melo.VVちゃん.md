首先考虑如何判断无解，无解情况肉眼可以看出来 $2$ 种：

- $p_{L_i}\cdots p_{R_i}$ 中已经出现了长度不小于 $3$ 的递减子序列。
- $p_{L_i}\cdots p_{R_i}$ 中有长度为 $2$ 的递减子序列，设值最大的递减子序列末尾是 $v$，如果还没有被填的数中的最小值小于 $v$，无解。

直接使用单调栈求出每个数左右第一个大于、小于他的数是位置，然后两种情况分别对 $R_i$ 和每个数的位置做扫描线，线段树判断即可。

接下来考虑一个弱化问题，即求 $1\sim n$ 的所有排列中，最长递减子序列长度不超过 $2$ 的排列数量。

按照横坐标为位置，纵坐标为值把整个排列刻画到坐标系上，发现整个坐标系呈峰谷交错状物。

进一步发现，当 $[1,i-1]$ 已经加入，要加入 $i$ 时，他只能加到最后一个谷的开头及后面才合法。

于是我们设 $dp_{i,j}$ 表示加入了 $[1,i]$ 中的数，最前面一个能放更大的数的合法位置是 $j$ 的方案数，不难发现 $dp_{i,j}$ 会对 $dp_{i+1,k},k\in[j,i+1]$ 产生贡献，最终答案是 $dp_{n+1,n+1}$，边界情况是 $dp_{1,1}=1$，显然格路计数转化为从 $(1,1)$ 走到 $(n+1,n+1)$ 且不触碰到 $y=x+1$ 的方案数。

我们找一找原问题和弱化问题的关联（默认此时已经判断过无解），发现，原问题多了限制，我们设 $mx=\max(p_{L_i}\cdots p_{R_i}),len=R_i-L_i+1$，发现还没填的所有小于 $mx$ 的数只能升序放，那么所有小于等于 $mx$ 的数的排列方式已经固定，且他们排列好之后最前面的能放更大的数的合法位置是 $len+1$（因为 $[1,len]$ 位置的这些数必须固定）。

即边界条件变成了 $dp_{mx,len+1}=1$，原问题变为从 $(mx,len+1)$ 走到 $(n+1,n+1)$ 的方案数，且不触碰 $y=x+1$，反射容斥之后有答案为 ${2n-mx-len\choose n-mx}-{2n-mx-len\choose n-mx-1}$。

$\mathcal{O}(n\log n)$，瓶颈在于判断无解。

下面是代码。

```cpp
#include "bits/stdc++.h"
#define f(i ,m ,n ,x) for (int i = (m) ; i <= (n) ; i += (x))
#define f_(i ,m ,n ,x) for (int i = (m) ; i >= (n) ; i -= (x))

template < typename T > inline void read ( T &x ) {
	x = 0 ;
	bool flag (0) ; char ch = getchar () ;
	while (! isdigit (ch)) {
		flag = ch == '-' ;
		ch = getchar () ;
	} while (isdigit (ch)) {
		x = (x << 1) + (x << 3) + (ch ^ 48) ;
		ch = getchar () ;
	} flag ? x = - x : 0 ;
} template < typename T ,typename ...Args >
inline void read ( T &x ,Args &...tmp ) {
	read (x) ,read (tmp...) ;
}

const int N = 3e5 + 25 ,mod = 1e9 + 7 ;
int n ,m ,fac[N << 1] ,ifac[N << 1] ,p[N] ,ans[N] ,stk[N] ,stop ,lft[N] ,rt[N] ,minl[N] ,minr[N] ,st[N][20] ,lg[N] ;
struct query { int l ,r ,id ;} q[N] ; struct number { int l ,r ,pos ,val ;} num[N] ;

namespace Sgt {
	#define ls ((cur) << 1)
	#define rs ((cur) << 1 | 1)
	#define mid ((l) + (r) >> 1)
	
	int ans[N << 2] ;
	
	auto pushup = [] (int cur) 
	-> void { return ans[cur] = std :: max (ans[ls] ,ans[rs]) ,void () ;} ;
	
	inline void init (int cur ,int l ,int r) {
		ans[cur] = 0 ;
		if (l == r) return ;
		init (ls ,l ,mid) ,init (rs ,mid + 1 ,r) ;
	}
	
	inline void modify (int cur ,int l ,int r ,int pos ,int x) {
		if (pos == 0) return ;
		if (l == r) return ans[cur] = x ,void () ;
		if (pos <= mid) modify (ls ,l ,mid ,pos ,x) ;
		else modify (rs ,mid + 1 ,r ,pos ,x) ;
		return pushup (cur) ,void () ;
	}
	
	inline int query (int cur ,int l ,int r ,int nowl ,int nowr) {
		if (nowl <= l && nowr >= r) return ans[cur] ;
		int res = INT_MIN ;
		if (nowl <= mid) 
			res = std :: max (res ,query (ls ,l ,mid ,nowl ,nowr)) ;
		if (nowr > mid)
			res = std :: max (res ,query (rs ,mid + 1 ,r ,nowl ,nowr)) ;
		return res ;
	}
}

int main (void) {
	read (n) ; f (i ,1 ,n ,1) read (p[i]) ,st[i][0] = p[i] ;
	minl[0] = minr[n + 1] = INT_MAX ;
	f (i ,1 ,n ,1) minl[i] = std :: min (minl[i - 1] ,p[i]) ;
	f_ (i ,n ,1 ,1) minr[i] = std :: min (minr[i + 1] ,p[i]) ;
	f (i ,2 ,n ,1) lg[i] = lg[i >> 1] + 1 ;
	f (j ,1 ,lg[n] ,1) f (i ,1 ,n - (1 << j) + 1 ,1)
		st[i][j] = std :: max (st[i][j - 1] ,st[i + (1 << j - 1)][j - 1]) ;
	
	f (i ,1 ,n ,1) {
		while (stop && p[stk[stop]] < p[i]) stop-- ;
		lft[i] = stk[stop] ,stk[++stop] = i ;
	} stop = 0 ; f_ (i ,n ,1 ,1) {
		while (stop && p[stk[stop]] > p[i]) stop-- ;
		rt[i] = stk[stop] ,stk[++stop] = i ;
		((rt[i] == 0) && (rt[i] = n + 1)) ;
	} f (i ,1 ,n ,1) num[i] = {lft[i] ,rt[i] ,i ,p[i]} ;
	std :: sort (num + 1 ,num + n + 1 ,[] (number x ,number y)
	-> bool { return x.r < y.r ;}) ;
	
	fac[0] = ifac[0] = 1 ; f (i ,1 ,n << 1 ,1) 
		fac[i] = 1ll * fac[i - 1] * i % mod ;
	ifac[n << 1] = [] (int bs ,int p) -> int {
		int ans = 1 ;
		for (; p ; p >>= 1 ,bs = 1ll * bs * bs % mod)
			((p & 1) && (ans = 1ll * ans * bs % mod)) ;
		return ans ;
	} (fac[n << 1] ,mod - 2) ;
	f_ (i ,(n << 1) - 1 ,1 ,1) ifac[i] = 1ll * ifac[i + 1] * (i + 1) % mod ;
	
	read (m) ; f (i ,1 ,m ,1) {	int l ,r ; read (l ,r) ; q[i] = {l ,r ,i} ;}
	std :: sort (q + 1 ,q + m + 1 ,[] (query x ,query y) 
	-> bool { return x.r < y.r ;}) ;
	memset (ans ,-1 ,sizeof ans) ;
	
	int j = 1 ; f (i ,1 ,m ,1) {
		while (j <= n && num[j].r <= q[i].r) { Sgt :: modify (1 ,1 ,n ,num[j].l ,1) ; j++ ;}
		if (Sgt :: query (1 ,1 ,n ,q[i].l ,q[i].r)) ans[q[i].id] = 0 ;
	} std :: sort (num + 1 ,num + n + 1 ,[] (number x ,number y)
	-> bool { return x.pos < y.pos ;}) ;
	Sgt :: init (1 ,1 ,n) ; j = 1 ; f (i ,1 ,m ,1) {
		while (j <= n && num[j].pos <= q[i].r) { Sgt :: modify (1 ,1 ,n ,num[j].l ,num[j].val) ; j++ ;}
		if (Sgt :: query (1 ,1 ,n ,q[i].l ,q[i].r) > 
		std :: min (minl[q[i].l - 1] ,minr[q[i].r + 1])) ans[q[i].id] = 0 ;
	}
	
	auto c = [] (int n ,int m) -> int { 
		if (n < m) return 0 ;
		if (m == 0 || n == m) return 1 ;
		return 1ll * fac[n] * ifac[m] % mod * ifac[n - m] % mod ;
	} ;
	
	f (i ,1 ,m ,1) {
		if (~ ans[q[i].id]) continue ;
		int lg = ::lg[q[i].r - q[i].l + 1] ;
		int max = std :: max (st[q[i].l][lg] ,st[q[i].r - (1 << lg) + 1][lg]) ,len = q[i].r - q[i].l + 1 ;
		int dn = (n << 1) - max - len ;
		ans[q[i].id] = (c (dn ,n - max) - c (dn ,n - max - 1) + mod) % mod ;
	} f (i ,1 ,m ,1) std :: cout << ans[i] << '\n' ;
	return 0 ;
}
```
