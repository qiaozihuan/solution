验题人前来分享超长不小常数勾八怪做法。

考虑将期望的计算分到每个点上，即，答案可以表示成 $ans = \sum_i x_i\times p_i$，其中 $x_i\in\{0,1\}$ 表示如果走到点 $i$ 下一轮开始之前会不会使用技能，而 $p_i$ 表示走到点 $i$ 的概率。

概率是好算的，我们只需要考虑怎么计算出走到点 $i$ 之后下一轮要不要看。

观察题目，发现当我在一个点下一轮开始前使用了技能的时候，相当于在这个点的子树里重新进行与原问题完全相同的一个游戏。

证明一个结论：如果在某一轮开始时，A 可以确定下一步 B 不会走到叶子，那么 A 一定不会使用技能。

这个是简单的，技能的目的就是确定 $B$ 在哪个子树里，如果把这次使用的技能放在下次，A 一定不会直接输掉，同时还可以获得关于 B 更详细的信息，是不劣的。

接着思考使用一次技能会给 A 造成什么影响，由于他了解树的结构，所以当且仅当：

- 存在多个点，A 无法决策 B 处于其中哪个。
- 且下一轮游戏后，B 处于的这些点中，会导致游戏结束的不止一个。（换言之，这些点里不止一个点是某个叶子的父亲）

此时为了最大化概率，会使用技能。

否则下一轮会使游戏结束的 B 的位置 A 是可以确定的，就没有使用技能的必要。

考虑怎么实现。

根据上述描述，对于当前需要决策的点 $i$，我们找到他深度最深的被看过的祖先 $j$，不难发现只需要考虑 $j$ 这颗子树对 $i$ 的影响。

那么在 B 走到 $i$ 下一轮开始之前会看当：

- $i$ 是某个叶子的父亲且在 $j$ 的子树内存在一个与 $i$ 深度相同的另一个点，这个点也是某个叶子的父亲。
- 或者当 $j$ 子树内存在另一个与 $i$ 深度相同的点 $x$，且我判断出在 $x$ 要去看。

我们只需要分别判断这两个条件即可。

对于第一个条件，考虑对每个深度的且是叶子父亲的点暴力扫描，发现对于每个点，我需要的只是扫描过程中 dfn 序和他最接近的两个点，这个部分是线性的。

求出最深的被看过的祖先，只需要做一个线段树上的区间覆盖即可。

对于第二个条件，考虑进行一个 BFS，在处理完当前深度的所有点之后，再扫描一遍即可，可以使用 BIT 实现，这里要是换成线段树可能会比较卡常。

总体复杂度 $O(n\log n)$。

```cpp
#include "bits/stdc++.h"
#define f(i ,m ,n ,x) for (int i = (m) ,i##END = (n) ; i <= i##END ; i += (x))

const int N = 1e6 + 25 ,mod = 1e9 + 7 ;
int n ,head[N] ,tot ,dep[N] ,dfn[N] ,siz[N] ,lft[N] ,rt[N] ,res[N] ,sum[N] ,p[N] ; 
bool isleaf[N] ,vis[N] ,vis2[N] ;
struct Edge { int to ,nxt ;} e[N << 1] ;
std :: basic_string < int > buc[N] ,buc2[N] ; 

class SegmentTree {
private :
	%:define ls ((cur) << 1)
	%:define rs ((cur) << 1 | 1)
	%:define mid ((l) + (r) >> 1)	
	
	int ans[N << 2] ,cov[N << 2] ;
	
	inline void Pushdown (int cur) {
		if (!cov[cur]) return ;
		cov[ls] = cov[rs] = ans[ls] = ans[rs] = cov[cur] ;
		return cov[cur] = 0 ,void () ;
	}
public :
	inline void Modify (int cur ,int l ,int r ,int nowl ,int nowr ,int x) {
		if (nowl > nowr) return ;		
		if (nowl <= l && nowr >= r) 
			return ans[cur] = cov[cur] = x ,void () ;
		Pushdown (cur) ;
		if (nowl <= mid) Modify (ls ,l ,mid ,nowl ,nowr ,x) ;
		if (nowr > mid) Modify (rs ,mid + 1 ,r ,nowl ,nowr ,x) ;
	}
	
	inline int Query (int cur ,int l ,int r ,int pos) {
		if (l == r) return ans[cur] ;
		Pushdown (cur) ;
		if (pos <= mid) return Query (ls ,l ,mid ,pos) ;
		else return Query (rs ,mid + 1 ,r ,pos) ;
	}
} sgt ;

class Bit {
private :
    %:define lowbit(x) ((x) & (-(x)))
    int ans[N] ;
    inline void Update (int x ,int v) 
    { f (i ,x ,n ,lowbit (i)) ans[i] += v ;}
public :
    inline void Modify (int l ,int v) 
    { return Update (l ,v) ;}

    inline int Que (int x) {
        int res = 0 ;
        for (int i = x ; i ; i -= lowbit (i))
            res += ans[i] ; return res ;
    }

    inline int Query (int l ,int r)
    { return Que (r) - Que (l - 1) ;}
} bit ;

signed main (void) {
	std :: ios :: sync_with_stdio (false) ,
	std :: cin.tie (nullptr) ,std :: cout.tie (nullptr) ;
	
	auto Qpow = [] (int bs ,int p = mod - 2) -> int {
		int ans = 1 ; 
		for (; p ; p >>= 1 ,bs = 1ll* bs * bs % mod)
			(p & 1) && (ans = 1ll* ans * bs % mod) ;
		return ans ;
	} ;
	//std :: cerr << Qpow (6) * 5 % mod << '\n' ;
	
	auto Add = [] (int u ,int v) -> void {
		e[++tot] = (Edge){v ,head[u]} ;
		return head[u] = tot ,void () ;
	} ;
	
	std :: cin >> n ; f (i ,1 ,n - 1 ,1) {
		int u ,v ; std :: cin >> u >> v ;
		Add (u ,v) ,Add (v ,u) ;
	}
	
	std :: fill (isleaf + 1 ,isleaf + n + 1 ,true) ;
	auto Dfs = [] (auto &&self ,int cur ,int fa) -> void {
		static int cnt = 0 ; dfn[cur] = ++cnt ;
		dep[cur] = dep[fa] + 1 ; buc2[dep[cur]] += cur ;
		siz[cur] = 1 ; for (int i = head[cur] ; i ; i = e[i].nxt) {
			int nex = e[i].to ;
			if (nex == fa) continue ;
			isleaf[cur] = false ;
			self (self ,nex ,cur) ;
			siz[cur] += siz[nex] ;
			if (isleaf[nex] && !vis[cur]) 
				vis[cur] = true ,buc[dep[cur]] += cur ;
		} 
	} ; Dfs (Dfs ,1 ,0) ;
	
	__builtin_memset (rt ,0x3f ,sizeof (int) * (n + 1)) ;
	f (i ,1 ,*std :: max_element (dep + 1 ,dep + n + 1) ,1)
		for (int pos = 1 ; pos < buc[i].size () ; pos++)
			rt[buc[i][pos - 1]] = buc[i][pos] ,lft[buc[i][pos]] = buc[i][pos - 1] ;
	//std :: cerr << lft[8] << ' ' << rt[8] << '\n' ;
	
	auto Judge = [] (int x ,int l ,int r) -> bool 
	{ return x >= l && x <= r ;} ;

	[&] (void) -> void {
		std :: queue < int > q ;
		q.emplace (p[1] = 1) ; int las = 1 ;
		while (!q.empty ()) {
			int cur = q.front () ; q.pop () ;
			//std :: cerr << "lzkkk " << cur << ' ' << las << '\n' ;
			if (dep[cur] != las) {
				//std :: cout << dep[cur] << ' ' << las << ' ' << vis2[cur] << '\n' ;
				for (auto j : buc2[las]) {
					int anc = sgt.Query (1 ,1 ,n ,dfn[j]) ;
					(!anc) && (anc = 1) ;
					if (bit.Query (dfn[anc] ,dfn[anc] + siz[anc] - 1)) vis2[j] = true ;
				}
				for (auto j : buc2[las]) if (vis2[j])
					sgt.Modify (1 ,1 ,n ,dfn[j] + 1 ,dfn[j] + siz[j] - 1 ,j) ;
				for (auto j : buc2[las]) bit.Modify (dfn[j] ,-(bit.Que (dfn[j]))) ;
				las = dep[cur] ;
				//for (auto j : buc2[las]) if (!isleaf[j]) (sum[las] += p[j]) %= mod ;
			}
			int anc = sgt.Query (1 ,1 ,n ,dfn[cur]) ;
			//std :: cerr << "lzk " << cur << ' ' << anc << ' ' ;
			if (!anc && (rt[cur] <= n || lft[cur])) 
				vis2[cur] = true ;//,(sum[dep[cur]] += p[cur]) %= mod ,
				//std :: cerr << "lzk " << cur << '\n'  ;
			if (anc && ((rt[cur] <= n && Judge (dfn[rt[cur]] ,dfn[anc] ,dfn[anc] + siz[anc] - 1))
			|| (lft[cur] && Judge (dfn[lft[cur]] ,dfn[anc] ,dfn[anc] + siz[anc] - 1)))) 
				vis2[cur] = true ;//,(sum[dep[cur]] += p[cur]) %= mod ,std :: cerr << "lzk " << cur << '\n' ;
			if (vis2[cur]) bit.Modify (dfn[cur] ,1) ;
			//std :: cerr << dep[cur] << ' ' << vis2[dep[cur]] << '\n' ;
			int cnt = 0 ; for (int i = head[cur] ; i ; i = e[i].nxt) {
				int nex = e[i].to ;
				if (dep[nex] < dep[cur]) continue ;
				cnt++ ;
			} 
            
            int inv = Qpow (cnt) ; for (int i = head[cur] ; i ; i = e[i].nxt) {
				int nex = e[i].to ;
				if (dep[nex] < dep[cur] || isleaf[nex]) continue ;
				//std :: cerr << cur << ' ' << nex << ' ' << p[cur] << ' ' << cnt << '\n' ;
				p[nex] = 1ll * p[cur] * inv % mod ;
				q.emplace (nex) ;
			}
		}
	} () ;
	
	//f (i ,1 ,n ,1) std :: cout << vis2[i] << '\n' ;
	int ans = 0 ; f (i ,1 ,n ,1)
		(ans += vis2[i] * p[i]) %= mod ;
	std :: cout << ans << '\n' ;
	return 0 ;
}
```
