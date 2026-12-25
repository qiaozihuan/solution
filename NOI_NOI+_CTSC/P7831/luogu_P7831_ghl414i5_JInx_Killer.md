~~说句闲话，我更喜欢这道题的另一个名字：无尽的旅行。~~

### 思路：

[题目传送门。](https://www.luogu.com.cn/problem/P7831)

一道拓扑排序与动态规划都要用到的题目。

设 $dp_i$ 为从城市 $i$ 出发需要的最小时间。

对于从城市 $b$ 到城市 $a$ 的路线，我们可以轻易地推出以下的状态转移方程：$dp_a=\min(dp_a, \max (r,dp_{b}-p))$。其中 $r$ 代表当前的时间窗口，$p$ 代表 $b$ 到 $a$ 的利润。

但是你会发现直接动态规划会出现问题。

我们举一个例子：

如果在图中有一条路径 $c \rightarrow b \rightarrow a$，然后我们直接动态规划，我们会先计算 $dp_a$，再计算 $dp_b$、$dp_c$。但是在计算 $dp_a$ 时，我们由状态转移知道它可能会依赖于 $dp_b$，而 $dp_b$ 里面此时因为要么没有算，要么还没有算完，所以并不一定装的是最优值，这个时候就不一定能得到最优的答案。而经过拓扑排序后能保证在计算 $dp_a$ 时，$dp_b$ 和 $dp_c$ 都已经计算完毕，就可以保证得到正确的值。

对于拓扑排序，具体的，我们先在输入的时候将图中所有点的入度算出来，然后把所有初始入度为 0 的点加入队列。接下来我们每次把队首的城市 tmp 拿出来，更新所有与它有出边对应的 $a$ 的 dp 值，如果更新后 $a$ 的入度为 0，就将 $a$ 加入队列。

在最开始，我们还需要给所有的 $r$ 按从大到小的顺序排序，以保证每次取最大的边，保证找出来的是最优解。记住要给 dp 数组的初始值赋为 $-\infty$。如果最后 $dp_i$ 仍然为 $-\infty$，那么代表从城市 $i$ 出发无解。此时需要输出 `-1`。

还有一点微小的细节看代码吧。

### 代码：

```cpp
#include <bits/stdc++.h>
#define int long long

using namespace std;

const int N = 1e6 + 5;

int n, m, in[N], dp[N], bjt[N];

struct Node
{
	int a, r, p, id;
};

struct Node1
{
	int a, b, r, p, id;
};

vector <Node> G[N];

vector <Node1> E;

queue <int> q;

bool cmp (Node1 x, Node1 y)
{
	return x.r > y.r;//排序中的重点：顺序，大到小排
}

signed main ()
{
	scanf ("%lld%lld", &n, &m);
	for (int i = 0;i <= n + 2;i ++)
	{
		dp[i] = 2e18;
	}//dp初始化
	for (int i = 1, a, b, r, p;i <= m;i ++)
	{
		scanf ("%lld%lld%lld%lld", &a, &b, &r, &p);
		G[b].push_back ((Node) {a, r, p, i});
		E.push_back ((Node1){b, a, r, p, i});
		in[a] ++;//入度
	}
	sort (E.begin (), E.end (), cmp);
	for (int i = 1;i <= n;i ++)
	{
		if (in[i] == 0)
		{
			q.push (i);
		}//入度为0，加入
	}
	for (int i = 0;i < m;i ++)
	{
		while (!q.empty ())
		{
			int tmp = q.front ();
			q.pop ();
			for (int j = 0;j < G[tmp].size ();j ++)
			{
				if (bjt[G[tmp][j].id] == 1)
				{
					continue;
				}//走过了，记得标记
				bjt[G[tmp][j].id] = 1;//标记
				if (--in[G[tmp][j].a] == 0)
				{
					q.push (G[tmp][j].a);
				} //入度为0了，入队
				if (dp[tmp] == 2e18)
				{
					continue;
				}
				dp[G[tmp][j].a] = min (dp[G[tmp][j].a], max (G[tmp][j].r, dp[tmp] - G[tmp][j].p));//状态转移方程
			}
		}
		if (bjt[E[i].id] == 0) 
		{
			bjt[E[i].id] = 1;
			dp[E[i].b] = min (dp[E[i].b], E[i].r);
			if (--in[E[i].b] == 0)
			{
				q.push (E[i].b);
			}
		}//同上，这里也要更新dp
	}
	for (int i = 1;i <= n;i ++)
	{
		if (dp[i] == 2e18)
		{
			printf ("-1 ");	
		}	
		else
		{
			printf ("%lld ", dp[i]);
		}
	}//基本输出判断
	return 0;
}//第一篇紫题题解！
```

时间复杂度：$O(n+m \log m)$。
