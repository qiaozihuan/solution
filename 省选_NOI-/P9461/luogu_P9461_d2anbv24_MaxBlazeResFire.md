先膜拜一发 DX ~~，几个月前在一起训练的时候还经常偷偷看他打音游~~。

一个区间的最小众数如果不是 $1$，那么一定是其区间左端点上的数。考虑反证法，假设 $[l,r]$ 的区间最小众数 $a_i(i\neq l)\neq 1$，考察数 $a_{i-1}<a_i$.

$a_i$ 每出现一次，$a_{i-1}$ 必然在其前面出现一次，则其出现次数不小于 $a_i$，矛盾。

对于数 $x>1$，设 $[L,R]$ 是某个满足 $a[L,R]\geq x$ 的极长区间（即 $a_{L-1}<x,a_{R+1}>x,\forall i\in[L,R],a_i\geq x$），那么合法的以 $x$ 为最小众数的区间必然被 $[l_L,r_R]$ 完全包含。因为容易发现，假设包含这个范围外的某个数 $t$，必然有 $t$ 的出现次数不少于 $x$.

记 $s_i$ 为 $a_i$ 的前缀和，$S_i$ 为 $s_i$ 的前缀和。

对于数 $x$ 考察某极长段 $a[L,R]$，该范围内以 $x$ 作为最小众数的 **区间个数** 为：

$\displaystyle \displaystyle\sum_{i=L}^R(s_R-s_{i-1})-(x-1)\times(R-i+1)$.

即枚举作为左端点的 $x$ 出现在哪一段。

该式也即 $\displaystyle s_R\times(R-L+1)-(S_{R-1}-S_{L-2})-(x-1)\times\frac{(R-L+1)(R-L+2)}{2}$.

考虑倒序扫描值域，**暴力动态维护所有极长段。** 扫到一个数 $x$ 时，加入所有 $x$ 所在位置 $p$ 组成的小区间 $[p,p]$，并每次暴力合并能合并的段。比如之前存在一个极长段 $[l_0,p-1]$ 与 $[p+1,r_0]$，加入 $[p,p]$ 后就只剩下了 $[l_0,r_0]$ 这一段。

暴力维护所有极长段的 $\displaystyle A=s_R\times(R-L+1)-(S_{R-1}-S_{L-2})$ 之和。

暴力维护所有极长段的 $\displaystyle B=\frac{(R-L+1)(R-L+2)}{2}$ 之和。

那么对于数 $x$，其作为最小众数出现的 **区间个数** 就是 $A-(x-1)\times B$，其 **对答案的贡献** 就是 $x\times(A-(x-1)\times B)$.

然而以 $1$ 为最小众数的区间比较特殊，无法用上述方法处理。于是我们考虑其个数就是 $\displaystyle \frac{s_n(s_n+1)}{2}$ 减去所有之前的数的 **区间个数之和**。

如果你用 $\rm set$ 维护所有区间，就会得到 $90$ 分的好成绩（[set 暴力维护](https://www.luogu.com.cn/record/115774876)）。

我们考虑所有极长段两两无交，于是直接用区间端点代表区间。对于左右端点，写两个数组和两个存在性判定数组即可。

复杂度 $O(n)$.

```cpp
#include<bits/stdc++.h>
using namespace std;

#define int long long
#define MAXN 1000005
#define mod 998244353
#define inv2 499122177

inline int read(){
	int x = 0; char ch = getchar();
	while( ch < '0' || ch > '9' ) ch = getchar();
	while( ch >= '0' && ch <= '9' ) x = ( x << 3 ) + ( x << 1 ) + ch - 48,ch = getchar();
	return x;
}

inline int reduce( int x ){ return x += ( x >> 31 & mod ); }

int n,maxw,a[MAXN] = {0},s[MAXN] = {0},S[MAXN] = {0};
int exil[MAXN] = {0},exir[MAXN] = {0};
vector<int> pos[MAXN];

pair<int,int> Ml[MAXN],Mr[MAXN];

int Ssr = 0,Lent = 0,Intercount = 0,Ans = 0;

inline int val( const pair<int,int> &p ){
	int l = p.first,r = p.second;
	return ( s[r] * ( r - l + 1 ) % mod - S[r - 1] + ( ( l >= 2 ) ? S[l - 2] : 0 ) + mod ) % mod;
}

inline int len( const pair<int,int> &p ){
	int l = p.first,r = p.second;
	return ( r - l + 1 ) * ( r - l + 2 ) % mod * inv2 % mod;
}

inline void insert( int p ){
	pair<int,int> itl,itr;
	if( exir[p - 1] ) itl = Mr[p - 1];
	if( exil[p + 1] ) itr = Ml[p + 1];
	int L,R;
	if( exir[p - 1] && exil[p + 1] ){
		Ssr = reduce( Ssr - val( itl ) ),Ssr = reduce( Ssr - val( itr ) );
		Lent = reduce( Lent - len( itl ) ),Lent = reduce( Lent - len( itr ) );
		L = itl.first,R = itr.second;
		exir[p - 1] = exil[p + 1] = 0;
	}
	else if( exir[p - 1] ){
		Ssr = reduce( Ssr - val( itl ) ),Lent = reduce( Lent - len( itl ) );
		L = itl.first,R = p;
		exir[p - 1] = 0;
	}
	else if( exil[p + 1] ){
		Ssr = reduce( Ssr - val( itr ) ),Lent = reduce( Lent - len( itr ) );
		L = p,R = itr.second;
		exil[p + 1] = 0;
	}
	else L = R = p;
	pair<int,int> it = Ml[L] = Mr[R] = make_pair( L , R );
	Ssr = reduce( Ssr + val( it ) - mod ),Lent = reduce( Lent + len( it ) - mod );
	exil[L] = exir[R] = 1;
}

signed main(){
	n = read();
	for( int i = 1 ; i <= n ; i ++ ) a[i] = read(),pos[a[i]].emplace_back( i ),maxw = max( maxw , a[i] );
	for( int i = 1 ; i <= n ; i ++ ) s[i] = reduce( s[i - 1] + a[i] - mod );
	for( int i = 1 ; i <= n ; i ++ ) S[i] = reduce( S[i - 1] + s[i] - mod );
	for( int i = maxw ; i > 1 ; i -- ){
		for( int p : pos[i] ) insert( p );
		int tmp = reduce( Ssr - ( i - 1 ) * Lent % mod );
		Intercount = reduce( Intercount + tmp - mod );
		Ans = reduce( Ans + tmp * i % mod - mod );
	}
	Ans = ( Ans + ( s[n] * ( s[n] + 1 ) % mod * inv2 % mod - Intercount + mod ) % mod ) % mod;
	printf("%lld\n",Ans);
	return 0;
}
```
