题解区怎么被 $\rm Bellman-Ford$ 占领了啊？

来一篇 $\rm SPFA$。

---

综合性较强的差分约束练习题。

首先我们来思考一下，在差分约束的题目里面，**建模后图中出现一个负环** 代表什么？

考虑负环的本质。设图中有这样一个环： $a_1\rightarrow a_2\rightarrow a_3\cdots\rightarrow a_n\rightarrow a_1$，它代表的不等式组为：

$\begin{cases}
a_2\leq a_1+w_1\\
a_3\leq a_2+w_2\\
\cdots\\
a_n\leq a_{n-1}+w_{n-1}\\
a_1\leq a_n+w_n\\
\end{cases}$

注意到这一组不等式 **均成立** 的 **必要条件** 是什么？将不等号左右相加，记这个条件为 $P:$

$\displaystyle\sum_{i=1}^nw_i\geq 0$.

**于是我们发现，差分约束系统的逻辑链为: 有负环 $\rightarrow$ $P$ 不成立 $\rightarrow$ 不等式组中存在一部分无解 $\rightarrow$ 问题无解。**

接下来考虑本题：

记 $D_i$ 表示从 $1$ 号车站到 $i$ 号车站的距离，其中 $i\in[1,n]$。记总环长为 $C$。

对于约束 $1$，若 $S<T$，那么有 $D_S\leq D_T-L$；若 $S>T$，那么有 $C-(D_S-D_T)\geq L$，也即 $D_S\leq C+D_T-L$。

对于约束 $2$，若 $S<T$，那么有 $D_T\leq D_S+L$；若 $S>T$，那么有 $C-(D_S-D_T)\leq L$，也即 $D_T\leq D_S+L-C$。

还有一些天然的条件，即 $D_{i}\leq D_{i+1}-1$，$D_n\leq D_1+C-1$。

然后我们判负环。

我们发现，上面的所有不等式约束均可以写作

$R_p:a_i\leq a_j+T_p+k_pC$，其中 $T_p$ 为常数，$k_p=0,\pm 1$。

**那么如果求出来一个负环，等价于存在一部分约束可以推出**

$\displaystyle R(C)=\sum_{p}T_p+k_pC<0$。

我们发现这是一个关于 $C$ 的一次不等式。

那么我们可以二分 $C$ 的上下限。例如求上限：

1. 若不存在负环，说明对于任意的环均有 $R(C)\geq 0$，那么 $C$ 的上限可以增大。

2. 若存在负环，我们找到这个负环代表式中的 $k_p$。

	(1) 若 $k_p=0$ 则 $R(C)$ 恒小于 $0$，必然出现负环，直接输出 $-1$。

   (2) 若 $k_p>0$ 则 $R(C)$ 关于 $C$ 单调上升，上界应该增大；
   
   (3) 若 $k_p<0$ 则 $R(C)$ 关于 $C$ 单调递减，上界应该缩小。

**求下限时仅当无负环时与求上限时相反。**

这个东西为什么是正确的？注意 $R(C)$ 代表的是 **某一个** 负环所代表的不等式，每一次二分后的调整都是 **针对该不等式** 作出的调整，并且保证 **对于该不等式不会更劣**。换句话说，若某个时刻不存在负环，说明所有不等式都被我们调整过了。

具体实现的时候，边权设为一个有关 $C$ 的一次多项式，判断松弛的时候代入值即可。

注意无限解的情况也即上界无限增大的情况也要判掉（这种情况下不会出现负环但也要输出 $-1$）。

代码中二分用的闭区间，判负环用的 $\rm SPFA$，供参考。

如果你一直 55 ~ 65 pts 徘徊，可以看一下是不是二分上界设得太大，导致负环绝对值超过 long long 范围变成正环。

时间复杂度 $O(nm\log w)$。

```cpp
#include<bits/stdc++.h>
using namespace std;

#define int long long
#define MAXN 505

int n,m,S,x;

struct node{
	int t,k;
	node( int T = 0 , int K = 0 ): t(T),k(K){}
	inline node operator +( node b ){ return node{ t + b.t , k + b.k }; }
	inline node operator -( node b ){ return node{ t - b.t , k - b.k }; }
	inline bool operator >( node b ){ return t + k * x > b.t + b.k * x; }
};

vector< pair<int,node> > E[MAXN];
pair<int,node> pre[MAXN];

int vis[MAXN],vis2[MAXN],upd[MAXN];
node dist[MAXN],dischk[MAXN];
queue<int> Q;

node get_circle( int v ){
	for( int i = 1 ; i <= n ; i ++ ) vis2[i] = 0,dischk[i] = node( 0 , 0 );
	int now = v;
	while( 1 ){
		vis2[now] = 1;
		int nxt = pre[now].first;
		node tmp = dischk[now] + pre[now].second;
		if( vis2[nxt] ) return tmp - dischk[nxt];
		now = nxt,dischk[now] = tmp;
	}
}

inline int SPFA(){
	while( !Q.empty() ) Q.pop();
	for( int i = 1 ; i <= n ; i ++ ) dist[i] = node( 1e12 , 0 ),vis[i] = upd[i] = 0;
	Q.push( S ),vis[S] = upd[S] = 1,dist[S] = node( 0 , 0 );
	while( !Q.empty() ){
		int u = Q.front(); Q.pop();
		vis[u] = 0;
		for( pair<int,node> p : E[u] ){
			int v = p.first; node w = p.second;
			if( dist[v] > dist[u] + w ){
				dist[v] = dist[u] + w;
				pre[v] = make_pair( u , w );
				if( !vis[v] ){
					Q.push( v );
					upd[v] ++;
					vis[v] = 1;
					if( upd[v] > n + 1 ){
						node circle = get_circle( v );
						if( circle.k > 0 ) return 1;
						if( circle.k < 0 ) return -1;
						return 0;
					}
				}
			}
		}
	}
	return 233;
}

signed main(){
	scanf("%lld%lld",&n,&m);
	for( int i = 1 ; i <= m ; i ++ ){
		int opt; scanf("%lld",&opt);
		if( opt == 1 ){
			int s,t,l; scanf("%lld%lld%lld",&s,&t,&l);
			if( s < t ) E[t].emplace_back( make_pair( s , node( -l , 0 ) ) );
			else E[t].emplace_back( make_pair( s , node( -l , 1 ) ) );
		}
		else if( opt == 2 ){
			int s,t,l; scanf("%lld%lld%lld",&s,&t,&l);
			if( s < t ) E[s].emplace_back( make_pair( t , node( l , 0 ) ) );
			else E[s].emplace_back( make_pair( t , node( l , -1 ) ) );
		}
	}
	for( int i = 1 ; i < n ; i ++ ) E[i + 1].emplace_back( make_pair( i , node( -1 , 0 ) ) );
	E[1].emplace_back( make_pair( n , node( -1 , 1 ) ) );
	S = n + 1;
	for( int i = 1 ; i <= n ; i ++ ) E[S].emplace_back( make_pair( i , node( 0 , 0 ) ) );
	int L = 1,R = 1e12,Up = 0,Dn = 0;
	while( L <= R ){
		x = ( L + R ) >> 1;
		int tmp = SPFA();
		if( tmp == 233 ) Up = x,L = x + 1;
		else if( tmp == 1 ) L = x + 1;
		else if( tmp == -1 ) R = x - 1;
		else{ printf("-1\n"); return 0; }
	}
	if( Up >= 1e12 - 10 ){ printf("-1\n"); return 0; }
	L = 0,R = 1e12;
	while( L <= R ){
		x = ( L + R ) >> 1;
		int tmp = SPFA();
		if( tmp == 233 ) Dn = x,R = x - 1;
		else if( tmp == -1 ) R = x - 1;
		else if( tmp == 1 ) L = x + 1;
		else{ printf("-1\n"); return 0; }
	}
	printf("%lld\n",Up - Dn + 1);
	return 0;
}
```
