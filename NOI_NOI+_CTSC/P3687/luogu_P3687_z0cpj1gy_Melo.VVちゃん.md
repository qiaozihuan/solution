先考虑在树上怎么做，一条边既可以在环上又可以不在环上不好做，考虑将问题改变为每条边必须在一个环上，但是如果一条边所在环长是 $2$（即有重边）那么最终方案中钦定他不在任何环中（即忽略这条重边），这样转化之后答案显然不变。

发现如果在 $u,v$ 两点之间连了一条非树边，会使得 $u\to\text{lca},y\to\text{lca}$ 所包含的边变得都在环上。

于是考虑在 $\text{lca}$ 处计算贡献，即在点 $i$ 处处理完所有 $\text{lca}$ 是 $i$ 的环，发现对于点 $i$ 和其儿子 $j$，$j$ 的子树中必然存在一条链还没有处在任何环中（我们至少可以确定 $i\to j$ 这条边是当前不在环中的），那么具有 $3$ 种决策：

- 继续往 $i$ 的父亲上传链，不难发现**一个点至多往父亲上传一条链**，不然 $i$ 到父亲这条边一定被覆盖了超过一次，直接倒闭。
- 将两个不同儿子上传上来的链的链底连接，形成一个环。
- 将某个儿子上传上来的链的链底和 $i$ 连接，形成一个环。

上述决策显然可以保证我们在 $i$ 处处理且仅处理完了所有 $\text{lca}$ 是 $i$ 的环。

发现决策和儿子子树根本就没关系，因为我们只关心有几条从儿子传上来的链，同时这个数量必定等于儿子数，于是直接设 $dp_{i}$ 表示处理完了所有 $\text{lca}$ 在 $i$ 子树中的环的方案数，转移如下：
- 首先计算 $\text{coef}=\displaystyle\prod_{j=son_i}dp_j$，因为儿子子树的任何方案对当前点造不成任何影响，所以在接下来的任何转移中直接乘上这个系数即可。
- 如果点 $i$ 往父亲处上传了一条链，那么我们只需要枚举其他的链中有几条是直接和 $i$ 连起来的，剩下的就是两两配对的，这部分的方案是 $\text{coef}\times{\text{num}\choose1}\times(\displaystyle\sum_{k\equiv\text{num}-1\pmod2}^{k\in[0,\text{num}-1]}{\text{num}-1\choose k}\times g_{\text{num}-1-k})$。其中 $\text{num}$ 表示儿子数，$g_y$ 表示 $y$ 个不同的物品两两配对的方案数，显然满足递推式 $g_{2x}=g_{2x-2}\times(2x-1)$。
- 如果点 $i$ 没有往父亲上传链转移也基本相同，方案是 $\text{coef}\times(\displaystyle\sum_{k\equiv\text{num}\pmod2}^{k\in[0,\text{num}]}{\text{num}\choose k}\times g_{\text{num}-k})$。

需要注意根节点不能再往上上传链，必须全都连接成环。

接下来考虑原图不是树怎么做，先判断一下如果有的边在大于一个环中就直接倒闭，否则把所有的在环中的边去掉会形成一个森林，每棵树的方案之积就是答案。

判断边在不在环中可以对于原图搞出随便一棵 dfs 搜索树，发现非树边必定在环上，树边可以通过树上差分计算是否被环覆盖，由于 dfs 搜索树只有返祖边，所以树上差分需要的 $\text{lca}$ 是可以 $O(1)$ 知道的，总体复杂度线性。

```cpp
#include "bits/stdc++.h"
#define f(i ,m ,n ,x) for (int i = (m) ,i##END = (n) ; i <= i##END ; i += (x))
#define f_(i ,m ,n ,x) for (int i = (m) ,i##END = (n) ; i >= i##END ; i -= (x))

const int N = 1e6 + 25 ,mod = 998244353 ;
int n ,m ,head[N] ,tot ,dp[N] ,fac[N] ,ifac[N] ,coef[N] ,dep[N] ;
int ohead[N] ,otot ,c[N] ;
struct Edge { int to ,nxt ,val ;} e[N << 1] ,oe[N << 1] ;
std :: vector < int > vec[N] ;

int main (void) {
	std :: ios :: sync_with_stdio (false) ,
	std :: cin.tie (nullptr) ,std :: cout.tie (nullptr) ;

	fac[0] = 1 ; f (i ,1 ,N - 25 ,1) fac[i] = 1ll * fac[i - 1] * i % mod ;
	ifac[N - 25] = [] (int bs = fac[N - 25] ,int p = mod - 2) -> int {
		int ans = 1 ; 
		for (; p ; p >>= 1 ,bs = 1ll * bs * bs % mod)
			(p & 1) && (ans = 1ll * ans * bs % mod) ;
		return ans ;
	} () ;
	f_ (i ,N - 26 ,0 ,1) ifac[i] = 1ll * ifac[i + 1] * (i + 1) % mod ;

	coef[0] = 1 ; f (i ,2 ,N - 25 ,2) coef[i] = 1ll * coef[i - 2] * (i - 1) % mod ; 

	auto C = [] (int n ,int m) -> int {
		if (n < m) return 0 ;
		return 1ll * fac[n] * ifac[m] % mod * ifac[n - m] % mod ;
	} ;

	auto oAdd = [] (int u ,int v) -> void
	{ oe[++otot] = {v ,ohead[u]} ,ohead[u] = otot ,void () ;} ;

	auto Add = [] (int u ,int v) -> void
	{ e[++tot] = {v ,head[u]} ,head[u] = tot ,void () ;} ;
 
	auto PreWork = [&oAdd] (auto &&self ,int cur ,int dad) -> void {
		dep[cur] = dep[dad] + 1 ;
		for (auto nex : vec[cur]) {
			if (dep[nex]) {
				if (dep[nex] < dep[cur] - 1) c[cur]++ ,c[nex]-- ;
				continue ;
			} oAdd (cur ,nex) ,self (self ,nex ,cur) ;
		}
	} ;

	auto Solve = [&Add] (auto &&self ,int cur ,int dad) -> void {
		for (int i = ohead[cur] ; i ; i = oe[i].nxt) {
			int nex = oe[i].to ;
			self (self ,nex ,cur) ,c[cur] += c[nex] ;
		} if (!c[cur] && dad) Add (dad ,cur) ,Add (cur ,dad) ;
	} ;

	auto Dfs = [&C] (auto &&self ,int cur ,int dad) -> void {
		int son = 0 ,mul = 1 ;
		for (int i = head[cur] ; i ; i = e[i].nxt) {
			int nex = e[i].to ;
			if (nex == dad) continue ;
			self (self ,nex ,cur) ,mul = 1ll * mul * dp[nex] % mod ,son++ ;
		}

		f_ (i ,son ,0 ,2) 
			(dp[cur] += 1ll * mul * C (son ,i) 
			% mod * coef[son - i] % mod) %= mod ;
		if (!dad) return ;
		f_ (i ,son - 1 ,0 ,2)
			(dp[cur] += 1ll * son * mul % mod 
			* C (son - 1 ,i) % mod * coef[son - 1 - i] % mod) %= mod ;
	} ;

	int T ; std :: cin >> T ; while (T --> 0) {
        __builtin_memset (dep ,0 ,sizeof (int) * (n + 1)) ,
        __builtin_memset (head ,0 ,sizeof (int) * (n + 1)) ,
        __builtin_memset (ohead ,0 ,sizeof (int) * (n + 1)) ,
        __builtin_memset (dp ,0 ,sizeof (int) * (n + 1)) ,
        __builtin_memset (c ,0 ,sizeof (int) * (n + 1)) ,
        tot = otot = 0 ; f (i ,1 ,n ,1) vec[i].clear () ;
        
		std :: cin >> n >> m ; f (i ,1 ,m ,1) {
			int u ,v ; std :: cin >> u >> v ,
			vec[u].emplace_back (v) ,vec[v].emplace_back (u) ;
        }

		PreWork (PreWork ,1 ,0) ,Solve (Solve ,1 ,0) ;
		bool flag (false) ; f (i ,1 ,n ,1) if (c[i] > 1)
		{ flag = true ,std :: cout << "0\n" ; break ;}
		if (flag) continue ;

		int ans = 1 ; f (i ,1 ,n ,1) if (!dp[i])
			Dfs (Dfs ,i ,0) ,ans = 1ll * ans * dp[i] % mod ;
		std :: cout << ans << '\n' ;
	}
	return 0 ;
}
```
