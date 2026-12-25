由于所有玩家都本质相同，我们不妨把“从得分最低的玩家中随机选”改成“选得分最低的玩家中编号最小的那个”。记编号为 $i$ 的玩家的当前得分为 $a_i$。

可以发现计算使 $\min\limits_{i=1}^n a_i\ge x$ 的期望时间是容易求的，因为这等于【一个玩家一直掷骰子直到 $a_i\ge x$ 的期望时间】$\times n$，这样便把所有玩家独立开来了。

结合 $\forall 1\le j\le n,a_j\ge\min\limits_{i=1}^n a_i$，我们考虑去枚举达到 $m$ 分的人在最后一次操作前的分数 $x$。这样我们只需要计算，使得 $\min_{i=1}^na_i=x$ 的期望时间和概率，以及 $a_i=x$ 一步成功的概率，前后相乘贡献到答案里面即可。

但是这里有许多细节。首先，我们需要保证当前局面还未成功，即 $\max\limits_{i=1}^na_i<m$。同时，对于所有曾经到达过 $x$ 的玩家，必定是这些玩家中的一个前缀进行过操作但失败了，剩余的这些玩家到 $x$ 后就没动了。我们把所有玩家分成三种类型：
- A 型：从 $<x$ 一步到 $>x$，当前 $x<a_i<m$。
- B 型：从 $<x$ 到过 $=x$，当前 $x<a_i<m$。
- C 型：从 $<x$ 到 $=x$，当前 $=x$。

那么我们的限制为：所有 B 型玩家出现在所有 C 型玩家之前；至少出现一个 C 型玩家。这启发我们进行 dp：$g_{i,0/1}$ 表示当前考虑完了前 $i$ 名玩家，是否出现一个 C 型玩家。计算出三种玩家的出现概率和期望步数后转移容易线性。注意到可以矩阵快速幂加速，所以这里的转移可以做到 $O(\log n)$。

预处理出 $g_i$ 表示某一个玩家在操作过程中出现 $i$ 的概率和期望后，矩阵中的系数不难通过前缀和优化 $O(1)$ 得出。

总时间复杂度 $O(m\log n+\log M)$。

:::success[AC 代码]
```cpp
#include<bits/stdc++.h>
#define int long long
#define M 1000005
using namespace std;
const int mod = 1000000007;
int qpow(int x, int ti)
{
	int ret = 1;
	while(ti)
	{
		if(ti & 1) ret = ret * x % mod;
		x = x * x % mod;
		ti >>= 1;
	}
	return ret;
}
using node = array<int, 2>;
node operator + (node x, node y)
{
	return {(x[0] + y[0]) % mod, (x[1] + y[1]) % mod};
}
node operator - (node x, node y)
{
	return {(x[0] + mod - y[0]) % mod, (x[1] + mod - y[1]) % mod};
}
node operator * (node x, node y)
{
	return {x[0] * y[0] % mod, (x[0] * y[1] + x[1] * y[0]) % mod};
}
struct Matrix{
	node a[2][2];
}T;
Matrix operator * (Matrix x, Matrix y)
{
	Matrix res;
	res.a[0][0] = x.a[0][0] * y.a[0][0] + x.a[0][1] * y.a[1][0];
	res.a[0][1] = x.a[0][0] * y.a[0][1] + x.a[0][1] * y.a[1][1];
	res.a[1][0] = x.a[1][0] * y.a[0][0] + x.a[1][1] * y.a[1][0];
	res.a[1][1] = x.a[1][0] * y.a[0][1] + x.a[1][1] * y.a[1][1];
	return res;
}
Matrix operator ^ (Matrix x, int ti)
{
	Matrix ret = x;
	ti--;
	while(ti)
	{
		if(ti & 1) ret = ret * x;
		x = x * x;
		ti >>= 1;
	}
	return ret;
}
int n, k, m;
node f[M], g[M], h[M], A[M];
signed main()
{
	ios::sync_with_stdio(0);
	cin.tie(0), cout.tie(0);
	cin >> n >> k >> m;
	f[0] = {1, 0};
	int iv = qpow(k, mod - 2);
	node s = f[0] * (node){iv, iv};
	for(int i = 1; i < m; i++)
	{
		if(i - k - 1 >= 0) s = s - (f[i - k - 1] * (node){iv, iv});
		f[i] = s;
		s = s + (f[i] * (node){iv, iv});
	}
	for(int i = 0; i < m; i++)
	{
		if(i) g[i] = g[i - 1], h[i] = h[i - 1];
		g[i] = g[i] + f[i];
		h[i] = h[i] + f[i] * (node){(i + k) * iv % mod, (i + k) * iv % mod};
	}
	node ans = {0, 0};
	for(int i = 0; i < m; i++) if(i + k >= m)
	{
		node c10 = f[i], c11 = {0, 0}, c00 = {0, 0};
		if(i == 0) c00 = f[0];
		if(i > 0)
		{
			node rg = g[i - 1];
			if(m - k - 2 >= 0) rg = rg - g[m - k - 2];
			c00 = c00 + rg * (node){(m - 1) * iv % mod, (m - 1) * iv % mod};
			if(m - k - 2 >= 0)
			{
				c00 = c00 + h[m - k - 2];
				if(i - k - 1 >= 0) c00 = c00 - h[i - k - 1];
			}
			c11 = c00;
			rg = g[i - 1];
			if(i - k - 1 >= 0) rg = rg - g[i - k - 1];
			c00 = c00 + rg * (node){(mod - i + 1) * iv % mod, (mod - i + 1) * iv % mod};
			c11 = c11 + rg * (node){(mod - (i + 1) + 1) * iv % mod, (mod - (i + 1) + 1) * iv % mod};
		}
		c11 = c11 + (f[i] * (node){(m - 1 - (i + 1) + 1) * iv % mod, (m - 1 - (i + 1) + 1) * iv % mod});
		T.a[0][0] = c00, T.a[1][0] = c10, T.a[1][1] = c11;
		ans = ans + (T ^ n).a[1][0] * (node){(i + k - m + 1) * iv % mod, (i + k - m + 1) * iv % mod};
	}
	cout << ans[1] << '\n';
	return 0;
}
```
