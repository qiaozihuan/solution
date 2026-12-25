为啥看不懂题解啊&#x1F628;。

为了方便以下所有 dp 转移均写成直接赋值的形式而非取最大值。

很明显的观察是祖先边只能在后代边之后删掉，所以考虑 $dp_{u,t}$ 表示以 $u$ 为根的子树，最后一个收获果汁的天数是 $t$ 的方案数。

转移考虑 $u$ 这个点被不被收获：
$$
dp_{u,t}=\displaystyle\sum_{v\in son_u}\max_{p\le t}dp_{v,p}
$$

$$
dp_{u,d_u}=w_u+\sum_{v\in son_u}\max_{p\le d_u}dp_{v,p}
$$

额主播主播，你的第一个式子是不是没办法保证最后一个取的天数恰好是 $t$ 啊&#x1F605;。

不过没有关系，因为发现第一个式子实际最后一个收获果汁的天数只会小于等于 $t$，所以这样转移之后只会相对正确答案更劣，同时最优答案一定能被算到，所以不会影响最终结果。

考虑使用前缀和优化这个 dp，令 $g_{u,t}=\displaystyle\max_{p\le t}dp_{u,p}$。

那么有：

$$
dp_{u,t}=\displaystyle\sum_{v\in son_u}g_{v,t}
$$

$$
dp_{u,d_u}=w_u+\sum_{v\in son_u}g_{v,d_u}
$$

优化之后可以得到 $O(n^2)$ 的做法&#x1F624;，但是你发现 $dp_{u}$ 的含义是“恰好”不好优化&#x1F621;。

考虑我们最终其实只需要知道 $g_{1,k}$，所以考虑能不能直接用 $g$ 往 $g$ 转移。

于是发现：

$$
g_{u,t}=\displaystyle\sum_{v\in son_u}g_{v,t}
$$

$$
g_{u,t}=[t\ge d_u](w_u+\sum_{v\in son_u}g_{v,d_u})
$$

相当于 $g_u$ 是所有的 $g_v$ 做一个对位加，然后后缀取 max&#x1F62F;。

同时注意到 $g_u$ 非平凡值的位置是 $O(\text{size})$ 的，即写成函数后有 $O(\text{size})$ 个拐点。

于是考虑用 map 维护 $g$ 的差分数组，差分数组值非 $0$ 的地方只有 $O(\text{size})$ 个，且仍然满足对位加的特性&#x1F607;。

合并两个差分数组直接启发式合并就可以使用一个 $\log$ 的代价做好。

然后考虑后缀取 max 操作，体现在函数上是将 $d_u$ 处的值单点拔高 $w_u$（显然体现在差分数组就是 $+w_u$），然后将后面低于这个点的地方全部推平。

这个考虑直接暴力修改差分数组&#x1F636;   ，如果这个位置被推平就直接抹去，否则更新一下差分的值即可&#x1F634;，由于一个点只会进入一次至多被抹平一次，所以均摊 $O(n)$。

总体复杂度 $O(n\log n\log k)$&#x1F60B;。

```cpp
#include "bits/stdc++.h"
#define f(i ,m ,n ,x) for (int i = (m) ,i##end = (n) ; i <= i##end ; i += (x))

using i64 = long long ;
const int N = 1e5 + 77 ;
std :: map < int ,i64 > dp[N] ; 
std :: vector < int > adj[N] ;
int n ,m ,k ,d[N] ,id[N] ; i64 val[N] ;

signed main (void) {
	//freopen ("magic.in" ,"r" ,stdin) ;
	//freopen ("magic.out" ,"w" ,stdout) ;
	std :: ios_base :: sync_with_stdio (false) ,
	std :: cin.tie (nullptr) ,std :: cout.tie (nullptr) ;
	
	std :: cin >> n >> m >> k ;
	f (i ,2 ,n ,1) { int x ; std :: cin >> x ,adj[x].emplace_back (i) ;}
	f (i ,1 ,m ,1) {
		int x ; std :: cin >> x ; 
		std :: cin >> d[x] >> val[x] ;
	}
	
	std :: iota (id + 1 ,id + n + 1 ,1) ;
	
	auto Merge = [] (int u ,int v) {
		if (dp[id[u]].size () < dp[id[v]].size ()) std :: swap (id[u] ,id[v]) ;
		for (auto it = dp[id[v]].begin () ; it != dp[id[v]].end () ; it++)
			dp[id[u]][it -> first] += it -> second ;
		return dp[id[v]].clear () ,id[u] ;		
	} ;
	
	auto Dfs = [&] (auto &&self ,int cur) -> void {
		for (auto nex : adj[cur])
			self (self ,nex) ,id[cur] = Merge (cur ,nex) ;
		if (!val[cur]) return ;
		
		dp[id[cur]][d[cur]] += val[cur] ;
		for (auto it = dp[id[cur]].upper_bound (d[cur]) ,it2 = it ; it != dp[id[cur]].end () ;) {
			if (val[cur] >= it -> second)
				val[cur] -= it -> second ,it2 = it++ ,dp[id[cur]].erase (it2) ;
			else { it -> second -= val[cur] ; break ;}
		}
	} ;
	
	Dfs (Dfs ,1) ; i64 ans = 0 ;
	for (auto it = dp[id[1]].begin () ; it != dp[id[1]].end () ; it++) ans += it -> second ;
	std :: cout << ans << '\n' ;
}

```
