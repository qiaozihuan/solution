感觉很简单，很快就会做了。

首先这个 $|s_i|$ 不知道有什么用，直接把所有权值都 $+1$ 即可。

很容易想到把答案拆成划分后在每一个连通块中选一个点，权值相乘的和。

按照值域 $1\to n$ 做 dp。设状态为 $dp(i,j,k)$ 表示考虑了所有 $1\sim i$ 权值的点，有 $j$ 条链还没结束但是中间的点已经选过，有 $k$ 条链还没结束而且中间的点也还没选时权值乘积的和。

转移可以用表格表示如下：

| | 开新连通块 | 结束某个连通块 | 中间的一个点 |
|:-:|:-:|:-:|:-:|
| 选这个点 | $(a)$ | $(b)$ | $(c)$ 
| 不选这个点 | $(d)$ | $(e)$ | $(f)$ |

还有一种特殊的情况 $(g)$：一个单点作为一个连通块，那么同时满足开一个新连通块和结束一个连通块，而且此时必须选这个点。

| 情况 | 转移方程 |
|:-:|:-:|
| $(a)$ | $dp(i,j,k)\times (j+k)val_{i+1}\to dp(i+1,j+1,k)$|
| $(b)$ | $dp(i,j,k)\times k\cdot val_{i+1}\to dp(i+1,j,k-1)$ |
| $(c)$ | $dp(i,j,k)\times k\cdot val_{i+1}\to dp(i+1,j+1,k-1)$ |
| $(d)$ | $dp(i,j,k)\times(j+k)\to dp(i+1,j,k+1)$ |
| $(e)$ | $dp(i,j,k)\times j\to dp(i+1,j-1,k)$ |
| $(f)$ | $dp(i,j,k)\times (j+k)\to dp(i+1,j,k)$ |
| $(g)$ | $dp(i,j,k)\times (j+k)val_{i+1} \to dp(i+1,j,k)$

每一种都比较显然，读者可自行验证。

由于 $n\ge 2$，初始显然为 $dp(1,0,1)=1,dp(1,1,0)=val_1$。答案显然为 $dp(n,0,0)$，因为所有链都要结束。

复杂度 $\mathcal{O}(n^3)$。建议使用滚动数组优化。

代码抄一下柿子就行了。

```cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long
#define F(i, a, b) for (int i = (a); i <= (b); i ++ )
#define DF(i, a, b) for (int i = (a); i >= (b); i -- )
inline void chkmin(int& a, int b) { if (a > b) a = b; }
inline void chkmax(int& a, int b) { if (a > b) a = b; }

const int N = 510, mod = 998244353;

int n, val[N];
int dp[2][N][N];

inline void add(int& a, int b) { (a += b) %= mod; }

signed main()
{
	ios::sync_with_stdio(0); cin.tie(0); cout.tie(0);
	cin >> n;
	F(i, 1, n) cin >> val[i], val[i] = (val[i] + 1) % mod;
	dp[1][0][1] = 1, dp[1][1][0] = val[1];
	F(i, 1, n - 1)
	{
		int cur = i & 1, nxt = cur ^ 1, v = val[i + 1];
		memset(dp[nxt], 0, sizeof dp[nxt]);
		F(j, 0, i) F(k, 0, i - j)
		{
			int t = dp[cur][j][k];
			add(dp[nxt][j + 1][k], t * (j + k) % mod * v);
			if (k) add(dp[nxt][j][k - 1], t * k % mod * v);
			if (k) add(dp[nxt][j + 1][k - 1], t * k % mod * v);
			add(dp[nxt][j][k + 1], t * (j + k));
			if (j) add(dp[nxt][j - 1][k], t * j);
			add(dp[nxt][j][k], t * (j + k) % mod * (v + 1));
		}
	}
	cout << dp[n & 1][0][0] << "\n";
	return 0;
}
```
