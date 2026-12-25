很板的 $\text{cdq}$ 优化 $\text{dp}$。

首先，我们设 $f_i$ 为选第 $i$ 个英雄为结尾时最长的长度。

显然，如果英雄 $j$ 能放在英雄 $i$ 后面，那么 $f_j = f_i + 1$。

怎么写呢？

- 首先按照 $l$ 排序。

- 然后 $\text{cdq}$ 分治：

  - 首先分治左半边，因为你的的转移从左半边来。
  
  - 然后左半边按 $a$ 排序，右半边按 $s$ 排序。
  
  - 然后计算左半部分对右半部分的贡献。此时需要将 $w$ 存入权值线段树中。
  
  - 然后排序回来，清空权值线段树（直接在线段树上 $\text{dfs}$），最后再分治右半部分。

- 由于 $w$ 要存入线段树，所以 $w$ 要离散化；然而，$w$ 和 $a$ 有偏序关系，$a$ 和 $s$ 同样有。所以要一起离散化。

然后线段树要注意清空，清空边界条件要判，还有偏序条件要看清。

Code：

```cpp
#include<bits/stdc++.h>
using namespace std;

const int N = 1e5 + 5;

int n, tmp[N * 3], dp[N];

struct node{ int l, s, w, a, id; } a[N];
bool cmp( node x, node y ){ return x.l < y.l; }
bool cmp2( node x, node y ){ return x.a == y.a ? x.l < y.l : x.a < y.a; }
bool cmp3( node x, node y ){ return x.s == y.s ? x.l < y.l : x.s < y.s; }

struct tree{ int l, r, max; };
struct st{
	tree t[N << 4];
	void build( int x, int l, int r ){
		t[x].l = l, t[x].r = r;
		if( l == r ) return ;
		int mid = ( l + r ) >> 1;
		build( 2 * x, l, mid ), build( 2 * x + 1, mid + 1, r );
	}
	void add( int x, int pos, int val ){
		if( t[x].l == t[x].r ){ t[x].max = val; return ; }
		int mid = ( t[x].l + t[x].r ) >> 1;
		if( pos <= mid ) add( 2 * x, pos, val ); else add( 2 * x + 1, pos, val );
		t[x].max = max( t[2 * x].max, t[2 * x + 1].max );
	}
	int find( int x, int l, int r ){
		if( t[x].l > r || t[x].r < l ) return 0;
		if( l <= t[x].l && r >= t[x].r ) return t[x].max;
		return max( find( 2 * x, l, r ), find( 2 * x + 1, l, r ) );
	}
	void clear( int x ){
		if( !t[x].max ) return ;
		t[x].max = 0;
		if( t[x].l == t[x].r ) return ;
		clear( 2 * x ), clear( 2 * x + 1 );
	}
} t1;

void cdq( int l, int r ){
	if( l == r ) return ;
	int mid = ( l + r ) >> 1;
	cdq( l, mid );
	sort( a + l, a + mid + 1, cmp2 ), sort( a + mid + 1, a + r + 1, cmp3 );
	int j = l;
	for( int i = mid + 1; i <= r; ++i ){
		while( j <= mid && a[j].a <= a[i].s ) t1.add( 1, a[j].w, dp[a[j].id] ), ++j;
		int ans = t1.find( 1, 1, a[i].a );
		if( ans + 1 > dp[a[i].id] ) dp[a[i].id] = ans + 1;
	}
	t1.clear( 1 );
	sort( a + l, a + mid + 1, cmp ), sort( a + mid + 1, a + r + 1, cmp );
	cdq( mid + 1, r );
}

int main(){
	scanf( "%d", &n );
	t1.build( 1, 1, 3 * n );
	for( int i = 1; i <= n; ++i ){
		scanf( "%d%d%d%d", &a[i].l, &a[i].s, &a[i].w, &a[i].a );
		tmp[3 * i - 2] = a[i].s, tmp[3 * i - 1] = a[i].w, tmp[3 * i] = a[i].a;
		dp[i] = 1, a[i].id = i;
	}
	sort( tmp + 1, tmp + 3 * n + 1 );
	int len = unique( tmp + 1, tmp + 3 * n + 1 ) - tmp - 1;
	for( int i = 1; i <= n; ++i ) a[i].s = lower_bound( tmp + 1, tmp + len + 1, a[i].s ) - tmp, a[i].a = lower_bound( tmp + 1, tmp + len + 1, a[i].a ) - tmp, a[i].w = lower_bound( tmp + 1, tmp + len + 1, a[i].w ) - tmp;
	sort( a + 1, a + n + 1, cmp );
	cdq( 1, n );
	int mxans = 0;
	for( int i = 1; i <= n; ++i ) mxans = max( mxans, dp[i] );
	printf( "%d", mxans );
	return 0;
}
```
