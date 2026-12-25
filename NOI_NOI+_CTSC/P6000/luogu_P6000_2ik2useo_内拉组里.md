括号匹配的 **greedy** 优化。

# Pts 80

比较暴力。

显然地，当 $ 2 \nmid n $ 时，无解。

考虑贪心。

合法括号序列匹配只有两种情况：

- $ (A) $ 
- $ AB $ 

其中 $ A $ 和 $ B $ 为合法括号序列。

题目要求字典序最小，显然第一种情况一定比第二种情况更优。

对于第二种情况，实际上是在求形如 $ (A)B $ 的合法括号序列，使得 $ \lvert A \rvert $ 最大，$ \lvert B \rvert $ 最小。

因为 $ \forall \lvert A^\prime \rvert \lt \lvert A \rvert $，$ A $ 一定不会比 $ A^\prime $ 差，否则 $ A $ 内部就不是最优的。

所以对于一个子串，从右往左扫，找到第一个 $ i $ 使得 $ [i,r] $ 完全匹配，

显然 $ [l,i - 1] $ 也合法，否则该子串本身就不合法。

然后 **dfs** 下去即可。

## Analyses：

> 总时间复杂度 $ \Theta (N^2) $。
>
> 总空间复杂度 $ \Theta (N) $。

***

# Pts 100

观察从右往左扫的这个过程，发现实际上目标位置只有一个，但每次都要 $ \Theta (N) $ 地 **seek**，

所以考虑预处理。

记 $ pre[i][j] $ 表示 $ j $ 在不超过 $ i $ 时的最大右匹配。

即 $ s[pre[i][j]] = j $ 并且 $ [pre[i][j] + 1,i] $ 是合法括号序列。

这里可以用一个类 **dp** 的思想进行处理。
$$
pre[i][j] = 
\begin{cases}
	\begin{aligned}
		&i 								&& (s[i] = j) \\
		&pre[pre[i - 1][s[i]] - 1][j]	&& (s[i] \neq j)
	\end{aligned}
\end{cases}
$$
第二条转移有点抽象，这里可以结合样例来模拟一下。

填出来的表应该是这样的：

|            | pre\[i]['a'] | pre\[i]['b'] |
| ---------- | ------------ | ------------ |
| **pre[1]** | 1            | 0            |
| **pre[2]** | 0            | 2            |
| **pre[3]** | 1            | 3            |
| **pre[4]** | 4            | 0            |
| **pre[5]** | 5            | 3            |
| **pre[6]** | 6            | 0            |

事实上这里的 $ pre[i - 1][s[i]] $ 就是前面最近一个与 $ i $ 匹配的位置，

从 $ pre[i - 1][s[i]] - 1 $ 开始往前找可以保证所取的括号序列片段一定是合法的。

***

那么每次 **dfs** 的分割点就是 $ pre[l][r] $。

显然当 $ s[l] = s[r] $ 时，$ pre[l][r] = r $。

这里考虑 `abba`，显然 `(())` 会比 `()()` 更优，因为内部括号可以**翻转**。

所以不需要考虑 $ l $ 和 $ pre[r][s[l]] $ 对 $ [l + 1,pre[r][s[l]] - 1] $​ 的影响。

所以 **dfs** 下去时应先把 $ l $ 和 $ pre[r][s[l]] $ 匹配了，再往下 **dfs** $ [l + 1,pre[r][s[l]] - 1] $。

## Analyses：

> 总时间复杂度 $ \Theta (N) $。
>
> 总空间复杂度 $ \Theta (N) $。

# Code：

```cpp
#include	<iostream>
#include	<cstring>
#include	<stack>
using namespace std;
constexpr int maxn = 1e5+4;

namespace pts80
{
	int n;
	char s[maxn];
	char ans[maxn];
	
	void dfs (int l, int r)
	{
		if (l > r) return ;
		ans[l] = '(';
		ans[r] = ')';
		/* rule 1 is be the best */
		if (s[l] == s[r])
		{
			dfs (l + 1, r - 1);
			return ;
		}
		stack<int> st;
		for (int i = r; i - 1 > l; i--)
		/* find the rightest position i where [l,i - 1] + [i,r] is legal */
		{
			if (!st.empty() && s[st.top()] == s[i]) st.pop();
			else st.push(i);
			if (st.empty() && s[l] == s[i - 1])
			{
				dfs (l, i - 1);
				dfs (i, r);
				return ;
			}
		}
	}
	
	signed main (void)
	{
		cin >> s + 1;
		n = strlen (s + 1);
		if (n & 1)
		{
			cout << -1 << endl;
			return 0;
		}
		dfs (1, n);
		if (strlen (ans + 1) == n) cout << ans + 1 << endl;
		else cout << -1 << endl;
		return 0;
	}
}

namespace pts100
{
	int n;
	char s[maxn];
	char ans[maxn];
	int pre[maxn][0xff];
	/* pre[i][j] is the maximal position where pre[i][j] + 1 and i are matched while s[pre[i][j]] = j */
	
	inline int check (void)
	{
		if (n & 1) return 0;
		stack<int> st;
		for (int i = 1; i <= n; i++)
		{
			if (!st.empty() && s[st.top()] == s[i]) st.pop();
			else st.push(i);
		}
		return st.empty();
	}
	
	void dfs (int l, int r)
	{
		if (l > r) return ;
		ans[l] = '(';
		ans[pre[r][s[l]]] = ')';
		dfs (l + 1, pre[r][s[l]] - 1);
		dfs (pre[r][s[l]] + 1, r);
	}
	
	signed main (void)
	{
		cin >> s + 1;
		n = strlen (s + 1);
		if (!check ())
		{
			cout << -1 << endl;
			return 0;
		}
		for (int i = 1; i <= n; i++)
		{
			if (pre[i - 1][s[i]])
			/* exist a previous term */
			{
				for (int j = 'a'; j <= 'z'; j++)
				{
					pre[i][j] = pre[pre[i - 1][s[i]] - 1][j];
				}
			}
			pre[i][s[i]] = i;
		}
//		for (int i = 1; i <= n; i++)
//		{
//			for (int j = 'a'; j <= 'z'; j++)
//			{
//				cout << pre[i][j] << ' ';
//			}
//			cout << endl;
//		}
		dfs (1, n);
		if (strlen (ans + 1) == n) cout << ans + 1 << endl;
		else cout << -1 << endl;
		return 0;
	}
}

signed main (void)
{
	return pts100::main ();
}
```
