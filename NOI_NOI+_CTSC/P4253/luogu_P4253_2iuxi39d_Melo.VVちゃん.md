不用动脑子的做法。

观察一个合理的点灯顺序，发现是对于一个点，每次不停的走到他的一个未点亮的儿子，类似递归的点亮儿子子树，然后走到另一个儿子继续，整颗子树点亮完之后，如果父亲还没有点亮就点亮父亲。

那么对于任意一个点的子树考察他是怎么被点亮的：

- 如果根是第一个被点亮的，那么点亮完之后会点亮其中一个儿子并进入其子树，然后对另一个儿子进行相同操作。
- 否则（不妨假设第一个点亮的点在左儿子中），显然是把左儿子点亮完之后，点亮根，再点亮右儿子以及右儿子子树。

那么显然有一个 $O(\text{maxdep}\times n)$ 的 dp 是设 $\text{dp}_{i,0/1,j}$ 表示把以 $i$ 为根的子树全部点亮，$i$ 是或不是第一个点亮的，点亮完之后停留在深度是 $j$ 的点的最少花费（根节点深度为 $0$）。

转移方程是：

$$
\begin{cases}
\text{dp}_{i,0,j}=\min(\text{vl}\times a_{\text{ls}}+\text{dp}_{\text{ls},0,k}+(k+\text{vr}-\text{dep}_{i})\times a_{\text{rs}}+\text{dp}_{\text{rs},0,j},
\text{vr}\times a_{\text{rs}}+\text{dp}_{\text{rs},0,k}+(k+\text{vl}-\text{dep}_{i})\times a_{\text{ls}}+\text{dp}_{\text{ls},0,j}) \\

\text{dp}_{i,1,j}=\min (\text{dp}_{\text{ls},1,k}+(k-\text{dep}_i)\times a_i +\text{vr}\times a_{\text{rs}}+\text{dp}_{\text{rs},0,j},
\text{dp}_{\text{rs},1,k}+(k-\text{dep}_i)\times a_i +\text{vl}\times a_{\text{ls}}+\text{dp}_{\text{ls},0,j}) \\
\end{cases}
$$

其中 $\text{ls},\text{rs}$ 分别表示点 $i$ 的左右儿子，$\text{vl},\text{vr}$ 表示连接左右儿子的边权，$\text{dep}$ 表示节点深度。

但是发现每个点在完全二叉树上的祖先个数是 $O(\log)$ 的，所以可以开 vector 去维护 dp 数组，复杂度是对的。

现在 dp 显然是 $O(n^2)$ 的，因为可以看作任意一组点对都在 LCA 处被计算了一次。

但是观察上面两个转移方程，发现左右儿子第三维下标互不影响，以式子 $\text{vl}\times a_{\text{ls}}+\text{dp}_{\text{ls},0,k}+(k+\text{vr}-\text{dep}_{i})\times a_{\text{rs}}+\text{dp}_{\text{rs},0,j}$ 为例，可以直接拆开变成 $\text{vl}\times a_{\text{ls}}+\text{dp}_{\text{ls},0,k}+k\times a_{\text{rs}}+(\text{vr}-\text{dep}_{i})\times a_{\text{rs}}+\text{dp}_{\text{rs},0,j}$，所以只要对于每一个点 $u$，维护 $\text{dp}_{u,0,k}+k\times a_v$ 的最小值即可，其中 $v$ 是 $u$ 的兄弟节点，$dp_{u,1}$ 可以进行类似的维护。

那么复杂度就降低为 $O(n\log n)$，可能需要结合哈希表，可以通过本题，写的时候需要特判叶子和只有一个儿子的情况。

```cpp
#include "bits/stdc++.h"
#include "ext/pb_ds/assoc_container.hpp"
#include "ext/pb_ds/hash_policy.hpp"
#define int long long 
#define f(i ,m ,n ,x) for (int i = (m) ,i##END = (n) ; i <= i##END ; i += (x))

std :: mt19937_64 rnd 
(std :: chrono :: system_clock :: now ().time_since_epoch ().count ()) ;
class HashFunc {
private :
	using ull = unsigned long long ;
public :
	ull operator () (ull x) const {
		static const int a = rnd () ,b = rnd () ,c = rnd () ;
		x += a ,x = (x ^ x >> 30) * b ,
		x = (x ^ x >> 27) * c ;
		return x ^ x >> 31 ;
	}
} ;

const int N = 2e5 + 25 ,INF = 2e16 ;
int n ,a[N] ,dep[N] ,min[N][2] ;
std :: vector < std :: pair < int ,int > > dp[N][2] ; 
std :: pair < int ,int > ls[N] ,rs[N] ;
__gnu_pbds :: gp_hash_table < int ,bool ,HashFunc > vis ;
__gnu_pbds :: gp_hash_table < int ,int ,HashFunc > V ;

signed main (void) {
	std :: ios :: sync_with_stdio (false) ,
	std :: cin.tie (nullptr) ,std :: cout.tie (nullptr) ;

	std :: cin >> n ;
	f (i ,1 ,n ,1) std :: cin >> a[i] ;
	dep[1] = 0 ; f (i ,1 ,n - 1 ,1) {
		int j = i + 1 ,b ; std :: cin >> b ; 
		if (j & 1) rs[j >> 1] = {j ,b} ;
		else ls[j >> 1] = {j ,b} ;
		dep[j] = dep[j >> 1] + b ;
	}

	f (i ,1 ,n ,1) min[i][0] = min[i][1] = INF ;
	auto Dfs = [] (auto &&self ,int cur) -> void {
		if (!ls[cur].first) {
			dp[cur][0].emplace_back (dep[cur] ,0) ;

			int dad = cur >> 1 ; if (dad) {
				int bro = 0 ;
				if (cur == rs[dad].first) bro = ls[dad].first ;
				else bro = rs[dad].first ;
				if (bro) for (auto [x ,y] : dp[cur][0])
					min[cur][0] = std :: min (min[cur][0] ,y + x * a[bro]) ;
			}

			for (auto [x ,y] : dp[cur][0])
				min[cur][1] = std :: min (min[cur][1] ,y + x * a[dad]) ;
			for (auto [x ,y] : dp[cur][1])
				min[cur][1] = std :: min (min[cur][1] ,y + x * a[dad]) ;

			return ;
		}

		self (self ,ls[cur].first) ;
		if (rs[cur].first) self (self ,rs[cur].first) ;

		if (!rs[cur].first) {
			auto [nex ,val] = ls[cur] ;

			for (auto [x ,y] : dp[nex][0])
				dp[cur][0].emplace_back (x ,y + val * a[nex]) ;
		} 

		else {
			auto [l ,vl] = ls[cur] ; auto [r ,vr] = rs[cur] ;
			static std :: vector < int > vec ; vec.clear () ;

			for (auto [x ,y] : dp[r][0])
				V[x] = vl * a[l] + min[l][0] + (vr - dep[cur]) * a[r] + y ,
				vec.emplace_back (x) ;

			for (auto [x ,y] : dp[l][0]) { 
				if (V.find (x) == V.end ()) V[x] = INF ;
				V[x] = std :: min (V[x] ,vr * a[r] + min[r][0] + (vl - dep[cur]) * a[l] + y) ,
				vec.emplace_back (x) ;
			}

			for (auto x : vec) if (vis.find (x) == vis.end ())
				dp[cur][0].emplace_back (x ,V[x]) ,vis[x] = true ;

			vis.clear () ,V.clear () ;
		}

		int dad = cur >> 1 ; if (dad) {
			int bro = 0 ;
			if (cur == rs[dad].first) bro = ls[dad].first ;
			else bro = rs[dad].first ;
			if (bro) for (auto [x ,y] : dp[cur][0])
				min[cur][0] = std :: min (min[cur][0] ,y + x * a[bro]) ;
		}

		if (!rs[cur].first) {
			auto [nex ,val] = ls[cur] ;

			static std :: vector < int > vec ; vec.clear () ;

			for (auto [x ,y] : dp[nex][0])
				V[x] = (x - dep[cur]) * a[cur] + y ,vec.emplace_back (x) ;

			for (auto [x ,y] : dp[nex][1]) {
				if (V.find (x) == V.end ()) V[x] = INF ;
				V[x] = std :: min (V[x] ,(x - dep[cur]) * a[cur] + y) ,
				vec.emplace_back (x) ;
			}

			for (auto x : vec) if (vis.find (x) == vis.end ())
				dp[cur][1].emplace_back (x ,V[x]) ,vis[x] = true ;

			vis.clear () ,V.clear () ;
		}

		else {
			auto [l ,vl] = ls[cur] ; auto [r ,vr] = rs[cur] ;

			static std :: vector < int > vec ; vec.clear () ;

			for (auto [x ,y] : dp[r][0]) {
				V[x] = min[l][1] - dep[cur] * a[cur] + vr * a[r] + y ,
				vec.emplace_back (x) ;
			}

			for (auto [x ,y] : dp[l][0]) {
				if (V.find (x) == V.end ()) V[x] = INF ;
				V[x] = std :: min (V[x] ,min[r][1] - dep[cur] * a[cur] + vl * a[l] + y) ,
				vec.emplace_back (x) ;
			}

			for (auto x : vec) if (vis.find (x) == vis.end ())
				dp[cur][1].emplace_back (x ,V[x]) ,vis[x] = true ;

			vis.clear () ,V.clear () ;
		}

		if (dad) {
			for (auto [x ,y] : dp[cur][0])
				min[cur][1] = std :: min (min[cur][1] ,y + x * a[dad]) ;
			for (auto [x ,y] : dp[cur][1])
				min[cur][1] = std :: min (min[cur][1] ,y + x * a[dad]) ;
		}
	} ; Dfs (Dfs ,1) ;

	int ans = INF ; for (auto [x ,y] : dp[1][0])
		ans = std :: min (ans ,y) ; for (auto [x ,y] : dp[1][1])
		ans = std :: min (ans ,y) ; std :: cout << ans << '\n' ;
	return 0 ;
}
```
