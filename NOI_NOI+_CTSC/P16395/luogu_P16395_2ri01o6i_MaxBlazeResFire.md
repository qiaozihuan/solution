为啥要莫队呢？

你注意到 [这个题](https://www.luogu.com.cn/problem/CF2149G) 和 [这个题](https://www.luogu.com.cn/problem/CF840D) 都给出了查询区间出现至少 $\displaystyle\frac{|S|}{k}$ 次具体元素的方法：直接在主席树上爆搜，一个区间的总点数大于这个值就进，每层至多走 $k$ 个节点，复杂度 $O(k\log n)$。

这个题只不过就是再套一个经典的拆四棵祖先前缀主席树 $(u,v,{\rm LCA}(u,v),f_{{\rm LCA}(u,v)})$ 罢了。复杂度 $O((n+\sum k)\log n)$。

十分板子，代码 10 分钟就可以写完。

```cpp
#include<bits/stdc++.h>
using namespace std;

#define MAXN 100005
#define LOGN 30

int n,q,a[MAXN],rt[MAXN],Fa[18][MAXN];
vector<int> E[MAXN];

int nodecnt,cnt[MAXN * LOGN],lc[MAXN * LOGN],rc[MAXN * LOGN],dep[MAXN];

void modify( int &t , int pre , int l , int r , int x , int k ){
	t = ++nodecnt,cnt[t] = cnt[pre] + k,lc[t] = lc[pre],rc[t] = rc[pre];
	if( l == r ) return;
	int mid = ( l + r ) >> 1;
	if( x <= mid ) modify( lc[t] , lc[pre] , l , mid , x , k );
	else modify( rc[t] , rc[pre] , mid + 1 , r , x , k );
}

vector<int> ans;
void query( int a , int b , int c , int d , int l , int r , int aim ){
	if( l == r ){
		if( cnt[a] + cnt[b] - cnt[c] - cnt[d] >= aim ) ans.emplace_back( l );
		return;
	}
	int mid = ( l + r ) >> 1;
	if( cnt[lc[a]] + cnt[lc[b]] - cnt[lc[c]] - cnt[lc[d]] >= aim )
		query( lc[a] , lc[b] , lc[c] , lc[d] , l , mid , aim );
	if( cnt[rc[a]] + cnt[rc[b]] - cnt[rc[c]] - cnt[rc[d]] >= aim )
		query( rc[a] , rc[b] , rc[c] , rc[d] , mid + 1 , r , aim );
}

void dfs( int x , int fa ){
	modify( rt[x] , rt[fa] , 1 , n , a[x] , 1 );
	dep[x] = dep[fa] + 1;
	for( int v : E[x] ){
		if( v == fa ) continue;
		dfs( v , x ),Fa[0][v] = x;
	}
}

inline int Lca( int u , int v ){
	if( dep[u] != dep[v] ){
		if( dep[u] < dep[v] ) swap( u , v );
		for( int i = 17 ; i >= 0 ; i -- )
			if( dep[Fa[i][u]] >= dep[v] ) u = Fa[i][u];
	}
	if( u == v ) return u;
	for( int i = 17 ; i >= 0 ; i -- )
		if( Fa[i][u] != Fa[i][v] ) u = Fa[i][u],v = Fa[i][v];
	return Fa[0][u];
}

inline void solve(){
	scanf("%d%d",&n,&q);
	for( int i = 1 ; i <= n ; i ++ ) scanf("%d",&a[i]);
	for( int i = 1 ; i < n ; i ++ ){
		int u,v; scanf("%d%d",&u,&v);
		E[u].emplace_back( v ),E[v].emplace_back( u );
	}
	dfs( 1 , 0 );
	for( int j = 1 ; j < 18 ; j ++ )
		for( int i = 1 ; i <= n ; i ++ ) Fa[j][i] = Fa[j - 1][Fa[j - 1][i]];
	for( int i = 1 ; i <= q ; i ++ ){
		int x,y,k; scanf("%d%d%d",&x,&y,&k);
		int X = Lca( x , y ),S = dep[x] + dep[y] - 2 * dep[X] + 1;
		S = S / k + 1;
		ans.clear();
		query( rt[x] , rt[y] , rt[X] , rt[Fa[0][X]] , 1 , n , S );
		if( !(int)ans.size() ) puts("-1");
		else{ for( int ele : ans ) printf("%d ",ele); puts(""); }
	}
	for( int i = 1 ; i <= n ; i ++ ){
		rt[i] = dep[i] = a[i] = 0;
		for( int j = 0 ; j < 18 ; j ++ ) Fa[j][i] = 0;
		E[i].clear();
	}
	for( int i = 1 ; i <= nodecnt ; i ++ ) lc[i] = rc[i] = cnt[i] = 0;
	nodecnt = 0;
}

signed main(){
	int t; scanf("%d",&t);
	while( t -- ) solve();
	return 0;
}
```
