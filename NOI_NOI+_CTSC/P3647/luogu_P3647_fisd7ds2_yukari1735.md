容易发现 fact：蓝边都是一对一对连续匹配起来的，一个点只能是一对蓝边的中点。讨论祖孙和兄弟两种形态一通接边由此容易写出一个 dp 但是是假的。原因在于构造的过程中保持只有一个连通块，兄弟型的蓝边对在某种情况下会寄掉。大概就是一个兄弟蓝边对的两棵子树里面只能有一个有兄弟型的。

然而嗯造这个限制很麻烦，注意到上面的事实也指出了我们可以找一个根使得所有蓝边对都是祖孙形态的，所以只考虑祖孙形态的蓝边对，然后做换根 dp。

dp 一个 $f_{u,0/1}$ 表示 $u$ 不是 / 是蓝边对中点的子树内答案，那么转移枚举接不接，$f_{u,0}=\sum_{v\in S(u)}\max\{f_{v,0},f_{v,1}+w_{u,v}\}$，这里设一个 $\delta_{v}= \max\{f_{v,0},f_{v,1}+w_{u,v}\}$ 表示 $v$ 的贡献。$f_{u,1}$ 就是在 $f_{u,0}$ 的基础上选择一个儿子撤销它的贡献并加上半个蓝边对，$f_{u,1}=f_{u,0}+\max\{-\delta_v+f_{v,0}+w_{u,v}\}$

现在考虑换根，令 $h_{u,v,0/1}$ 表示从 $u$ 中剔除儿子 $v$ 及边 $(u,v)$ 后的 $f_{u,0/1}$ 值，信息可减，$h_{u,v,0}=f_{u,0}-\delta_v$ 是容易求的，而对于 $h_{u,v,1}$ 如果 $v$ 是被选中作半蓝边对的儿子的话，去除它之后我们还需要再选一个作为蓝边对，维护 $f_{u,1}$ 的次大值即可。不需要显式地维护出 $h$，转移 $g$ 的时候顺便求即可。

现在正式维护 $g_{u,0/1}$ 表示从树中剔除以 $u$ 为根的子树，$u$ 不是 / 是蓝边对中点的答案，讨论三种情况，其中两种是接起来一组蓝边对：$g_{v,0}=\max\{g_{u,0}+h_{u,v,0},g_{u,1}+h_{u,v,0}+w_{u,v},g_{u,0}+h_{u,v,1}+w_{u,v}\}$，你可能会疑惑为什么这里我们使用了在 $u$ 上的兄弟形态的蓝边对但是注意我们在维护 $v$ 所以实际上是祖父形态的。$g_{v,1}=g_{u,0}+h_{u,v,0}+w_{u,v}$。

时间复杂度 $O(n)$。


```
# include <bits/stdc++.h>
using namespace std;
const int N = 5e5 + 225;
const int Inf = 2e9 + 225;

# define pii pair< int , int >
# define X first
# define Y second
vector< pii >T[ N ];
# define pb push_back

int n;
int f0[ N ] , f1[ N ][ 2 ] , g[ N ][ 2 ] , ch[ N ];

void DFS( int u , int ff ){
	int c = - Inf , _c = - Inf;
	for( pii e : T[ u ] ){
		int v = e . X , w = e . Y; 
		if( v == ff ) continue;
		DFS( v , u );
		f0[ u ] += max( f0[ v ] , f1[ v ][ 0 ] + w );
		int d = f0[ v ] + w - max( f0[ v ] , f1[ v ][ 0 ] + w );
		if( d > c ) _c = c , c = f0[ v ] + w - max( f0[ v ] , f1[ v ][ 0 ] + w ) , ch[ u ] = v;
		else if( d > _c ) _c = d;
	}
	f1[ u ][ 0 ] = f0[ u ] + c , f1[ u ][ 1 ] = f0[ u ] + _c;
}

void DFS1( int u , int ff ){
	for( pii e : T[ u ] ){
		int v = e . X , w = e . Y;
		if( v == ff ) continue;
		int h0 = f0[ u ] - max( f0[ v ] , f1[ v ][ 0 ] + w ) , h1;
		if( v ^ ch[ u ] ) h1 = f1[ u ][ 0 ] - max( f0[ v ] , f1[ v ][ 0 ] + w );
		else h1 = f1[ u ][ 1 ] - max( f0[ v ] , f1[ v ][ 0 ] + w );
		g[ v ][ 0 ] = max( max( g[ u ][ 0 ] + h0 , g[ u ][ 1 ] + h0 + w ) , g[ u ][ 0 ] + h1 + w );
		g[ v ][ 1 ] = g[ u ][ 0 ] + h0 + w;
		DFS1( v , u );
	}
}

int main(){
	scanf( "%d" , & n );
	for( int i = 1 ; i < n ; i ++ ){
		int u , v , w;
		scanf( "%d%d%d" , & u , & v , & w );
		T[ u ] . pb( { v , w } ) , T[ v ] . pb( { u , w } );
	}
	int ans = 0;
	DFS( 1 , 0 ) , g[ 1 ][ 1 ] = - Inf , DFS1( 1 , 0 ); 
	for( int u = 1 ; u <= n ; u ++ ) ans = max( ans , max( f0[ u ] + g[ u ][ 0 ] , f1[ u ][ 0 ] + g[ u ][ 1 ] ) );
	printf( "%d\n" , ans );
	return 0; 
}
```
