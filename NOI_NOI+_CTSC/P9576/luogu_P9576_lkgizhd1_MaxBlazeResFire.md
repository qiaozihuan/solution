**这里是一种极为暴力的使用后缀自动机的码量巨大的做法 ~~（再给我 20 分钟就调出来了啊啊啊啊啊啊啊）~~。**

记串 $s$ 的长度为 $n$，串 $t$ 的长度为 $m$。

首先，如果串 $t$ 能够完好无损地出现在 $s$ 中，对于每一个 $t$，它出现位置两侧的任意一个子区间都可以被第一次选择。故 $t$ 每在 $[p,p+m-1]$ 出现一次，会带来 $\displaystyle\frac{p(p-1)+(n+1-m-p)(n+2-m-p)}{2}$ 的贡献。这里我选择在最后跑一遍 $\rm KMP$ 来统计答案。

否则 $t$ 就被分为了 $[1,p]$ 与 $[p+1,m]$ 两个部分。问题转变为了求有多少对 $l+1<r$（因为不能选择空区间删去），使得 $t[1,p]$ 是 $s[1,l]$ 的后缀且 $t[p+1,m]$ 是 $s[r,n]$ 的前缀。

第一个想法，我们考虑对 $s$ 建立后缀自动机后跑线段树合并。然后我们在 $\rm SAM$ 上扔两个动态代表 $t[1,p]$ 与 $t[p+1,m]$ 的指针，枚举 $p$ 的时候移动它们。前缀串移动一步即可，后缀串判一下 $\rm parent$ 树上的长度关系也可以做到 $O(1)$。

好，现在我们得到了两棵值域线段树 $S,T$，我们想要知道有多少种从 $S$ 中选出 $l$ 并从 $T$ 中选出 $r$ 的方式使得 $l+1<r$。我们发现，这个东西复杂度至少是 $O(n)$（甚至可能还做不到线性），而算上枚举 $p$ 的复杂度，显然不行。

怎么优化这个东西呢？我们欣然发现，$t[p+1,m]$ 显然是在 $\rm parent$ 树的一条祖先链上 **深度递减地** 移动的，但 $t[1,p]$ 的移动却杂乱无章。怎么办呢？很明显，对 $s$ 建立反串的后缀自动机，那么 $t^T[1,p]$ 在反串 $\rm SAM$ 上随着 $p$ 的增长，移动轨迹也是一条祖先链，且 **深度递增**。

也就是说，考虑维护集合 $\rm S,T$ 分别表示 $t[p+1,m]$ 的所有出现位置末尾与 $t[1,p]$ 的所有出现位置开头（反串中出现位置的末尾），那么 $p$ 每移动一步，我们可能会往 $S$ 中加入一些元素；相反地，我们可能会从 $T$ 中删除一些元素。我们想要知道，每一次移动后，有多少种从 $S$ 中选出 $r$，从 $T$ 中选出 $l$ 的方式，使得 $r\geq l+m$。

很明显，我们用两个树状数组分别维护 $S$ 中 $r$ 的变化与 $T$ 中 $l+m$ 的变化就行了。

那么我们每走一步，怎么知道添加了哪些元素，又删除了哪些元素呢？换句话说，**我在祖先链上向上 / 向下走一步时，我的 $\rm endpos$ 集合会多 / 少哪些元素呢？**

记我们出发的起点（以向上走为例）为 $st$，从 $u$ 走到 $link_u$ 时，所有满足 $lca(pre,st)=link_u$ 的前缀节点 $pre$ 的贡献会被加入。那么我们只需要在一开始求出所有前缀节点与 $st$ 的最近公共祖先 $w$，然后把 $pre$ 对应在原串的位置扔到 $w$ 里面；之后走到 $w$ 的时候在树状数组里修改就行。

问题来了，怎么找这个 $st$ 呢？我们只需要在一开始二分 $t$ 然后暴力匹配，找到它在正串 / 反串中出现的最长后缀 / 前缀就行了。

总复杂度为 $O(n\log n)$。还有不明白的地方可以看参考代码。

（实际上就是把正解搬到后缀自动机上了……这样可能求解变化量的时候更直观些吧？）

```cpp
#include<bits/stdc++.h>
using namespace std;

#define MAXN 800005

int n,m,edp[MAXN],edn[MAXN];
int minp,maxp,Mpreach,Mnreach;
long long Ans;
int trAdd[MAXN],trSub[MAXN],Nxt[MAXN][26],border[MAXN];
char s[MAXN],t[MAXN];

vector< pair<int,int> > pathup,pathdn;

inline void add( int *tr , int x , int k ){ for( ; x <= MAXN ; x += x & -x ) tr[x] += k; }
inline int sum( int *tr , int x ){ int ret = 0; for( ; x ; x -= x & -x ) ret += tr[x]; return ret; }

struct SAM{
	int nodecnt,nxt[MAXN][26],maxlen[MAXN],link[MAXN];
	int f[MAXN][20],dep[MAXN];
	vector<int> E[MAXN],Savs[MAXN];
	inline void init(){ nodecnt = 1; }
	inline int insert( int last , int ch ){
		int cur = ++nodecnt,p = last; maxlen[cur] = maxlen[p] + 1;
		for( ; p && !nxt[p][ch] ; p = link[p] ) nxt[p][ch] = cur;
		int q = nxt[p][ch];
		if( !q ) link[cur] = 1;
		else if( maxlen[q] == maxlen[p] + 1 ) link[cur] = q;
		else{
			int clone = ++nodecnt; maxlen[clone] = maxlen[p] + 1;
			memcpy( nxt[clone] , nxt[q] , sizeof( nxt[clone] ) );
			for( int x = p ; x && nxt[x][ch] == q ; x = link[x] ) nxt[x][ch] = clone;
			link[clone] = link[q],link[q] = link[cur] = clone;
		}
		return cur;
	}
	inline void build(){
		for( int i = 1 ; i <= nodecnt ; i ++ ) E[link[i]].emplace_back( i );
		for( int i = 1 ; i <= nodecnt ; i ++ ) f[i][0] = link[i];
		for( int j = 1 ; j <= 19 ; j ++ )
			for( int i = 1 ; i <= nodecnt ; i ++ )
				f[i][j] = f[f[i][j - 1]][j - 1];
	}
	inline void dfs( int x , int fa ){
		dep[x] = dep[fa] + 1;
		for( int v : E[x] ) dfs( v , x );
	}
	inline int Lca( int u , int v ){
		if( dep[u] != dep[v] ){
			if( dep[u] < dep[v] ) swap( u , v );
			for( int i = 19 ; ~i ; i -- )
				if( dep[f[u][i]] <= dep[v] ) continue;
				else u = f[u][i];
			u = f[u][0];
		}
		if( u == v ) return u;
		for( int i = 19 ; ~i ; i -- )
			if( f[u][i] == f[v][i] ) continue;
			else u = f[u][i],v = f[v][i];
		return f[u][0];
	}
	inline int match( int x , int typ ){
		int now = 1;
		if( typ == 0 ){
			for( int i = x ; i <= m ; i ++ ){
				int ch = t[i] - 'a';
				now = nxt[now][ch];
				if( !now ) return 0;
			}
		}
		else{
			for( int i = x ; i >= 1 ; i -- ){
				int ch = t[i] - 'a';
				now = nxt[now][ch];
				if( !now ) return 0;
			}
		}
		return now;
	}
	inline void get_exist( int typ ){
		if( typ == 0 ){
			int l = 1,r = m + 1;
			while( l <= r ){
				int mid = ( l + r ) >> 1,tmp;
				if( tmp = match( mid , typ ) ) Mpreach = tmp,minp = mid - 1,r = mid - 1;
				else l = mid + 1;
			}
		}
		else{
			int l = 0,r = m;
			while( l <= r ){
				int mid = ( l + r ) >> 1,tmp;
				if( tmp = match( mid , typ ) ) Mnreach = tmp,maxp = mid,l = mid + 1;
				else r = mid - 1;
			}
		}
	}
	inline void get_path( int x , int type ){
		if( type == 0 )
			while( x ) pathup.emplace_back( make_pair( x , maxlen[x] ) ),x = link[x];
		else{
			while( x ) pathdn.emplace_back( make_pair( x , maxlen[x] ) ),x = link[x];
			reverse( pathdn.begin() , pathdn.end() );
		}
	}
}Pos,Neg;

inline long long S( int x ){ return 1ll * x * ( x + 1 ) / 2; }

signed main(){
	Pos.init(),Neg.init();
	scanf("%s%s",s + 1,t + 1); n = strlen( s + 1 ),m = strlen( t + 1 );
	for( int i = 1 , last = 1 ; i <= n ; i ++ ) edp[i] = last = Pos.insert( last , s[i] - 'a' );
	for( int i = n , last = 1 ; i >= 1 ; i -- ) edn[i] = last = Neg.insert( last , s[i] - 'a' );
	Pos.build(),Neg.build(),Pos.dfs( 1 , 0 ),Neg.dfs( 1 , 0 );
	Pos.get_exist( 0 ),Neg.get_exist( 1 );
	if( minp > maxp ){ printf("0\n"); return 0; }
	Pos.get_path( Mpreach , 0 ),Neg.get_path( Mnreach , 1 );
	for( int i = 1 ; i <= n ; i ++ ){
		int w = Pos.Lca( edp[i] , Mpreach );
		Pos.Savs[w].emplace_back( i );
	}
	for( int i = n ; i >= 1 ; i -- ){
		int w = Neg.Lca( edn[i] , Mnreach );
		Neg.Savs[w].emplace_back( i );
	}
	int Ulen = pathup.size(),Dlen = pathdn.size(),unow = 0,dnow = 0;
	for( int i = 1 ; i <= n ; i ++ ) add( trSub , i + m , 1 );
	long long delta = 0;
	for( int p = max( 1 , minp ) ; p <= min( m - 1 , maxp ) ; p ++ ){
		while( m - p <= pathup[unow].second ){
			for( int e : Pos.Savs[pathup[unow].first] ) delta += sum( trSub , e ),add( trAdd , e , 1 );
			unow ++; if( unow == Ulen ) break;
		}
		while( p > pathdn[dnow].second ){
			for( int e : Neg.Savs[pathdn[dnow].first] ) delta -= sum( trAdd , n + m ) - sum( trAdd , e + m - 1 ),add( trSub , e + m , -1 );
			dnow ++; if( dnow == Dlen ) break;
		}
		Ans += delta;
	}
	for( int i = 0 , now = 0 ; i < m ; i ++ ){
		int ch = t[i + 1] - 'a';
		now = Nxt[now][ch];
		border[i + 1] = now;
		Nxt[i][ch] = i + 1;
		for( int j = 0 ; j < 26 ; j ++ )
			if( j != ch ) Nxt[i][j] = Nxt[border[i]][j];
	}
	for( int j = 0 ; j < 26 ; j ++ )
		Nxt[m][j] = Nxt[border[m]][j];
	for( int i = 1 , now = 0 ; i <= n ; i ++ ){
		now = Nxt[now][s[i] - 'a'];
		if( now == m ) Ans += S( i - m ) + S( n - i );
	}
	printf("%lld\n",Ans);
	return 0;
}
```
