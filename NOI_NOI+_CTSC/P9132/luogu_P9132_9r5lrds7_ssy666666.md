## 前置知识：

- 根号分治
- 树上背包

## 形式化题意

树上有一些关键点，对于每一个 $k$，你需要计算以下操作的代价最小值：

你要选择若干个联通块，使他们覆盖到所有的关键点。设联通块的个数为 $g$，联通块覆盖的点数之和为 $w$，则代价为 $gk+w$。

## 正解

首先发挥一下注意力。

- 若两个联通块距离 $d \le k$，将两个联通块合并显然更优。

证明：设两联通块包含点数分别为 $cnt_1,cnt_2$，合并前代价为 $cnt_1+cnt_2+2k$，合并后为 $cnt_1+cnt_2+d+k$。

- 因此，对于 $k$，联通块个数不超过 $\frac{2n}{k}$。

证明：首先，我们显然存在代价下界，即选择所有点，此时代价为 $n+k$，假设我们选择了 $g$ 个联通块，则有 $gk \le n+k,g \le \frac{n+k}{k} \le \frac{2n}{k}$。

这个看上去就很根号分治。随着 $k$ 的增长，$g$ 的上界不断减小，且减少速度越来越缓慢。在 $k = \sqrt{n}$ 时，$g$ 同样也为 $\sqrt{n}$ 的数量级。

对于 $k \le \sqrt{n}$，$g$ 的变化很快，但是 $k$ 只有 $\sqrt{n}$ 种取值，考虑对于每一个 $k$ 进行树形 dp。

定义 $dp_{u,0/1}$，$dp_{u,0}$ 表示在 $u$ 的子树内，$u$ 不在联通块内的最小代价；$dp_{u,1}$ 表示 $u$ 在联通块内且联通块仍可向上拓展的最小代价。

定义根节点为 $1$，一个节点 $u$ 的儿子集合为 $son_u$

若 $u$ 为特殊点，则：

$$dp_{u,0}=+\infin$$

否则：

$$dp_{u,0} = \sum_{v \in son_u} \min(dp_{v,0},dp_{v,1}+k)$$

$dp_{v,1}+k$ 表示我们将 $v$ 处联通块确定了，由于一开始我们并没有加上 $k$，因此这里我们需要补上。如果你选择一开始加上 $k$，就需要进行讨论：

- 连在儿子的联通块上。
- 自己新开联通块。

这样做较为复杂，不建议。

对于 $dp_{u,1}$：

$$dp_{u,1}=1+\sum_{v \in son_u} \min(dp_{v,0} , dp_{v,1})$$

$1$ 表示往联通块内加入一个点。

最后的答案为 $\min(dp_{1,0},dp_{1,1}+k)$，注意这里也需要将 $1$ 所在联通块确定。

接着，对于 $k \ge \sqrt{n}$，我们考虑从联通块数量入手。

定义 $dp_{u,i,0/1}$，$dp_{u,i,0}$ 表示在 $u$ 的子树内，有 $i$ 个联通块，$u$ 不在联通块内的最小代价。$dp_{u,i,0}$ 表示 $u$ 在联通块内的最小**包含点数**。这个转移类似于树上背包。

若 $u$ 不为特殊点，则初始化 $dp_{u,0,0}$ 为 $0$，否则为 $+\infin$。

初始化所有 $dp_{u,1,1}$ 为 $1$。

其他所有状态全部初始化为 $+\infin$ 即可。

对于 $dp_{u,i,0}$：

我们现在要把 $v$ 所在字数的贡献加入。

定义 $lst$ 表示 $dp_u$ 在贡献加入前的值。因为这是一个 $0-1$ 背包。

$$dp_{u,i,0} = \min_{j=0}^i(lst_{i-j,0}+\min(dp_{v,j,0},dp_{v,j,1}))$$ 

若 $v$ 不在联通块内：

$$dp_{u,i,1} = \min_{j=0}^i(lst_{i-j,1}+dp_{v,j,0})$$ 

若 $v$ 在，则 $u,v$ 两联通块实际上联通了。故：

$$dp_{u,i,1} = \min_{j=0}^i(lst_{i-j,1}+dp_{v,j+1,0})$$ 

对于每一个 $k$，我们枚举联通块数量即可。

## 常数和空间优化

上述过程的常数和空间较大，无法通过本题。我们可以把递归变为循环，先用 bfs 记录层序遍历再倒转，得到的次序一定保证儿子比父亲更先被遍历。

当父亲把儿子的 dp 数组贡献记录，就可以直接释放空间。

## 时间复杂度分析

前半段为 $O(n) \times \sqrt{n}=O(n\sqrt{n})$，后一半预处理 dp 数组时间复杂度 $O(n\sqrt{n})$，查询也为 $O(n\sqrt{n})$，综合时间复杂度为 $O(n\sqrt{n})$。

## 代码实现

```cpp
#include<bits/stdc++.h>
#define int long long
#define pii pair<int , int>
using namespace std ;
const int MAXN = 2e5 + 7 ;
const int INF = 1e9 + 7 ;
char str[MAXN] ;
vector<int> dir[MAXN] ;
const int B = 1000 ;

int dp1[MAXN][2] ;
vector<pii> dfs2(int u , int fa) {
	vector<pii> dp2 ;
	vector<pii> nxt ;
	dp2.assign(MAXN / B + 7 , {0 , 0}) ;
	
	dp2[0].first = 0 , dp2[0].second = 1 ;
	for (auto v : dir[u]) {
		if (v == fa)	continue ;
		
	}
	
	return dp2 ;
}

vector<int> order ;
int parent[MAXN] ;
vector<pii> h[MAXN] ;
int sz[MAXN] ;

signed main() {
	ios::sync_with_stdio(0) ;
	cin.tie(0) ;
	cout.tie(0) ;
	
	int n ;
	cin >> n ;
	cin >> str ;
	
	for (int i = 1 , u , v ; i < n ; i ++) {
		cin >> u >> v ;
		dir[u].push_back(v) ;
		dir[v].push_back(u) ;
	}
	
	queue<int> p ;
	bool vis[MAXN] ;
	memset(vis , 0 , sizeof(vis)) ;
	p.push(1) ;
	vis[1] = 1 ;
	while (!p.empty()) {
		int u = p.front() ;
		p.pop() ;
		order.push_back(u) ;
		
		for (auto v : dir[u]) {
			if (vis[v])	continue ;
			parent[v] = u ;
			p.push(v) ;
			vis[v] = 1 ;
		}
	}
	reverse(order.begin() , order.end()) ;
	
	for (auto u : order) {
		sz[u] ++ ;
		sz[parent[u]] += sz[u] ;
	}
	
	for (int r = 1 ; r <= min(B , n) ; r ++) {
		for (int j = 1 ; j <= n ; j ++) {
			if (str[j - 1] != '1')
				dp1[j][0] = 0 ;
			else
				dp1[j][0] = INF ;
			dp1[j][1] = 1 ;
		}
		
		for (auto v : order) {
			int u = parent[v] ;
			dp1[u][0] += min(dp1[v][0] , dp1[v][1] + r) ;
			dp1[u][1] += min(dp1[v][0] , dp1[v][1]) ; 
		}
		
		cout << min(dp1[1][0] , dp1[1][1] + r) << "\n" ;
	}
	
	for (int i = 1 ; i <= n ; i ++) {
		h[i].assign(2 , {INF , INF}) ;
		h[i][0].first = (str[i - 1] == '1' ? INF : 0) ;
		h[i][1].second = 1 ;
	}
	
	for (auto v : order) {
		if (v == 1)	continue ;
		
		int u = parent[v] ;
		vector<pii> g = h[v] ;
		vector<pii> nxt ;
		
		nxt.assign(min((int)h[u].size() + (int)g.size() , MAXN / B + 2) , {INF , INF}) ;
		for (int i = 0 ; i < h[u].size() ; i ++) {
			for (int j = 0 ; j < h[v].size() ; j ++) {
				if (i + j > MAXN / B + 1)	continue ;
				nxt[i + j].first = min(nxt[i + j].first , h[u][i].first + min(g[j].first , g[j].second)) ;
				nxt[i + j].second = min(nxt[i + j].second , h[u][i].second + g[j].first) ;
				if (i + j - 1 >= 0)
					nxt[i + j - 1].second = min(nxt[i + j - 1].second , h[u][i].second + g[j].second) ;
			}
		}
		h[u].swap(nxt) ;
		
		h[v].clear() ;
		h[v].shrink_to_fit() ;
		nxt.clear() ;
		nxt.shrink_to_fit() ;
		
		if (str[u - 1] == '1') {
			for (int i = 1 ; i < h[u].size() ; i ++) {
				h[u][i].first = INF ;
			}
		}
	}
	
	vector<pii> g = h[1] ;
	for (int i = min(B , n) + 1 ; i <= n ; i ++) {
		int ans = INF ;
		for (int j = 1 ; j < g.size() ; j ++) {
			ans = min(ans , min(g[j].first , g[j].second) + j * i) ;
		}
		cout << ans << "\n" ;
	}
	
	
	return 0 ;
}
```
