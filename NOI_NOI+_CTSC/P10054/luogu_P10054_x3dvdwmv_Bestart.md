以下将 Keenan 移动电话和 Chris 家庭电话分别称作 A 公司和 B 公司。

首先随着 A 公司费用单调递增，则 B 公司费用随之单调递减。于是可以考虑双指针维护两公司费用。

容易想到类似 Kruskal 生成树的方式，按边权从小到大加入边，用并查集维护每个时刻的连通块。A 公司一直加边，B 公司一直减边，减边的过程可以使用可撤销并查集维护。

对于一个大小为 $n$ 的连通块，可以产生 $\binom{n}{2}$ 个住户对。

难搞的是同时在两公司都能够通信的住户对数量，我们尝试使用 `map` 维护。合并的时候会产生大量住户对数量，所以 `map` 自然不是维护是否该住户对在两公司都连通，我们需要找到一个维护状态信息较少的方式。

思考满足两个图同时连通的住户对 $(u,v)$ 有什么共性，发现 $u,v$ 在两个图中并查集根节点相同，于是自然想到用 `map` 记录对于一对并查集根节点 $(T_u,T_v)$，有多少住户满足在 A 图中属于 $T_u$ 的连通块，同时在 B 图中属于 $T_v$ 的连通块。

也就是说记 $cnt_{i,j}$ 表示在 A 图中属于 $i$ 的连通块，同时在 B 图中属于 $j$ 的连通块的**住户**数量。那么多算的住户对数量即为 $\sum \binom{cnt_{i,j}}{2}$。

注意这里将 $x$ 合并到 $y$ 的时候会更改 $cnt_{x,a}$，其中 $a$ 是 $x$ 所在连通块内任意节点在另一个图中的根节点编号。于是需要使用启发式合并维护。

实现的比较劣，本来启发式合并可以直接记录每个节点对应根节点编号而去掉 `find` 函数的，不过这里比较懒，没有实现这种写法。然后复杂度直接变成 $O((A+B)\log^2 n)$ 了，在加上 `map` 的一只 $\log$，三只 $\log$ 直接被卡的飞起来。

于是需要卡常，注意只有 B 公司需要用可撤销并查集，不要把 A 公司也给弄成可撤销并查集了，不然会因为巨大常数而 TLE。以及需要把 `map` 换成 `unordered_map` 卡常。

:::info[简化版代码实现]{open}

```cpp
#include <bits/stdc++.h>
using namespace std ;
using ll = long long ;
const size_t MN = 1e6 + 10 ;
const int inf = 2e9 + 7 ;

struct edge {
	int u , v , w ;
	edge(){}
	edge(int uu , int vv , int ww) : u(uu) , v(vv) , w(ww) {}
	bool operator < (const edge &ed) const {return w<ed.w ;}
} EA[MN] , EB[MN] ;

ll K , tot ;
int N , A , B ;
vector<int> son[2][MN] ;
struct PairHash {
	size_t operator()(pair<int,int> x) const {
		return (x.first*1ull<<32)|(x.second*1u) ;
	}
};
unordered_map<pair<int,int>,int,PairHash> mp ;

int fa[2][MN] , siz[2][MN] , stx[MN] , sty[MN] , top ;
inline int find (int x, int op) 
{
	while(x != fa[op][x])  x = fa[op][x] ;  // 迭代查找减少递归调用以卡常
	return x ;
}
inline void merge (int x , int y, int op) 
{
	x = find(x, op) , y = find(y, op) ;
	if(op)  ++top , stx[top] = x, sty[top] = y ;  // 可撤销并查集
	if(x == y)  return ;
	if(op && siz[op][x] > siz[op][y])  swap(stx[top],sty[top]) ;
	if(siz[op][x] > siz[op][y])  swap(x,y) ;
	tot += 1ll * siz[op][x] * siz[op][y] , fa[op][x] = y , siz[op][y] += siz[op][x] ;
	if(op == 0)  for(auto v : son[op][x])  son[op][y] .push_back(v) , -- mp[make_pair(x,find(v,1))] , tot += mp[make_pair(x,find(v,1))] , tot -= mp[make_pair(y,find(v,1))] , ++ mp[make_pair(y,find(v,1))] ;
	else         for(auto v : son[op][x])  son[op][y] .push_back(v) , -- mp[make_pair(find(v,0),x)] , tot += mp[make_pair(find(v,0),x)] , tot -= mp[make_pair(find(v,0),y)] , ++ mp[make_pair(find(v,0),y)] ;
}
inline void erase_op() 
{
	int x = stx[top] , y = sty[top] ;   --top ;
	if(x == y)  return ;
	for(auto v : son[1][x])  son[1][y] .pop_back() , -- mp[make_pair(find(v,0),y)] , tot += mp[make_pair(find(v,0),y)] , tot -= mp[make_pair(find(v,0),x)] , ++ mp[make_pair(find(v,0),x)] ;
	siz[1][y] -= siz[1][x] , fa[1][x] = x , tot -= 1ll * siz[1][x] * siz[1][y] ;
}
signed main()
{
	cin .tie(0) -> sync_with_stdio(0) ;
	cin >> N >> A >> B >> K ;
	for(int i = 1 , u , v , w ; i <= A ; ++ i)  cin >> u >> v >> w , EA[i] = edge(u,v,w) ;
	for(int i = 1 , u , v , w ; i <= B ; ++ i)  cin >> u >> v >> w , EB[i] = edge(u,v,w) ;
	sort(EA+1, EA+A+1), sort(EB+1, EB+B+1) ;
	tot = top = 0 ;
	for(int i = 1 ; i <= N ; ++ i)  fa[0][i] = fa[1][i] = i , siz[0][i] = siz[1][i] = 1 , son[0][i] .push_back(i) , son[1][i] .push_back(i) , mp[make_pair(i,i)] = 1 ;
	for(int i = 1 ; i <= B ; ++ i)  merge(EB[i].u, EB[i].v, 1) ;
	int costA = 0 , costB = EB[B] .w , res = inf ;
	
	while(top && tot >= K)  res = min(res , costA+costB) , erase_op() , costB = EB[top].w ;
	if(tot >= K)  res = min(res , costA+costB) ;
	for(int i = 1 ; i <= A ; ++ i) 
	{
		merge(EA[i].u, EA[i].v, 0) , costA = EA[i].w ;
		while(top && tot >= K)  res = min(res , costA+costB) , erase_op() , costB = EB[top].w ;
		if(tot >= K)  res = min(res , costA+costB) ;
	}
	if(res == inf)  cout << -1 << '\n' ;
	else  cout << res << '\n' ;
	return 0 ;
}
```

:::

:::success[代码]

```cpp
/*

Start Code At 2026/8/17 9:39:44 .

Code by Bestart (luogu uid : 1062290) .

*/

#include <bits/stdc++.h>
#define gc() (p1 == p2 && (p2 = (p1 = buf) + fread(buf, 1, fread_cnt, stdin), p1 == p2) ? EOF : *p1 ++)

using namespace std ;

using db = double ;
using ll = long long ;
using ldb = long double ;
using uint = unsigned int ;
using ull = unsigned long long ;

#define inline
//#define int long long

mt19937_64 rnd(chrono :: system_clock :: now() .time_since_epoch() .count()) ;
const size_t fread_cnt = 1<<20 ;
const size_t MN = 1e6 + 10 ;
const int mod = 998244353 ;
const int inf = 2e9 + 7 ;
//const ll inf = 1e18 ;

char buf[fread_cnt] , *p1 = buf , *p2 = buf ;

template<typename T=int>
inline T read()
{
	T x = 0 ;  bool f = 0 ;  char ch = gc() ;
	while(ch < '0' || ch > '9')  f ^= ch == '-' , ch = gc() ;
	while(ch >= '0' && ch <= '9')  x = (x << 3) + (x << 1) + (ch ^ 48) , ch = gc() ;
	return f ? -x : x ;
}

struct edge {
	int u , v , w ;
	edge(){}
	edge(int uu , int vv , int ww) : u(uu) , v(vv) , w(ww) {}
	bool operator < (const edge &ed) const {return w<ed.w ;}
} EA[MN] , EB[MN] ;

ll K , tot ;
int N , A , B ;
vector<int> son[2][MN] ;
struct PairHash {
	size_t operator()(pair<int,int> x) const {
		return (x.first*1ull<<32)|(uint)x.second ;
	}
};
unordered_map<pair<int,int>,int,PairHash> mp ;
inline pair<int,int> get_key(int x, int y) {return make_pair(x,y) ;}

int fa[2][MN] , siz[2][MN] , stx[MN] , sty[MN] , top ;
inline int find (int x, int op) 
{
	while(x != fa[op][x])  x = fa[op][x] ;
	return x ;
}
inline void merge (int x , int y, int op) 
{
	x = find(x, op) , y = find(y, op) ;
	if(op)  ++top , stx[top] = x, sty[top] = y ;
	if(x == y)  return ;
	if(op && siz[op][x] > siz[op][y])  swap(stx[top],sty[top]) ;
	if(siz[op][x] > siz[op][y])  swap(x,y) ;
	tot += 1ll * siz[op][x] * siz[op][y] ;
	fa[op][x] = y , siz[op][y] += siz[op][x] ;
	if(op == 0) 
	{
		for(auto v : son[op][x]) 
		{
			son[op][y] .push_back(v) ;
			-- mp[get_key(x,find(v,1))] , tot += mp[get_key(x,find(v,1))] ;
			tot -= mp[get_key(y,find(v,1))] , ++ mp[get_key(y,find(v,1))] ;
		}
	}
	else 
	{
		for(auto v : son[op][x]) 
		{
			son[op][y] .push_back(v) ;
			-- mp[get_key(find(v,0),x)] , tot += mp[get_key(find(v,0),x)] ;
			tot -= mp[get_key(find(v,0),y)] , ++ mp[get_key(find(v,0),y)] ;
		}
	}
}

inline void erase_op() 
{
	int x = stx[top] , y = sty[top] ;   --top ;
	if(x == y)  return ;
	for(auto v : son[1][x]) 
	{
		son[1][y] .pop_back() ;
		-- mp[get_key(find(v,0),y)] , tot += mp[get_key(find(v,0),y)] ;
		tot -= mp[get_key(find(v,0),x)] , ++ mp[get_key(find(v,0),x)] ;
	}
	siz[1][y] -= siz[1][x] , fa[1][x] = x ;
	tot -= 1ll * siz[1][x] * siz[1][y] ;
}

inline bool solve()
{
	
	cin >> N >> A >> B >> K ;
	for(int i = 1 , u , v , w ; i <= A ; ++ i)  cin >> u >> v >> w , EA[i] = edge(u,v,w) ;
	for(int i = 1 , u , v , w ; i <= B ; ++ i)  cin >> u >> v >> w , EB[i] = edge(u,v,w) ;
	sort(EA+1, EA+A+1), sort(EB+1, EB+B+1) ;
	tot = top = 0 ;
	for(int i = 1 ; i <= N ; ++ i)  fa[0][i] = fa[1][i] = i , siz[0][i] = siz[1][i] = 1 , son[0][i] .push_back(i) , son[1][i] .push_back(i) , mp[get_key(i,i)] = 1 ;
	for(int i = 1 ; i <= B ; ++ i)  merge(EB[i].u, EB[i].v, 1) ;
	int costA = 0 , costB = EB[B] .w , res = inf ;
	
	while(top && tot >= K)  res = min(res , costA+costB) , erase_op() , costB = EB[top].w ;
	if(tot >= K)  res = min(res , costA+costB) ;
	for(int i = 1 ; i <= A ; ++ i) 
	{
		merge(EA[i].u, EA[i].v, 0) , costA = EA[i].w ;
		while(top && tot >= K)  res = min(res , costA+costB) , erase_op() , costB = EB[top].w ;
		if(tot >= K)  res = min(res , costA+costB) ;
	}
	if(res == inf)  cout << -1 << '\n' ;
	else  cout << res << '\n' ;
	
	return 0 ;
}

signed main()
{
//	freopen("phoneplans2.in" , "r" , stdin) ;
//	freopen("phoneplans.out" , "w" , stdout) ;
	
	cin .tie(0) -> sync_with_stdio(0) ;
	
//	system("fc .out .ans") ;
	
//	int t = 0 ;  cin >> t ;  while(t --)  solve() ;
	
//	while(!solve()) ;
	
	solve() ;
	
	return 0 ;
}

/* 
>
> 「我看见天空在哭泣」
>
> 「我听闻有你的声音」
>
> 「我嗅到思念在荆棘中盛开」
>
> 「我从日落的方向走来」
>
> 「大地和玫红是你的温床」
>
> 「霜雪与残阳是你的浓妆」
>
> 「我会把希望织成飞舞的木棉花」
>
> 「直到岩石铭记花香」
>
> 「哭泣的人儿啊」
>
> 「请你轻轻闭上双眼」
>
> 「待到黄昏落幕在至暗的时代」
>
> 「我将应许你朝霞与蓝天」
>
> :::align{right}
> ——引自《我不是戏神》安魂摇
> :::
*/
```

:::

:::success[单 $\log$ 做法实现]

但是实际上效率没什么区别。

```cpp
/*

Start Code At 2026/8/17 9:39:44 .

Code by Bestart (luogu uid : 1062290) .

*/

#include <bits/stdc++.h>
#define gc() (p1 == p2 && (p2 = (p1 = buf) + fread(buf, 1, fread_cnt, stdin), p1 == p2) ? EOF : *p1 ++)

using namespace std ;

using db = double ;
using ll = long long ;
using ldb = long double ;
using uint = unsigned int ;
using ull = unsigned long long ;

#define inline
//#define int long long

mt19937_64 rnd(chrono :: system_clock :: now() .time_since_epoch() .count()) ;
const size_t fread_cnt = 1<<20 ;
const size_t MN = 1e6 + 10 ;
const int mod = 998244353 ;
const int inf = 2e9 + 7 ;
//const ll inf = 1e18 ;

char buf[fread_cnt] , *p1 = buf , *p2 = buf ;

template<typename T=int>
inline T read()
{
	T x = 0 ;  bool f = 0 ;  char ch = gc() ;
	while(ch < '0' || ch > '9')  f ^= ch == '-' , ch = gc() ;
	while(ch >= '0' && ch <= '9')  x = (x << 3) + (x << 1) + (ch ^ 48) , ch = gc() ;
	return f ? -x : x ;
}

struct edge {
	int u , v , w ;
	edge(){}
	edge(int uu , int vv , int ww) : u(uu) , v(vv) , w(ww) {}
	bool operator < (const edge &ed) const {return w<ed.w ;}
} EA[MN] , EB[MN] ;

ll K , tot ;
int N , A , B ;
vector<int> son[2][MN] ;
struct PairHash {
	size_t operator()(pair<int,int> x) const {
		return (x.first*1ull<<32)|(uint)x.second ;
	}
};
unordered_map<pair<int,int>,int,PairHash> mp ;
inline pair<int,int> get_key(int x, int y) {return make_pair(x,y) ;}

int rt[2][MN] , siz[2][MN] , stx[MN] , sty[MN] , top ;
inline void merge (int x , int y, int op) 
{
	x = rt[op][x] , y = rt[op][y] ;
	if(op)  ++top , stx[top] = x, sty[top] = y ;
	if(x == y)  return ;
	if(op && siz[op][x] > siz[op][y])  swap(stx[top],sty[top]) ;
	if(siz[op][x] > siz[op][y])  swap(x,y) ;
	tot += 1ll * siz[op][x] * siz[op][y] ;
	siz[op][y] += siz[op][x] ;
	if(op == 0) 
	{
		for(auto v : son[op][x]) 
		{
			son[op][y] .push_back(v) , rt[op][v] = y ;
			-- mp[get_key(x,rt[1][v])] , tot += mp[get_key(x,rt[1][v])] ;
			tot -= mp[get_key(y,rt[1][v])] , ++ mp[get_key(y,rt[1][v])] ;
		}
	}
	else 
	{
		for(auto v : son[op][x]) 
		{
			son[op][y] .push_back(v) , rt[op][v] = y ;
			-- mp[get_key(rt[0][v],x)] , tot += mp[get_key(rt[0][v],x)] ;
			tot -= mp[get_key(rt[0][v],y)] , ++ mp[get_key(rt[0][v],y)] ;
		}
	}
}

inline void erase_op() 
{
	int x = stx[top] , y = sty[top] ;   --top ;
	if(x == y)  return ;
	for(auto v : son[1][x]) 
	{
		son[1][y] .pop_back() , rt[1][v] = x ;
		-- mp[get_key(rt[0][v],y)] , tot += mp[get_key(rt[0][v],y)] ;
		tot -= mp[get_key(rt[0][v],x)] , ++ mp[get_key(rt[0][v],x)] ;
	}
	siz[1][y] -= siz[1][x] ;
	tot -= 1ll * siz[1][x] * siz[1][y] ;
}

inline bool solve()
{
	
	cin >> N >> A >> B >> K ;
	for(int i = 1 , u , v , w ; i <= A ; ++ i)  cin >> u >> v >> w , EA[i] = edge(u,v,w) ;
	for(int i = 1 , u , v , w ; i <= B ; ++ i)  cin >> u >> v >> w , EB[i] = edge(u,v,w) ;
	sort(EA+1, EA+A+1), sort(EB+1, EB+B+1) ;
	tot = top = 0 ;
	for(int i = 1 ; i <= N ; ++ i)  rt[0][i] = rt[1][i] = i , siz[0][i] = siz[1][i] = 1 , son[0][i] .push_back(i) , son[1][i] .push_back(i) , mp[get_key(i,i)] = 1 ;
	for(int i = 1 ; i <= B ; ++ i)  merge(EB[i].u, EB[i].v, 1) ;
	int costA = 0 , costB = EB[B] .w , res = inf ;
	
	while(top && tot >= K)  res = min(res , costA+costB) , erase_op() , costB = EB[top].w ;
	if(tot >= K)  res = min(res , costA+costB) ;
	for(int i = 1 ; i <= A ; ++ i) 
	{
		merge(EA[i].u, EA[i].v, 0) , costA = EA[i].w ;
		while(top && tot >= K)  res = min(res , costA+costB) , erase_op() , costB = EB[top].w ;
		if(tot >= K)  res = min(res , costA+costB) ;
	}
	if(res == inf)  cout << -1 << '\n' ;
	else  cout << res << '\n' ;
	
	return 0 ;
}

signed main()
{
//	freopen("phoneplans2.in" , "r" , stdin) ;
//	freopen("phoneplans.out" , "w" , stdout) ;
	
	cin .tie(0) -> sync_with_stdio(0) ;
	
//	system("fc .out .ans") ;
	
//	int t = 0 ;  cin >> t ;  while(t --)  solve() ;
	
//	while(!solve()) ;
	
	solve() ;
	
	return 0 ;
}

/* 
>
> 「我看见天空在哭泣」
>
> 「我听闻有你的声音」
>
> 「我嗅到思念在荆棘中盛开」
>
> 「我从日落的方向走来」
>
> 「大地和玫红是你的温床」
>
> 「霜雪与残阳是你的浓妆」
>
> 「我会把希望织成飞舞的木棉花」
>
> 「直到岩石铭记花香」
>
> 「哭泣的人儿啊」
>
> 「请你轻轻闭上双眼」
>
> 「待到黄昏落幕在至暗的时代」
>
> 「我将应许你朝霞与蓝天」
>
> :::align{right}
> ——引自《我不是戏神》安魂摇
> :::
*/
```

:::
