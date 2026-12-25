## 思路分析

题目问**染色方案的最大非染色格的连通块面积大小的和**，那么若 $ans_i$ 表示最大费染色额地连通块面积大小小于等于 $i$ 的方案数，最终答案就有两种求法：

$$
\sum_{i} (ans_i - ans_{i-1}) \times i
$$

或者

$$
tot - \sum_i ans_i
$$

因此考虑怎么求 $ans_i$。

看到 $n \le 300$，考虑 dp。根据经验，dp 的状态应该有前 $i$ 列、最后的连通块大小为 $j$、最后的状态是 $k$。观察矩阵的扩展过程：

![](https://cdn.luogu.com.cn/upload/image_hosting/7lmqk5cb.webp)

为什么只考虑这些状态呢？因为其他状态都包含于这些状态当中，而这些状态的转移又是互相不同的。

由此，我们定义状态 $0, 1, 2, 3$ 分别表示当前位填在第一行、当前位填在最后一行、当前位填在中间且上一位填在第一行、当前位填在中间且上一位填在下面这一行。

这样，这道题最难的部分已经解决了。我们只需要枚举 $i$，每次跑一遍 dp 求出 $ans_i$，跑 dp 的时候在第二维限制住面积上限，最后套前面的公式求解就可以了。

实现的时候有一些细节，比如 $i$ 的区间应该是 $[0, 2n]$，每一个 $ans_i$ 应该是 dp 最后一位所有状态求和。

注意，如果用的第二条公式，那么 $tot = ans_{2n}$。

::::success[AC CODE]
```cpp
#include<iostream>
#include<cstring>
using namespace std;
const int N = 305;
using ll = long long;
const ll mod = 998244353;
string s[3];
ll dp[N][N << 1][4];
ll mem[N << 1];
bool pos[4][N];
ll n;
ll fpow(ll x, ll y = mod - 2)
{
	ll res = 1;
	while(y)
	{
		if(y & 1)
			res = res * x % mod;
		x = x * x % mod;
		y >>= 1;
	}
	return res;
}
ll solve(ll m)
{
	memset(dp, 0, sizeof(dp));
	ll i, j;
	if(pos[1][1])
		dp[1][2][0] = 1;
	if(pos[2][1])
		dp[1][1][2] = 1;
	if(pos[3][1])
		dp[1][2][1] = 1;
	for(i = 2; i <= n; i++)
	{
		for(j = 1; j <= min(m, 2 * i); j++)
		{
			if(pos[1][i])
			{
				if(j >= 2)
				{
					dp[i][j][0] = (dp[i][j][0] + dp[i-1][j-2][2]) % mod;
					dp[i][j][0] = (dp[i][j][0] + dp[i-1][j-2][1]) % mod;
				}
				dp[i][3][0] = (dp[i][3][0] + dp[i-1][j][3]) % mod;
			}
			if(pos[3][i])
			{
				if(j >= 2)
				{
					dp[i][j][1] = (dp[i][j][1] + dp[i-1][j-2][0]) % mod;
					dp[i][j][1] = (dp[i][j][1] + dp[i-1][j-2][3]) % mod;
				}
				dp[i][3][1] = (dp[i][3][1] + dp[i-1][j][2]) % mod;
			}
			if(pos[2][i])
			{
				dp[i][j][2] = (dp[i][j][2] + dp[i-1][j-1][0]) % mod;
				dp[i][j][3] = (dp[i][j][3] + dp[i-1][j-1][1]) % mod;
			}
//			cout << i << " " << j << " " << dp[i][j][0] << " " << dp[i][j][1] << " " << dp[i][j][2] << " " << dp[i][j][3] << endl;
		}
	}
	ll res = 0;
	for(i = 1; i <= m; i++)
		for(j = 0; j < 4; j++)
			res = (res + dp[n][i][j]) % mod;
	return res;
}
int main()
{
	ll t, i, ans, tot;
	ios::sync_with_stdio(0);
	cin.tie(0);
	cout.tie(0);
	cin >> t >> t;
	while(t--)
	{
		cin >> n >> s[0] >> s[1] >> s[2];
		memset(pos, 0, sizeof(pos));
		for(i = 0; i < n; i++)
		{
			if(s[0][i] != '0' && s[1][i] != '1' && s[2][i] != '1')
				pos[1][i+1] = 1;
			if(s[1][i] != '0' && s[0][i] != '1' && s[2][i] != '1')
				pos[2][i+1] = 1;
			if(s[2][i] != '0' && s[1][i] != '1' && s[0][i] != '1')
				pos[3][i+1] = 1;
		}
		tot = solve(2 * n);
		ans = 0;
		for(i = 0; i <= 2 * n; i++)
			ans = (ans + (tot - solve(i) + mod) % mod) % mod;
		cout << ans << "\n";
	}
	return 0;
} 
``````
::::
