对于题意，我们可以这样转化：维护一个变量 $F$，初始为 $0$。每走到一个白色节点，$F\leftarrow \max(-2,F-1)$；每走到一个黑色节点，$F\leftarrow \min(2,F+1)$。在 $F>0$ 时做减法或在 $F<0$ 时做加法可以使答案增加 $1$。

用上面的做法就可以 $O(nq)$ 拿到 $40$ 分了。

---

系统性地，我们重新记录空篮子为 0，装有一条 / 两条黑鱼为 1 / 2，装有一条 / 两条白鱼为 3 / 4。

对于树上单点修改与路径查询，想到树链剖分。

先跑树链剖分得到树的 $\rm dfs$ 序，然后对于线段树的每个区间，它代表了一段 **有序的** 黑白点序列；考虑到过程中的 $F$ 有且仅有 $5$ 种状态，于是我们可以在线段树上的每个区间维护这些信息：

$sum_j$：该变量表示，**当在来到该区间序列前篮子的状态为 $j$ 时，该区间对答案的贡献。**

$suf_j$：该变量表示，**当在来到该区间序列前篮子的状态为 $j$ 时，该区间走完后篮子中的状态。**

对于每个节点，有 $j\in[0,4]$。

那么当区间 $A$ 与区间 $B$ **顺次** 拼接在一起时，可以用以下方式合并出区间 $C$：

```
for i = 0 to 4:
	C.sum[i] = A.sum[i] + B.sum[A.suf[i]]
	C.suf[i] = B.suf[A.suf[i]]

```

也即，让 `A.suf[i]` 代表前一区间的结果作为后一区间的参数即可成功维护信息。我们发现，这样的维护是具有结合律的。

序列中只有一个点时的情况是平凡的。

于是单点修改就可以秒杀了。

那么路径查询呢？注意我们维护的是 $\rm dfs$ 序上递增的点序列，但路径中有一半是递减的。于是我们考虑多开一倍空间，按照 $\rm dfs$ 序的反序维护另一段递减的点序列。查询的时候，将这两段的贡献拼接在一起就行了。

最终复杂度 $O(q\log^2n)$。

```cpp
#include<bits/stdc++.h>
using namespace std;

#define int long long
#define MAXN 100005

//树链剖分线段树，对一个节点维护 sum[i],suf[i] 当该区间获得了 i 标记的前缀，答案是什么以及最后留下了什么
//i = 0 无前缀 i = 1 一个黑色节点 i = 2 两个黑色节点 i = 3 一个白色节点 i = 4 两个白色节点

int n,q,siz[MAXN],son[MAXN],dep[MAXN],top[MAXN],f[MAXN],F[MAXN][17],c[MAXN];
int dfn[MAXN],pos[MAXN],idx = 0;
vector<int> E[MAXN];

struct node{
	int sum[5],suf[5];
	node(){}
	inline node operator *( node B ){
		node C;
		for( int i = 0 ; i < 5 ; i ++ ){
			C.sum[i] = sum[i] + B.sum[suf[i]];
			C.suf[i] = B.suf[suf[i]];
		}
		return C;
	}
}T[MAXN << 2],revT[MAXN << 2],C0,C1;

void build( int index , int l , int r ){
	if( l == r ){
		if( c[pos[l]] ) T[index] = revT[index] = C1; else T[index] = revT[index] = C0;
		return;
	}
	int mid = ( l + r ) >> 1;
	build( index * 2 , l , mid ),build( index * 2 + 1 , mid + 1 , r );
	T[index] = T[index * 2] * T[index * 2 + 1];
	revT[index] = revT[index * 2 + 1] * revT[index * 2];
}

void dfs1( int x , int fa ){
	siz[x] = 1,son[x] = 0,dep[x] = dep[fa] + 1,f[x] = fa;
	for( int v : E[x] ){
		if( v == fa ) continue;
		dfs1( v , x ); siz[x] += siz[v]; if( siz[v] > siz[son[x]] ) son[x] = v;
	}
}

void dfs2( int x ){
	dfn[x] = ++idx,pos[idx] = x;
	if( !top[x] ) top[x] = x;
	if( son[x] ) top[son[x]] = top[x],dfs2( son[x] );
	for( int v : E[x] ){
		if( v == son[x] || v == f[x] ) continue;
		dfs2( v );
	}
}

void modify( int index , int l , int r , int x , int k ){
	if( l == r ){ if( k ) T[index] = revT[index] = C1; else T[index] = revT[index] = C0; return; }
	int mid = ( l + r ) >> 1;
	if( x <= mid ) modify( index * 2 , l , mid , x , k );
	else modify( index * 2 + 1 , mid + 1 , r , x , k );
	T[index] = T[index * 2] * T[index * 2 + 1];
	revT[index] = revT[index * 2 + 1] * revT[index * 2];
}

node query( int index , int l , int r , int Ql , int Qr ){
	if( Ql <= l && r <= Qr ) return T[index];
	int mid = ( l + r ) >> 1;
	if( Qr <= mid ) return query( index * 2 , l , mid , Ql , Qr );
	if( Ql > mid ) return query( index * 2 + 1 , mid + 1 , r , Ql , Qr );
	return query( index * 2 , l , mid , Ql , Qr ) * query( index * 2 + 1 , mid + 1 , r , Ql , Qr );
}

node reversequery( int index , int l , int r , int Ql , int Qr ){
	if( Ql <= l && r <= Qr ) return revT[index];
	int mid = ( l + r ) >> 1;
	if( Qr <= mid ) return reversequery( index * 2 , l , mid , Ql , Qr );
	if( Ql > mid ) return reversequery( index * 2 + 1 , mid + 1 , r , Ql , Qr );
	return reversequery( index * 2 + 1 , mid + 1 , r , Ql , Qr ) * reversequery( index * 2 , l , mid , Ql , Qr );
}

inline int lca( int u , int v ){
	while( top[u] != top[v] ){
		if( dep[top[u]] < dep[top[v]] ) swap( u , v );
		u = f[top[u]];
	}
	return dep[u] < dep[v] ? u : v;
}

inline int getnear( int w , int u ){
	for( int i = 16 ; ~i ; i -- )
		if( dep[F[u][i]] <= dep[w] ) continue;
		else u = F[u][i];
	if( u == w ) return 0;
	return u;
}

inline int Query( int u , int v ){
	int Lca = lca( u , v ),Uw = getnear( Lca , v );
	vector< pair<int,int> > Qs,Qd;
	while( top[u] != top[Lca] ){
		Qs.emplace_back( make_pair( -dfn[top[u]] , -dfn[u] ) );
		u = f[top[u]];
	}
	Qs.emplace_back( make_pair( -dfn[Lca] , -dfn[u] ) );
	if( Uw ){
		while( top[v] != top[Uw] ){
			Qd.emplace_back( make_pair( dfn[top[v]] , dfn[v] ) );
			v = f[top[v]];
		}
		Qd.emplace_back( make_pair( dfn[Uw] , dfn[v] ) );
	}
	reverse( Qd.begin() , Qd.end() );
	for( pair<int,int> ele : Qd ) Qs.emplace_back( ele );
	node Ans;
	if( Qs[0].first < 0 ) Ans = reversequery( 1 , 1 , n , -Qs[0].first , -Qs[0].second );
	else Ans = query( 1 , 1 , n , Qs[0].first , Qs[0].second );
	int rlen = (int)Qs.size();
	for( int j = 1 ; j < rlen ; j ++ ){
		if( Qs[j].first < 0 )
			Ans = Ans * reversequery( 1 , 1 , n , -Qs[j].first , -Qs[j].second );
		else Ans = Ans * query( 1 , 1 , n , Qs[j].first , Qs[j].second );;
	}
	return Ans.sum[0];
}

inline void init(){
	C1.sum[0] = 0,C1.suf[0] = 1;
	C1.sum[1] = 0,C1.suf[1] = 2;
	C1.sum[2] = 0,C1.suf[2] = 2;
	C1.sum[3] = 1,C1.suf[3] = 0;
	C1.sum[4] = 1,C1.suf[4] = 3;
	C0.sum[0] = 0,C0.suf[0] = 3;
	C0.sum[1] = 1,C0.suf[1] = 0;
	C0.sum[2] = 1,C0.suf[2] = 1;
	C0.sum[3] = 0,C0.suf[3] = 4;
	C0.sum[4] = 0,C0.suf[4] = 4;
}

signed main(){
	init();
	scanf("%lld%lld",&n,&q);
	for( int i = 1 ; i <= n ; i ++ ) scanf("%lld",&c[i]);
	for( int i = 1 ; i < n ; i ++ ){
		int u,v; scanf("%lld%lld",&u,&v);
		E[u].emplace_back( v ),E[v].emplace_back( u );	
	} dfs1( 1 , 0 ),dfs2( 1 ),build( 1 , 1 , n );
	for( int i = 1 ; i <= n ; i ++ ) F[i][0] = f[i];
	for( int j = 1 ; j <= 16 ; j ++ )
		for( int i = 1 ; i <= n ; i ++ ) F[i][j] = F[F[i][j - 1]][j - 1];
	for( int i = 1 ; i <= q ; i ++ ){
		int opt; scanf("%lld",&opt);
		if( opt == 1 ){
			int u; scanf("%lld",&u);
			c[u] ^= 1,modify( 1 , 1 , n , dfn[u] , c[u] );
		}
		else if( opt == 2 ){
			int u,v; scanf("%lld%lld",&u,&v);
			printf("%lld\n",Query( u , v ));
		}
	}
	return 0;
}
```
