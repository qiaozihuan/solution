定义：

- 设添加边为 $(u,v)$。
- 记路径 $P$ 表示原树上的路径 $u\rightsquigarrow v$。
- 设选取的起点为 $s$，最后走到的终点为 $t$。
- 记路径 $Q$ 表示原树上的路径 $s\rightsquigarrow t$。
- 记 $|P|$ 表示一条路径 $P$ 的长度（所经过的边数）。
- 记 $\text{cost}$ 表示某个状态的最小代价。

手玩可以发现一个显然的结论，不加边的时候树的代价为 $\text{cost}=2(N-1)-|Q|$。取 $Q$ 为直径时最优。

考虑到加入边 $(u,v)$ 后会变成基环树。边 $(u,v)$ 需要用到，不然就相当于没有加入。

有两种情况需要分讨：

- 没有用到所有环边。即走过的边仍然是树。
- 用到了所有的环边。

---

第一种情况。

考虑到有一条环边 $(x,y)$ 没有走，断掉它，原树变成两部分。新加的边需要连接这两部分。

考虑到我们希望让 $|Q|$ 尽可能的大。不妨令两部分的直径分别是 $d_1,d_2$。那么可以让 $u,v$ 分别成为两直径的任意一个端点，此时得到一个 $|Q|=d_1+d_2+1$ 的构造，显然最优。

此情况代价为 $\text{cost}=2(N-1)-(d_1+d_2+1)$。

---

第二种情况。

断掉所有环边之后形成了若干个子树状物。

有 $s,t$ 必须在同一个子树内部，否则走了两次的环边完全可以断掉变成第一种情况。

所以这个代价是 $\text{cost}=2(N-1)-(|P|+|Q|+1)$。

有结论是 $P,Q$ 必须交且仅交在一个点。

:::info[证明]{open}
因为 $s,t$ 在同一子树内，所以 $P,Q$ 一定没有共边。

可以证明如果 $P,Q$ 不共点，则第一种情况更优。

考虑断掉 $P$ 走到 $Q$ 路径上的某条边，分成两个部分，有 $d_1\geq|P|$ 与 $d_2\geq|Q|$，那么显然有

$$
2(N-1)-(d_1+d_2+1)\leq 2(N-1)-(|P|+|Q|+1)
$$

证毕。
:::

于是可以枚举这个点，然后 $P\cup Q$ 一定是从这个点出发的四条路径的并。记该点出发最大的四条路径长度分别是 $p_1,p_2,p_3,p_4$（如果不存在四条路径则记为 $0$），那么答案为

$$
\text{cost}=2(N-1)-(p_1+p_2+p_3+p_4)
$$

---

最后剩下的只有树形 DP 求子树直径、子树补的直径、子树高度、子树补的高度了。

首先求出 $\text{high,subdiam}$（子树高度 与 子树直径）。

这里子树直径是 *儿子的子树直径* 和 *最大的两个儿子的子树高度之和* 取最大值。

然后考虑求解 $\text{comhigh,comdiam}$（子树补的高度 与 子树补的直径）。

- $\text{comhigh}(v)$ 是 $\text{comhigh}(u)+1$ 与 $\displaystyle\max_{w\in{\text{son}(u)\setminus\lbrace v\rbrace}}\lbrace\text{high}(w)+2\rbrace$ 取最大值。
- $\text{comdiam}(v)$ 是 $\text{comdiam}(u)$ 与 *最大的两个其他儿子子树的高度之和* 取最大值。

---

代码比较好写。`multiset` 食用更佳。当然也可以用前后缀的东西做到 $\mathcal O(n)$。

注意统计第一种情况的时候不要把根节点和其~~父节点~~之间的边当成可以断掉的边。

:::success[代码]

```cpp
/*

Start Code At <DATETIME> .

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
const int inf = 1e9 + 7 ;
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


vector<int> vt[MN] ;
int n , ans , hight[MN] , subdiam[MN] , comhight[MN] , comdiam[MN] ;

inline void totooo (array<int,2> &tmp , int x) {  // 更新前两大子树高度
	array<int,2> v = tmp ;
	tmp = max(tmp, array<int,2>{x,v[0]}) ;
	tmp = max(tmp, array<int,2>{v[0],x}) ;
}

inline void dfs1 (int u, int f) { // 先求出 high 与 subdiam
	array<int,2> tmp = {0,0} ;
	for(auto v : vt[u])  if(v != f) {
		dfs1(v,u) ;
		hight[u] = max(hight[u], hight[v]+1) ;
		subdiam[u] = max(subdiam[u], subdiam[v]) ;
		totooo(tmp, hight[v]+1) ;
	}
	subdiam[u] = max(subdiam[u], tmp[0]+tmp[1]) ;
}
#define chkmax(x, y)  x = max(x , y)
#define chkmin(x, y)  x = min(x , y)

inline void totooo (array<int,4> &tmp , int x) { // 更新前四大路径长度
	array<int,4> v = tmp ;
	tmp = max(tmp, array<int,4>{x,v[0],v[1],v[2]}) ;
	tmp = max(tmp, array<int,4>{v[0],x,v[1],v[2]}) ;
	tmp = max(tmp, array<int,4>{v[0],v[1],x,v[2]}) ;
	tmp = max(tmp, array<int,4>{v[0],v[1],v[2],x}) ;
}

inline void dfs2 (int u , int f) { // 再求出 comhigh,comdiam
	array<int,4> tmp = {0,0,0,0} ;
	multiset<int> hig , dia ;
	dia .insert(comdiam[u]) ;
	hig .insert(comhight[u]) ;
	totooo(tmp, comhight[u]) ;
	for(auto v : vt[u])  if(v != f) {
		dia .insert(subdiam[v]) ;
		hig .insert(hight[v]+1) ;
		totooo(tmp, hight[v]+1) ;
	}
	ans = min(ans , 2*n-1-(tmp[0]+tmp[1]+tmp[2]+tmp[3])) ;
	for(auto v : vt[u])  if(v != f) {
		dia .erase(dia .find(subdiam[v])) ;
		hig .erase(hig .find(hight[v]+1)) ;
		comhight[v] = *prev(hig.end())+1 ;
		comdiam[v] = *prev(dia.end()) ;
		if(hig .size() > 1) {
			chkmax(comdiam[v] , *prev(prev(hig.end()))+*prev(hig.end())) ;
		}
		dia .insert(subdiam[v]) ;
		hig .insert(hight[v]+1) ;
	}
	for(auto v : vt[u])  if(v != f)  dfs2(v,u) ;
}

inline bool solve()
{
	for(int i = 1 ; i <= n ; ++ i)  vt[i] .clear() , hight[i] = subdiam[i] = comhight[i] = comdiam[i] = 0 ;
	
	cin >> n ;
	for(int i = 1 , u , v ; i < n ; ++ i) {
		cin >> u >> v , vt[u].push_back(v) , vt[v].push_back(u) ;
	}
	ans = 2*n-2 , dfs1(1,0) , dfs2(1,0) ;
	for(int i = 2 ; i <= n ; ++ i)  ans = min(ans , 2*n-3-subdiam[i]-comdiam[i]) ;
	cout << ans << '\n' ;
	
	return 0 ;
}

signed main()
{
//	freopen(".in" , "r" , stdin) ;
//	freopen(".out" , "w" , stdout) ;
	
	cin .tie(0) -> sync_with_stdio(0) ;
	
//	system("fc .out .ans") ;
	
	int __T_ ;  cin >> __T_ ;  while(__T_ --)  solve() ;
	
//	while(!solve()) ;
	
//	solve() ;
	
	return 0 ;
}
```

:::
