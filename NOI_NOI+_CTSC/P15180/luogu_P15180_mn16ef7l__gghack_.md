## 前言：
本来新年没搞出构造题就破防，现在更破防了。
![](https://cdn.luogu.com.cn/upload/image_hosting/cwpo61jt.png)
感觉停止训练之后实力大幅度下降啊！

## 分析：

先观察题目，发现它给了个 $(i,j)$ 之间连边的条件，可以将操作抽象成图上的行走，而边权都是一。

那这就好办了，其实就是广搜的形式去更新就完了对吧，问题是怎么去掉冗余的边。

观察到不需要把图真的建出来，而且每步走完之后不会再次走已经走过的点，因为如果再走一边就兜了个圈子，且后续走到的点的集合完全相同，换言之等价而且还多走了步数，这是不优的。

分析到这里可以开始处理连边条件了。

这个 $\min(p_i,p_j)$ 拆成绝对值的形式是很难继续优化的，不妨直接把限制变成两条。

然后做完这一步我们拆解绝对值，以 $i>j$ 为例，则：
$i-j\leq p_i$ 且 $i-j\leq p_j$，整理一手得到 $p_j+j\ge i$ 且 $i>j\ge i-p_i$。后面的式子相当于一个区间，前面的式子相当于区间里的数需要满足的限制，这个东西你是可以用线段树维护的。只要在区间里面随便拎一个合法的点就可以拓展了，完事了再删掉就行。$i < j$ 同理，当然记得一次性把能拓展的全部拓展了。

时间复杂度是 $\mathcal{O(n\log n)}$ 的。

```cpp
# include <bits/stdc++.h>
# define lid ( id << 1 )
# define rid ( id << 1 | 1 )
# define int long long 
using namespace std ;
constexpr int N = 2e5 + 5 , INF = 1e9 ;  
int n , p[N] , a , b , dis[N] , s[N] ;
struct node { int l , r , lft , rgt ; } tr[N << 2] ; 
void build ( int id , int l , int r ) {
	tr[id].l = l , tr[id].r = r ; if ( l == r ) return ( tr[id].lft = p[l] + l , tr[id].rgt = l - p[l] ) , void () ; 
	int mid = ( l + r ) >> 1 ; build ( lid , l , mid ) , build ( rid , mid + 1 , r ) ; 
	return ( tr[id].lft = max ( tr[lid].lft , tr[rid].lft ) , tr[id].rgt = min ( tr[lid].rgt , tr[rid].rgt ) ) , void () ;   
}  
void Del ( int id , int x ) {
	if ( tr[id].l == tr[id].r && tr[id].l == x ) return ( tr[id].lft = 0 , tr[id].rgt = 1e9 ) , void () ; 
	int mid = ( tr[id].l + tr[id].r ) >> 1 ; Del ( x <= mid ? lid : rid , x ) ; 
	return ( tr[id].lft = max ( tr[lid].lft , tr[rid].lft ) , tr[id].rgt = min ( tr[lid].rgt , tr[rid].rgt ) ) , void () ;   
}
int qLeft ( int id , int l , int r , int i ) {
	if ( tr[id].lft < i ) return 0 ; 
	if ( tr[id].l == tr[id].r ) return tr[id].l ; int mid = ( tr[id].l + tr[id].r ) >> 1 ; 
	if ( l <= mid ) {
		int pRes = qLeft ( lid , l , r , i ) ; 
		if ( pRes ) return pRes ; 
	}
	if ( r > mid ) return qLeft ( rid , l , r , i ) ; 
	return 0 ; 
}
int qRight ( int id , int l , int r , int i ) {
	if ( tr[id].rgt > i ) return 0 ; 
	if ( tr[id].l == tr[id].r ) return tr[id].l ; int mid = ( tr[id].l + tr[id].r ) >> 1 ; 
	if ( l <= mid ) {
		int pRes = qRight ( lid , l , r , i ) ; 
		if ( pRes ) return pRes ; 
	}
	if ( r > mid ) return qRight ( rid , l , r , i ) ; 
	return 0 ; 
}
void solve () {
	cin >> n >> a >> b ; for ( int i = 1 ; i <= n ; ++ i ) cin >> p[i] , dis[i] = -1 ; build ( 1 , 1 , n ) ; 
	dis[a] = 0 ; queue < int > q ;
	q.push ( a ) ; Del ( 1 , a ) ; 
	while ( !q.empty () ) {
		int now = q.front () ; q.pop () ; 
		while ( 1 ) {
			int Lft = qLeft ( 1 , max ( 1ll , now - p[now] ) , now - 1 , now ) , Rgt = qRight ( 1 , now + 1 , min ( n , now + p[now] ) , now ) ; 
			if ( Lft ) dis[Lft] = dis[now] + 1 , Del ( 1 , Lft ) , q.push ( Lft ) ;
			if ( Rgt ) dis[Rgt] = dis[now] + 1 , Del ( 1 , Rgt ) , q.push ( Rgt ) ;
			if ( Lft + Rgt == 0 ) break ; 
		}
	}  
	cout << dis[b] << '\n' ; return ; 
}
signed main () {
	ios::sync_with_stdio ( false ) , cin.tie ( 0 ) , cout.tie ( 0 ) ;
	int T ; cin >> T ; while ( T-- ) solve () ; return 0 ;  
}
// 我c了，原来 min 可以拆成两个限制条件的来着
```
