我们先把问题看成从 `1` 号点到每个点的最短时间问题。

对于每个点 $u$，我们有两种选择：

* 不改变邮递员
* 改变邮递员

定义 $f_u$ 为从 $u$ 到 $1$ 的最短时间，$dis_u$ 为 $u$ 到 $1$ 的距离。

枚举祖先上上一次改变邮递员的点 $v$，则有：

$$dp_u = \max_{v \in \mathbb A}(dp_v + W_u + (dis_u - dis_v) * V_u)$$

其中 $\mathbb A$ 表示 $u$ 所有祖先节点的集合。

这就是 $n^2$ 的做法

下一步考虑怎么优化。

我们发现转移方程通过移项可以改写为：

$$dp_v=V_u \cdot dis_v + dp_u - W_u - dis_u \cdot V_u$$

这像不像一次函数的形式。

```
x = dis[v]
k = V[u]
b = dp[u] - W[u] - dis[u] * V[u]
y = dp[v]
```

并且 $dp_u$ 是单调递增的，$dis_u$ 也是单调递增的。

那显然我们需要的是 $b$ 最小，那我们就可以维护一个下凸包来优化转移。

但是注意到这里 $k$ 并不单调，所以并不能用单调队列，这里可以用单调栈+二分来维护。

然后我就这么写上去每次把栈头删除的元素记下来回溯时还原，提交喜提 TLE。

为什么呢？一个点可能删除回溯很多次，就炸了！！！

难道就没有每次至多只改变一个点的方法吗？

有的有的，我们这里可以假装删除（通过二分把 $top$ 缩小），但是不改变值，回溯时直接将 $top$ 恢复成原来的。

我要插入当前点 $u$ 时，此时栈顶是 $top$，如果 $top+1$ 有值，那么我们用新的数组记录一下现在的 $top+1$ 的点，然后 `st[++ top] = u`。

最后回溯时也只用把这个 $top + 1$ 恢复成原来的就行了。

这样每个点最多修改一次单调栈里面的值，复杂度就可以降到 $O(n \log n)$。

### Code

```cpp
#include<bits/stdc++.h>
#define int long long
#define PII pair<int, int>
#define fr first
#define se second

using namespace std;

const int inf = 1e18;

int n;
vector<PII> g[100010];
int W[100010], V[100010];
int dis[100010];
int st[100010], top;
int dp[100010];

int bk_top[100010];
int bk_pos[100010];
int bk_val[100010];

bool check(int p, int u)
{
	return (__int128)(dp[st[p + 1]] - dp[st[p]]) <= (__int128)V[u] * (dis[st[p + 1]] - dis[st[p]]);
}

bool del(int p, int u)
{
	return (__int128)(dp[st[p]] - dp[st[p - 1]]) * (dis[u] - dis[st[p]]) >= (__int128)(dp[u] - dp[st[p]]) * (dis[st[p]] - dis[st[p - 1]]);
}

void calc(int u)
{
	int p;
	if(top == 1) p = st[1];
	else
	{
		int l = 1, r = top - 1;
		while(l <= r)
		{
			int mid = l + r >> 1;
			if(check(mid, u)) l = mid + 1;
			else r = mid - 1;
		}
		p = st[l];
	}
	dp[u] = dp[p] + W[u] + (dis[u] - dis[p]) * V[u];
	int oldtop = top;
	int pos = oldtop + 1;
	if(oldtop > 1)
	{
		int l = 2, r = oldtop;
		while(l <= r)
		{
			int mid = l + r >> 1;
			if(del(mid, u))
			{
				pos = mid;
				r = mid - 1;
			}
			else
			{
				l = mid + 1;
			}
		}
	}
	bk_top[u] = oldtop;
	bk_pos[u] = pos;
	bk_val[u] = st[pos];
	st[pos] = u;
	top = pos;
}

void rollback(int u)
{
	st[bk_pos[u]] = bk_val[u];
	top = bk_top[u];
}

void dfs(int u, int fa)
{
	calc(u);
	for(PII t : g[u])
	{
		int v = t.fr, w = t.se;
		if(v == fa) continue;
		dis[v] = dis[u] + w;
		dfs(v, u);
	}
	rollback(u);
}

signed main()
{
	ios::sync_with_stdio(0);
	cin.tie(0);
	cout.tie(0);
	cin >> n;
	for(int i = 1;i < n;i ++)
	{
		int u, v, w;
		cin >> u >> v >> w;
		g[u].push_back({v, w});
		g[v].push_back({u, w});
	}
	for(int i = 2;i <= n;i ++) cin >> W[i] >> V[i];
	st[++ top] = 0;
	dfs(1, 0);
	for(int i = 2;i <= n;i ++) cout << dp[i] << " ";
	return 0;
}
```
