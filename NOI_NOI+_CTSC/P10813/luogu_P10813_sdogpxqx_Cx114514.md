### 题目链接：[【MX-S2-T4】换](https://www.luogu.com.cn/problem/P10813)

一道非常厉害的状压 DP。

重点在于这个 trick：

每次设定一个阈值 $p$，将序列中 $\le p$ 的设为 $0$，$> p$ 的设为 $1$，进行 $m$ 次操作。若对于 $1\le p\le V$ 操作后的序列均满足要求，则该序列满足要求。

证明：

若最终形成的序列不满足，则在操作结束后必然存在 $i<j$ 使得 $a_i>a_j$，若 $a_j\le k<a_i$，则此时操作后的序列必然存在 $a_i>a_j$，不符合条件。

不难预处理出所有 $01$ 序列最终是否满足条件，这部分时间复杂度为 $O\left(m2^n\right)$。

令 $g_{S}$ 表示 $S$ 这个 $01$ 序列最终是否满足条件，是为 $1$，否为 $0$；令 $f_{i,S}$ 表示当前 $k$ 是第 $i$ 大的数字，形成的 $01$ 序列 是 $S$ 的方案数。

随着 $k$ 的减小，$S$ 中 $1$ 的数量一定是不断增加的，因此 $S$ 是从它的所有子集转移过来的。

可以得到转移：

 $$f_{i,S} = g_{S} \times \sum\limits_{T\subset S}f_{i-1,T}$$ 

对于 $T$ 的求和类似于高维前缀和，转移时间复杂度为 $O\left(n^2 2^n\right)$。

令 $\mathbb{ALL}$ 表示全集。

最终的状态 $f_{i,\mathbb{ALL}}$ 表示的是序列中有 $i$ 个不同数字的答案，需要从 $V$ 种取值中选 $i$ 个，故最终答案为 $\sum\limits_{i=1}^{n}f_{i,\mathbb{ALL}} \times \binom{V}{i}$。

总时间复杂度为 $O\left(m2^n+n^22^n\right)$。

代码：

```cpp
#include <bits/stdc++.h>
#define int long long
using namespace std;

const int mod = 1e9 + 7;

int n, V, m, ans, p[505], q[505], a[25], g[1000005], f[25][1000005], s[25][1000005];

int Qpow(int t, int p)
{
	int Ans = 1;
	while (p)
	{
		if (p & 1) Ans = (Ans * t) % mod;
		t = (t * t) % mod;
		p /= 2;
	}
	return Ans;
}

int C(int A, int B)
{
	if (B > A) return 0;
	int Ans = 1, inv = 1;
	for (int i = 1; i <= B; i++)	
	{
		Ans = Ans * (A - i + 1) % mod;
		inv = inv * i % mod;
	}
	return Ans * Qpow(inv, mod - 2) % mod;
}

signed main()
{
	cin >> n >> V >> m;
	for (int i = 1; i <= m; i++)
		cin >> p[i] >> q[i];
	for (int i = 0; i < (1 << n); i++)
	{
		for (int j = 1; j <= n; j++)
			a[j] = 1 & (i >> (j - 1));
		for (int j = 1; j <= m; j++)
			if (a[p[j]] > a[q[j]]) swap(a[p[j]], a[q[j]]);
		g[i] = 1;
		for (int j = 1; j < n; j++)
			g[i] = g[i] & (a[j] <= a[j + 1]);
	}
	f[0][0] = g[0];
	for (int i = 1; i <= n; i++)
	{
		for (int j = 0; j < (1 << n); j++)
			s[i - 1][j] = f[i - 1][j];
		for (int j = 1; j <= n; j++)
			for (int k = 0; k < (1 << n); k++)
				if (k & (1 << (j - 1))) s[i - 1][k] = (s[i - 1][k] + s[i - 1][k - (1 << (j - 1))]) % mod;
		for (int j = 0; j < (1 << n); j++)
			if (g[j]) f[i][j] = (s[i - 1][j] - f[i - 1][j] + mod) % mod;
	}
	for (int i = 1; i <= n; i++)
		ans = (ans + C(V, i) * f[i][(1 << n) - 1]) % mod;
	cout << ans << endl;
	return 0;
}
```
