### 解题思路
看到题目的限制，感觉比较奇怪，于是考虑转化题意。发现 $a$ 和 $c$ 之间没有边当且仅当对于所有 $b$，$a$ 和 $b$ 都没有连边，考虑建补图。

那么题意转化为求最少增或删边使得图由若干个团组成。同时我们注意到 $n\le 16$，所以我们猜测需要状压。设 $f_S$ 为使得 $S$ 集合内的点全都包含在一个团内的最小贡献，但是容易发现的是在合并的时候会将待合并的两个集合之间的边删两次，如果要算这个的贡献的话就会使得复杂度不可接受。

我们考虑对其继续转化。如果不考虑删边就不会重复，所以考虑一开始把边全删掉。这样子就相当于省去了删边，对于加一条边，如果是补图上的边，则把贡献减少 2，相当于避免了先删掉再加上的情况，这样子合并的时候就避免了考虑中间删了重复的边。

那么我们预处理每个集合变成团的贡献，然后直接枚举子集转移即可，复杂度为 $\mathcal{O}(3^n)$。

注意我们需要删掉所有的边，最后给贡献增加补图的边数即可。

### 具体实现
```cpp
#include <bits/stdc++.h>
using i16 = short;
using i64 = long long;
using ui32 = unsigned int;
using ui64 = unsigned long long;
using namespace std;
const int N = 20, N2 = 2e5 + 5;
int T = 1, n, m, v[N][N], p[N][2], a, b, c[2], w[N2], f[N2];
void dfs (int dep, int si)
{
	if (dep > n)
	{
		w[si] = c[0] * (c[0] - 1) / 2;
		for (int i = 1; i <= c[0]; ++ i)
			for (int j = i + 1; j <= c[0]; ++ j)
				if (v[p[i][0]][p[j][0]])
					w[si] -= 2;
		f[si] = w[si];
		return;
	}
	p[++ c[0]][0] = dep;
	dfs (dep + 1, si << 1 | 1);
	-- c[0];
	p[++ c[1]][1] = dep;
	dfs (dep + 1, si << 1);
	-- c[1];
}
void solve ()
{
	cin >> n >> m;
	for (int i = 1; i <= m; ++ i)
		cin >> a >> b,
		v[a][b] = v[b][a] = 1;
    for (int i = 1; i <= n; ++ i)
        for (int j = 1; j <= n; ++ j)
                v[i][j] ^= 1;
	dfs (1, 0);
	for (int i = 1; i < (1 << n); ++ i)
		for (int j = i; j; j = (j - 1) & i)
			f[i] = min (f[i], f[j] + f[i ^ j]);
	cout << f[(1 << n) - 1] + (n - 1) * n / 2 - m;
}
signed main ()
{
	while (T --)
		solve ();
	return 0;
}
```
