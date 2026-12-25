首先，我们先要考虑一下攻击策略。有一个策略是划定一个血线，对每个怪物都去攻击那么多次，然后观察是否有怪物死亡，如果没有就换一个怪物继续攻击。

然后我们就考虑如何划定血线。我们发现没有什么很好的贪心策略那个帮助我们划定攻击的血线，那就考虑用动态规划来求最优解。

先考虑最劣的情况：我们划定的血线为 $a_i$，那我们就需要攻击血量大于 $a_i$ 的怪物和一个血量为 $a_i$ 的怪物。我们设这一个数量为 $x$，那么这一次攻击的代价就为 $x \times a_i$。

已知一共有 $n$ 个怪物，先对 $a_i$ 从小到大排序，这样方便求解血量大于等于划定血线的怪物数量，也方便后续处理。我们考虑设 $f_{i,j}$ 表示前 $i$ 个怪物，已经击杀了 $j$ 个，且当前划定的血线为 $a_i$，需要的最少攻击次数。然后我们可以推出一个状态转移方程为 

 $$ f_{i, j} = \min_{k < i}\{f_{k, j - 1} + a_i \times (n - i + 1)\}$$
 
但是这个方程是有问题的，上一次划定血线时，我们已经攻击了所有血量大于等于 $a_k$ 的怪物，那这一次所需要攻击的次数是需要减去上一次的影响的。所以，正确的状态转移方程为

 $$ f_{i, j} = \min_{k < i}\{f_{k, j - 1} + (a_i - a_k) \times (n - i + 1)\}$$
 
此时我们的时间复杂度是 $O(n^3)$ ，显然过不了，我们要考虑优化。我们发现这个式子很想斜率优化的式子，于是我们可以使用斜率优化。我们先不考虑取最小值的问题，直接把式子展开、变形。此时我们可以得到 $f_{i, j} - a_i \times (n - i + 1) + a_k \times (n - i + 1) = f_{k, j - 1}$。

对比 $y = kx + b$，我们可以得到 $y = f_{k, j - 1}$，$k = n - i + 1$，$x = a_k$，$b = f_{i, j} - a_i \times (n - i + 1)$，然后斜率优化即可。但是这里我们的斜率是递减的，所以我们实际上要维护一个单调栈，而不是单调队列。同时计算斜率时会爆 ```long long```，需要用 ```__int128```。

代码如下
```cpp
#include <bits/stdc++.h>

#define ll long long
#define lll __int128

using namespace std;

namespace IO
{
	void read() {}
	template <typename T1, typename ...T2>
	void read(T1 &n, T2 &...m)
	{
		T1 op = 1;
		char c;
		while (isdigit(c = getchar()) == false)
			if (c == '-') op = -1;
		n = c ^ 48;
		while (isdigit(c = getchar()))
			n = (n << 1) + (n << 3) + (c ^ 48);
		n *= op;
		return read(m...);
	}
}

using IO::read;

namespace Solve
{
	const int MaxN = 2e3;
	
	ll f[MaxN + 10][MaxN + 10], a[MaxN + 10];
	int q[MaxN + 10], h, t;
	
	lll dx(int i, int j) {return a[j] - a[i];}
	lll dy(int id, int i, int j) {return f[j][id] - f[i][id];}
	
	void Sol()
	{
		int n, m;
		read(n, m);
		for (int i = 1; i <= n; ++i)
			read(a[i]);
		sort(a + 1, a + n + 1);
		memset(f, 0x3f, sizeof f);
		f[0][0] = 0;
		for (int j = 1; j <= m; ++j)
		{
			h = 1, t = 0;
			for (int i = 1; i <= n; ++i)
			{
				while (h < t && dy(j - 1, q[t - 1], q[t]) * dx(q[t], i - 1) >= dy(j - 1, q[t], i - 1) * dx(q[t - 1], q[t]))
					--t;
				q[++t] = i - 1;
				while (h < t && dy(j - 1, q[t - 1], q[t]) >= dx(q[t - 1], q[t]) * (n - i + 1))
					--t;
				int id = q[t];
				f[i][j] = f[id][j - 1] + (a[i] - a[id]) * (n - i + 1);
			}
		}
		ll ans = LLONG_MAX;
		for (int i = 1; i <= n; ++i)
			ans = min(ans, f[i][m]);
		printf("%lld\n", ans);
	}
}

using Solve::Sol;

int main()
{
	Sol();
	return 0;
}
```
