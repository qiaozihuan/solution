### 题目链接：[[清华集训2016] 组合数问题](https://www.luogu.com.cn/problem/P6669)
发现 $n,m$ 都很大，$k$ 很小，考虑 $\text{Lucas}$ 定理，有：

 $$\binom{n}{m} \equiv \binom{\left \lfloor \frac{n}{k} \right \rfloor }{\left \lfloor \frac{m}{k} \right \rfloor}\times \binom{n\bmod k}{m\bmod k} \pmod{k}$$ 

若 $\binom{n}{m}\equiv 0\pmod k$，则在使用 $\text{Lucas}$ 定理递归计算时的某一次中，$\binom{n\bmod k}{m\bmod k}=0$，而该式 $=0$ 当且仅当 $m \bmod k>n\bmod k$。

每次 $\bmod$ $k$ 可以看作是按 $k$ 进制分解。那么 $\binom{n}{m}\equiv 0\pmod k$ 的充要条件即为：在 $k$ 进制下，至少存在一位使得 $m$ 该位上的数字 $>$ $n$ 该位上的数字。

那么问题就转化为了：

给定 $n,m$，求有多少组 $i,j$ 满足 $1\le i\le n$，$1\le j \le \min\left(i,m\right)$ 且在 $k$ 进制上至少存在一位 $i<j$。

这个乍一看可以用数位 $\text{DP}$ 做，但是仔细一想会发现根本设计不出来好的状态可以转移。

记忆化搜索大法好！

令 $len$ 表示 $k$ 进制下 $n$ 和 $m$ 数位总数的较大值。

设 $f\left(pos,0/1,0/1,0/1,0/1\right)$ 表示 
**考虑到从低到高的第 $pos$ 位，从 $pos\sim len$ 是否有一位上 $i<j$，从 $pos\sim len$ 是否有一位上 $i>j$，$1\sim pos$ 是否满足 $i$ 的约束条件，$1\sim pos$ 是否满足 $j$ 的约束条件** 的方案数。

令 $m$ 和 $n$ 同阶，时间复杂度为 $O\left(Xtk^2\log_k n\right)$，其中 $X$ 是一个大小为 $2^4$ 的常数。

代码：

```cpp
#include <bits/stdc++.h>
#define int long long
using namespace std;

const int mod = 1e9 + 7;

int t, k, n, m, len1, len2, len, N[105], M[105], f[105][5][5][5][5];

int solve(int pos, int lim1, int lim2, int lim3, int lim4)
{
	if (!pos) return lim1;
	if (f[pos][lim1][lim2][lim3][lim4]) return f[pos][lim1][lim2][lim3][lim4];
	int ans = 0;
	int maxn = lim3 ? k - 1 : N[pos];
	int maxm = lim4 ? k - 1 : M[pos];
	for (int i = 0; i <= maxn; i++)
		for (int j = 0; j <= maxm && (j <= i || lim2); j++)
			ans = (ans + solve(pos - 1, lim1 | (i < j), lim2 | (i > j), lim3 | (i < maxn), lim4 | (j < maxm))) % mod;
	return f[pos][lim1][lim2][lim3][lim4] = ans;
}

signed main()
{
	cin >> t >> k;
	while (t--)
	{
		cin >> n >> m;
		len1 = 0;
		len2 = 0;
		memset(N, 0, sizeof(N));
		memset(M, 0, sizeof(M));
		memset(f, 0, sizeof(f));
		while (n)
		{
			N[++len1] = n % k;
			n /= k;		
		}
		while (m)
		{
			M[++len2] = m % k;
			m /= k;
		}
		len = max(len1, len2);
		cout << solve(len, 0, 0, 0, 0) << endl;
	}
	return 0;
}
```
