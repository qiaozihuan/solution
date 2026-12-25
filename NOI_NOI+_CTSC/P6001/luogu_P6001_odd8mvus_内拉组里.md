本题解方法为开桶 + 单调队列优化 dp。

# Pts 30

暴力 dp。

令 $ dp[i][j] $ 表示将数据点 $ [1,j] $ 分成 $ i $ 个捆绑测试点时所有人分数和的最小值。

转移 $ dp[i][j] = \min \{ dp[i - 1][k] + \sum\limits^j_{t = k + 1} (ak (k + 1,j) \times a_t) \} \qquad (k \in [0,j - 1]) $ 

$ ak (l,r) $ 表示在数据点 $ [l,r] $ 中 AK 的人数。

每一个 $ i $ 的答案就是 $ dp[i][m] $。

## Optimizations：

- 对 $ a $ 数组跑前缀和，求解 $ \sum\limits^j_{t = k + 1} a_t $。
- 对每一个人的通过情况开倍增表，求解 $ ak (k + 1,j) $。

## Analyses：

> 总时间复杂度 $ \Theta ((N + S) M^2 \log{M}) $。
>
> 总空间复杂度 $ \Theta ((N + S) M \log{M}) $。

***

# Pts 100

对于每个右端点 $ r $，可以预处理出每个人对应的最小的左端点 $ l $，使其能 AK 数据点 $ [l,r] $。

记 $ lst[i][j] $ 表示第 $ j $ 个人以 $ i $ 为右端点，所对应的最小左端点。

重新整理转移方程，

$ dp[i][j] = \min \{ dp[i - 1][k] - ak (k + 1,j) \times p[k] \} + ak (k + 1,j) \times p[j] $​ 

显而易见地，区间 $ [k + 1,j] $ 越大区间内解一定更优，这里存在一个单调性。

观察数据范围发现 $ N $ 的范围很小，考虑就每个数据点通过的人数开 $ n + 1 $ 个单调递增队列，

维护这一个数据点通过 $ [0,n] $ 人时的最优的 $ dp[i - 1][k] - ak (k + 1,j) \times p[k] $。

这里首先要对 $ lst[i][1,n] $ 进行排序，然后升序枚举 AK 人数 $ k $，

确切的来讲，这里更像一个双指针的处理，

每一次将右端点更新到不满足 $ k + 1 $ 人 AK 的最大位置，即 $ lst[j][k + 1] $；

然后将左端点更新到满足 $ k $ 人 AK 的最小位置，即 $ lst[j][k] $。

单调队列维护当前区间内最优解即可。

## Analyses：

> 总时间复杂度 $ \Theta (NMS) $。
>
> 总空间复杂度 $ \Theta (NM) $。

# Code：

```cpp
/* reference : @ZLOJ.huhangqi */
/* reference : @ZLOJ.admin */
#include	<algorithm>
#include	<iostream>
#include	<cstring>
#include	<deque>
#define		int		long long
using namespace std;
constexpr int inf = 0x3f3f3f3f3f3f3f3f;
constexpr int maxn = 55;
constexpr int maxm = 2e4+4;

namespace pts30
{
	int n, m, s;
	int a[maxm];
	int G[maxn][maxm];
	int dp[maxn][maxm];
	namespace ST
	{
		int pwd[maxm];
		int nd[maxn][maxm][20];
		
		void init (int n)
		{
			for (int i = 2; i <= m; i++)
				pwd[i] = pwd[i >> 1] + 1;
			for (int i = 1; i <= n; i++)
			{
				for (int j = 1; j <= m; j++)
				{
					nd[i][j][0] = G[i][j];
				}
			}
			for (int k = 1; k < 20; k++)
			{
				for (int i = 1; i <= n; i++)
				{
					for (int j = 1; j + (1 << k) - 1 <= m; j++)
					{
						nd[i][j][k] = nd[i][j][k - 1] & nd[i][j + (1 << (k - 1))][k - 1];
					}
				}
			}
		}
		
		inline int rmq (int rw, int l, int r)
		{
			int k = pwd[r - l + 1];
			return nd[rw][l][k] & nd[rw][r - (1 << k) + 1][k];
		}
	}
	using namespace ST;
	
	inline int ak (int l, int r)
	{
		int ans = 0;
		for (int i = 1; i <= n; i++)
			if (rmq (i, l, r))
				ans++;
		return ans;
	}
	
	signed main (void)
	{
		cin >> n >> m >> s;
		for (int i = 1; i <= m; i++)
		{
			cin >> a[i];
			a[i] += a[i - 1];
		}
		for (int i = 1; i <= n; i++)
		{
			char s[maxm];
			cin >> s + 1;
			for (int j = 1; j <= m; j++) G[i][j] = s[j] ^ '0';
		}
		init (n);
		memset (dp, 0x3f, sizeof dp);
		dp[0][0] = 0;
		for (int i = 1; i <= s; i++)
		{
			for (int j = 1; j <= m; j++)
			{
				for (int k = 0; k < j; k++)
				{
					dp[i][j] = min (dp[i][j], dp[i - 1][k] + ak (k + 1, j) * (a[j] - a[k]));
				}
			}
			cout << dp[i][m] << endl;
		}
	//	for (int i = 1; i <= m; i++)
	//	{
	//		for (int j = 1; j <= s; j++)
	//		{
	//			if (dp[i][j] == inf) cerr << "- ";
	//			else cerr << dp[i][j] << ' ';
	//		}
	//		cerr << endl;
	//	}
		return 0;
	}
}

namespace pts100
{
	int a[maxm];
	int dp[2][maxm];
	int n, m, s, pre;
	int lst[maxm][maxn];				/* last time to fail for each one */
	struct Q
	/* monoin */
	{
		int id;
		deque<int> q;
		
		inline int calc (int idx)
		{
			return dp[pre][idx] - id * a[idx];
		}
		
		void clear (void)
		{
			q.clear();
		}
		
		void push (int x)
		{
			while (!q.empty() && calc (q.back()) >= calc (x)) q.pop_back();
			q.push_back(x);
		}
		
		void pop (int idx)
		{
			while (!q.empty() && q.front() < idx) q.pop_front();
		}
		
		int top (void)
		{
			if (q.empty()) return inf;
			return calc (q.front());
		}
	}q[maxn];
	
	signed main (void)
	{
		cin >> n >> m >> s;
		for (int i = 1; i <= m; i++)
		{
			cin >> a[i];
			a[i] += a[i - 1];
		}
		for (int i = 1; i <= n; i++)
		{
			char s[maxm];
			cin >> s + 1;
			for (int j = 1; j <= m; j++)
			{
				if (s[j] ^ '0') lst[j][i] = lst[j - 1][i];
				else lst[j][i] = j;
			}
		}
		for (int i = 1; i <= m; i++)
		{
			sort (lst[i] + 1, lst[i] + n + 1);
			lst[i][n + 1] = i;
		}
		memset (dp, 0x3f, sizeof dp);
		dp[0][0] = 0;
		for (int i = 0; i <= n; i++) q[i].id = i;
		for (int i = 1; i <= s; i++)
		{
			int now = i & 1;
			pre = now ^ 1;
			for (int j = 0; j <= n; j++) q[j].clear();
			for (int j = i; j <= m; j++)
			{
				dp[now][j] = inf;
				for (int k = 0; k <= n; k++)
				{
					for (int t = max (i - 1, lst[j - 1][k + 1]); t < lst[j][k + 1]; t++) q[k].push(t);
					q[k].pop(lst[j][k]);
					dp[now][j] = min (dp[now][j], q[k].top() + k * a[j]);
				}
			}
			cout << dp[now][m] << endl;
		}
		return 0;
	}
}

signed main (void)
{
	return pts100::main ();
}
```
