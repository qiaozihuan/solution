~~这题，青吧。~~

首先考虑最朴素的 DP：

$$
f_u = a_u+x+\sum_{v\in son(u)}\max(f_v,0)
$$

这个 $\max$ 的条件比较难受，考虑去掉。

不妨只在 $f_v\geq0$ 的时候对 $\langle u,v\rangle$ 连边，这样形成了一个森林，并且去掉了 $\max$。

不妨记新图中 $u$ 的子树大小为 $siz_u$，子树内 $a_u$ 之和为 $sum_u$。那么有 $f_u=sum_u+x\times siz_u$。

断边操作比较麻烦，考虑离线下来对 $x$ 排序，这样就只剩加边操作了。

对于节点 $u$，能加入边 $\langle u,fa_u\rangle$ 的条件是 $f_u\geq0$ 即 $sum_u+x\times siz_u\geq0\Longrightarrow x\geq\frac{-sum_u}{siz_u}$。分数不太好处理就给变成 $x\geq\lceil\frac{-sum_u}{siz_u}\rceil$ 就好了。注意这里有负数，而 c++ 中负数的整除等价于正数整除的相反数，所以 `(a+b-1)/b` 并不能正确表示 $\lceil\frac{a}{b}\rceil$。

$\lceil\frac{-sum_u}{siz_u}\rceil$ 会动态改变，所以用一个堆来维护。

接着考虑加入边 $\langle u,fa_u\rangle$ 带来的影响。这里从 $fa_u$ 到该连通块根的一条链上的 $sum,siz$ 都会发生改变。同时我们需要支持单点查询。

自然可以树剖，但是这里我们可以用树状数组减少复杂度。记 $fa_u$ 所在连通块的根为 $v$，那么我们需要对 $fa_u\leadsto v$ 这条路径加上 $val$。直接差分，变成 $fa_u$ 加 $val$，然后 $v$ 减 $val$。那么子树和即为该节点的真实值。这么处理带来一个问题，就是查询子树和的时候不能加上自己，否则会减去 $val$ 从而丢失部分信息。所以处理的时候查询形如 `a[x]+get_sum(dfn[x]+siz[x]-1)-get_sum(dfn[x]) ;`。注意这里需要加上 $a_x$ 这个被遗弃的信息。

代码其实不长，比较好写好调。

:::success[代码]

```cpp
/*

Start Code At 2026/8/10 9:58:41 .

Code by Bestart (luogu uid : 1062290) .

*/

#include <bits/stdc++.h>
#define gc() (p1 == p2 && (p2 = (p1 = buf) + fread(buf , 1 , fread_cnt , stdin) , p1 == p2) ? EOF : *p1 ++)

using namespace std ;

using db    = double ;
using i128  = __int128 ;
using ll    = long long ;
using ldb   = long double ;
using uint  = unsigned int ;
using ui128 = unsigned __int128 ;
using ull   = unsigned long long ;

#define inline
//#define int long long

mt19937 rnd( chrono :: system_clock :: now() .time_since_epoch() .count() ) ;

const uint fread_cnt = 1 << 20 | 10 ;
const uint mod = 998244353 ;
const uint MN = 1e6 + 10 ;
const uint MM = 1e6 + 10 ;
const int inf = 1e9 + 7 ;
//const ll inf = 1e18 ;

char buf[fread_cnt] , *p1 = buf , *p2 = buf ;

template <typename T = int>
inline T read()
{
	bool f = 0 ;  T x = 0 ;  char ch = gc() ;
	
	while(ch < '0' || ch > '9')  f ^= ch == '-' , ch = gc() ;
	while(ch >= '0' && ch <= '9')  x = (x << 3) + (x << 1) + (ch ^ 48) , ch = gc() ;
	
	return f ? -x : x ;
}


ll a[MN] ;
vector<uint> vt[MN] ;
uint n , m , fa[MN] , pa[MN] ;

uint dfn[MN] , dfs_ti , siz[MN] ;
inline void dfs (uint u) {dfn[u] = ++ dfs_ti , siz[u] = 1 ;  for(auto v : vt[u])  dfs(v) , siz[u] += siz[v] ;}

ll csum[MN] ;  int csiz[MN] ;
inline void add_sum (uint x , ll y) {while(x <= n)  csum[x] += y , x += x & -x ;}
inline void add_siz (uint x , uint y) {while(x <= n)  csiz[x] += y , x += x & -x ;}
inline ll get_sum (uint x) {ll ans = 0 ;  while(x)  ans += csum[x] , x -= x & -x ;  return ans ;}
inline int get_siz (uint x) {uint ans = 0 ;  while(x)  ans += csiz[x] , x -= x & -x ;  return ans ;}
inline ll ask_sum (uint x) {return a[x]+get_sum(dfn[x]+siz[x]-1)-get_sum(dfn[x]) ;}
inline int ask_siz (uint x) {return 1+get_siz(dfn[x]+siz[x]-1)-get_siz(dfn[x]) ;}  // 并不知道为什么要把两个树状数组分开写

uint dsu_fa[MN] ;
inline uint dsu_find (uint x) {return x == dsu_fa[x] ? x : dsu_fa[x] = dsu_find(dsu_fa[x]) ;}
inline void dsu_merge (uint x , uint y) {x = dsu_find(x) , y = dsu_find(y) ;  if(x != y)  dsu_fa[x] = y ;}

inline ll jsval (uint u) {ll a=-ask_sum(u),b=ask_siz(u);  return ceil(a*1.0/b) ;}
struct node {
	uint u ;  ll val ;
	node(uint u , ll val) : u(u) , val(val) {}
	bool operator < (const node &w) const {
		return val > w .val ;
	}
};
priority_queue<node> que ;

inline void merge (uint x) 
{
	uint y = dsu_find(fa[x]) ;   dsu_merge(x , y) ;
	ll sumx = ask_sum(x) ;   int sizx = ask_siz(x) ;
	add_sum(dfn[x] , sumx) , add_sum(dfn[y] , -sumx) ;
	add_siz(dfn[x] , sizx) , add_siz(dfn[y] , -sizx) ;
	que .pop() ;
	if(y != 1)  que .push(node(y , jsval(y))) ;  // cout << 'i' << y << ' ' << jsval(y) << '\n' ;
}
inline ll query (uint u , ll x) {return ask_siz(u)*x + ask_sum(u) ;}

ll ans[MM] ;  bitset<MN> vis ;
struct ques {uint u,ide; ll x;} q[MM] ;


inline bool solve()
{
	
	cin >> n >> m ;
	for(uint i = 2 , f ; i <= n ; ++ i)  cin >> f , vt[f] .push_back(i) , fa[i] = f ;
	for(uint i = 1 ; i <= n ; ++ i)  cin >> a[i] , dsu_fa[i] = i ;
	dfs(1) ;  for(uint i = 1 ; i <= m ; ++ i)  cin >> q[i] .u >> q[i] .x , q[i] .ide = i ;
	sort(q+1 , q+m+1 , [](ques &w1 , ques &w2){return w1 .x < w2 .x ;}) ;
	for(uint i = 2 ; i <= n ; ++ i)  que .push(node(i , jsval(i))) ;
//	for(uint i = 1 ; i <= n ; ++ i)  cout << jsval(i) << ' ' ;
//	cout << '\n' ;
//	for(uint i = 1 ; i <= n ; ++ i)  cout << dfn[i] << ' ' ;
//	cout << '\n' ;
//	for(uint i = 1 ; i <= n ; ++ i)  cout << siz[i] << ' ' ;
//	cout << '\n' ;
	for(uint i = 1 ; i <= m ; ++ i) 
	{
		while(!que .empty() && q[i] .x >= que.top().val) 
		{
			if(vis[que.top().u]) {que .pop() ;  continue ;}
//			cerr << que.top().u << ' ' << que.top().val << '\n' ;
			vis[que.top().u] = 1 , merge(que.top().u) ;
		}
//		cerr <<'\n' << '!' << q[i] .ide << ' ' << q[i] .u << ' ' << ask_sum(q[i] .u) << ' ' << ask_siz(q[i] .u) << ' ' << jsval(q[i] .u) << '\n' ;
		ans[q[i].ide] = query(q[i] .u , q[i] .x) ;
	}
	for(uint i = 1 ; i <= m ; ++ i)  cout << ans[i] << '\n' ;
	
	return 0 ;
}

signed main()
{
//	freopen("converge.in" , "r" , stdin) ;
//	freopen("converge.out" , "w" , stdout) ;
	
	cin.tie(0) -> sync_with_stdio(0) ;
	
//	system("fc converge.out sample1.ans") ;
	
//	int t = 1 ;   cin >> t ;   while(t --)  solve() ;
	
//	while(!solve()) ;
	
	solve() ;
	
	return 0 ;
}

/*
我又……期待着什么呢
*/
```

:::
