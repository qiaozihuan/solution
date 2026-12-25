令 $dep_i$ 为结点 $i$ 在原树中的深度，$d$ 为 $dep_{b_1}$。

先考虑分割后的每个子树的根：

由于 $b_1$ 是第一棵子树的根，且 $S_1$ 为其他子树结点集合的交，那么其他子树都要包含深度等于 $dep_{b_1}$ 的结点。

又由于选出的结点深度非降，就是说 $dep_{b_1}$ 是选出结点集合中深度最小的，且每棵子树的根深度最小，那么其他子树的根就必须是深度等于 $dep_{b_1}$ 的结点。

接下来考虑子树内其他的点：

记第 $i$ 棵子树中最大的深度为 $m_i$，则 $S_i=[d , m_{b_i}](1\le i \le k)$，且 $m_1\le m_j(1<j\le i)$。

第 $k+1$ 棵子树则是剩下的、包含原来的树根 $1$ 的那一棵。

分类讨论，

+ 深度为 $d$ 的结点个数小于 $k$，无解，不考虑。

+ 深度为 $d$ 的结点个数等于 $k$，此时 $m_{k+1} < d$，无解，不考虑。

深度为 $d$ 的结点个数大于 $k$，此时的图形如：

![](https://cdn.luogu.com.cn/upload/image_hosting/berafqgk.png)

原树请看样例1解释。

枚举 $b_1$，设 $x$ 为满足 $m_j \geq m_1$ 的子树个数，$y$ 为满足 $m_j = m_1$ 的子树个数。

继续分类讨论：

+ 所有 $m_j > m_1$：

则此时一定有 $x=k-1$。那么总方案数为 $y\times (k-1)!$。这个表达式可理解为对于每个 $y$，剩下的 $k-1$ 个数均可以任意排列。

+ 至少有一个 $m_j = m_1$：

总方案数为 $A_{x+y-1}^{k-1}-A_{x}^{k-1}$，其中 $A$ 为排列数，这个表达式可理解为确定 $b_1$，之后选出 $k-1$ 个数，并筛掉选的全是 $x$ 的方案。

**注意：这里不能拿 $x,y$ 的个数分类。**

代码：

```cpp
#include <bits/stdc++.h>
#define int long long
#define lowbit(x) ((x) & -(x))
using namespace std ; 
const int N = 1e6 + 5 , mod = 998244353 ; 
int n , k , dep[N] , m[N] , fac[N] , inv[N] , invc[N] , ans ; 
vector < int > g[N] , d[N] ; 
int dfs(int x , int fa){
	dep[x] = dep[fa] + 1 ; int ma = dep[x] ; 
	for(int v : g[x]) ma = max(ma , dfs(v , x)) ; 
	return m[x] = ma ; 
}
int A(int n , int m){
	if(m > n || m < 0 || n < 0) return 0 ; 
	return fac[n] * invc[n - m] % mod ; 
}
signed main(){
	ios::sync_with_stdio(0) ; 
	cin.tie(0) ; cout.tie(0) ; 
	cin >> n >> k ; 
	for(int i = 2 ; i <= n ; i++){
		int x ; cin >> x ; 
		g[x].push_back(i) ; 
	}
	dfs(1 , 0) ; 
	fac[0] = inv[0] = inv[1] = invc[0] = 1 ; 
	for(int i = 1 ; i < N ; i++) fac[i] = fac[i - 1] * i % mod ; 
	for(int i = 2 ; i < N ; i++) inv[i] = (mod - mod / i) * inv[mod % i] % mod ; 
	for(int i = 1 ; i < N ; i++) invc[i] = invc[i - 1] * inv[i] % mod ; 
	for(int i = 1 ; i <= n ; i++) d[dep[i]].push_back(m[i]) ; 
	for(int i = 2 ; i <= n ; i++){
		int sz = d[i].size() ; 
		if(sz < k) continue ; 
		sort(d[i].begin() , d[i].end() , greater < int >()) ; 
		for(int l = 0 ; l < sz ; ){
			int r = l ; 
			while(r < sz && d[i][r] == d[i][l]) r++ ; 
			int cnt = r - l ; 
			if(cnt >= 2){
				if(r >= k + 1) ans = (ans + (A(l + cnt - 1 , k - 1) - A(l , k - 1) + mod) % mod * cnt % mod) % mod ; 
				if(l == k - 1) ans = (ans + cnt * fac[l] % mod) % mod ; 
			}
			l = r ; 
		}
	}
	cout << ans ; 
	return 0 ; 
}
```

时间复杂度 $O(n \log n)$。
