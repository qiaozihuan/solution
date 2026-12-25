第一眼以为是棋局一样的 trick，考虑了把切断边化为连接边，找乘积最小的两个连通块进行合并，但是显然连第一个样例都过不去。

贪心是假的就考虑 dp 吧。事实证明这个贪心有一定的启发性。我们很快就想到了设 $f_{u,i,j}$ 表示以 $u$ 为根节点的子树，断了 $i$ 条边，因为贡献只和当前连通块大小有关，所以这里 $j$ 表示当前连通块大小。

转移是显然的，分讨 $(u,v)$ 是否断开即可。

于是我们有： 
$$f_{u,i,j} + f_{v,x,y} \rightarrow f'_{u,i+x+1,j}$$
$$f_{u,i,j} + f_{v,x,y} + 2jy \rightarrow f'_{u,i+x,j+y}$$

时间复杂度旋转飞上天空，显然无法通过。

到这就不会了，然后我们观察题解，发现一个性质：对于同样的 $u,i$，如果 $j_1 < j_2$ 且 $dp_{u,i,j_1} < dp_{u,i,j_2}$，那 $j_2$ 当然没用了。我们对于所有 $dp_{u,i}$，暴力维护所有有用的 $j$，合并后暴力更新所有 $k$。

这个做法居然通过了。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
int n , a[310];
const int inf = 0x3f3f3f3f3f3f3f3fll;
struct node
{
	int k , val;
	bool operator < (const node &qwq) const
	{
		return k < qwq.k;
	}
};
vector<node> dp[310][310] , tmp[310];
int tot , head[310] , sz[310];
struct edge {int to , nxt;}e[610];
void add(int u , int v)
{
	++ tot;
	e[tot].to = v;
	e[tot].nxt = head[u];
	head[u] = tot;
}
void dfs(int u , int pa)
{
	sz[u] = 1 , dp[u][0].push_back({a[u] , a[u] * a[u]});
	for(int i = head[u] ; i != 0 ; i = e[i].nxt)
	{
		int v = e[i].to;
		if(v == pa) continue;
		dfs(v , u);
		for(int j = 0 ; j <= sz[u] ; j ++)
		{
			for(int k = 0 ; k <= sz[v] ; k ++)
			{
				for(auto x : dp[u][j])
				{
                    for(auto y : dp[v][k])
					{
						tmp[j + k].push_back({x.k + y.k , x.val + y.val + 2 * x.k * y.k});
						tmp[j + k + 1].push_back({x.k , x.val + y.val});
                    }
                }
			}
		}
		sz[u] += sz[v];
		for(int j = 0 ; j <= sz[u] ; j ++)
		{
			dp[u][j].clear();
			sort(tmp[j].begin() , tmp[j].end());
			int mn = inf;
			for(auto it : tmp[j])
			{
				if(it.val < mn) dp[u][j].push_back(it) , mn = it.val;
			}
			tmp[j].clear();
		}
	}
}
void solve()
{
	scanf("%lld" , &n);
	for(int i = 1 ; i <= n ; i ++) scanf("%lld" , &a[i]);
	for(int i = 1 , u , v ; i < n ; i ++) scanf("%lld%lld" , &u , &v) , add(u , v) , add(v , u);
	dfs(1 , 0);
	for(int i = 0 ; i < n ; i ++)
	{
		int mn = inf;
		for(auto it : dp[1][i]) mn = min(mn , it.val);
		printf("%lld " , mn);
	}
	puts("");
	
	tot = 0;
	for(int i = 0 ; i <= n ; i ++)
	{
		head[i] = 0 , tmp[i].clear() , a[i] = 0 , sz[i] = 0;
		for(int j = 0 ; j <= n ; j ++) dp[i][j].clear();
	}
}
signed main()
{
	int T; scanf("%lld" , &T);
	while(T --) solve();
	return 0;
}
```

分析复杂度：

设剪枝后任意 `dp[u][i]` 中保留的状态数最多为 $L$。一次大小分别为 $s,t$ 的子树合并需要 $O(stL^2\log(nL))$ 时间。由于树形背包中所有合并满足 $\sum st=O(n^2)$，故总复杂度为 $O(n^2L^2\log(nL))$。

本题数据按题面规定随机生成，实际 $L$ 很小，因此该算法能够通过；但是推不出实际上的多项式复杂度上界。

具体怎么感知这个复杂度的正确性呢？就是如果 dp 序列也是均匀随机的，那前缀最大值个数其实就是笛卡尔树深度，那就是 $\log$ 级别的，于是就对了。
