# P8189 Redistributing Gifts G

询问本质上是两个独立子问题，一个子问题相当于给定一个有向图，求将其划分为若干环的方案数。由于 $n$ 很小，考虑状压。一个显然的 DP 是设 $f_S$ 表示目前选了点集 $S$，**最后选的环包含点集中编号最小的点**的方案数。这样子设 DP 就不会有算重的问题（因为两个不交的环一定有顺序地选取）。设 $g_S$ 表示在点集 $S$ 中划分环的方案数，于是转移方程就是：

$$
f_S=\sum_{T\subseteq S,\text{lowbit}(S)=\text{lowbit}(T)} g_Tf_{S/T}
$$

使用子集枚举可以做到 $O(3^n)$。

之后考虑求 $g$。设 $h_{S,u}$ 表示已经选了点集 $S$，路径终点为 $u$，**起点为点集中编号最小的点**。那么：

$$
u>\text{lowbit}(S)\\
h_{S,u}=\sum_v[(v,u)\text{\ is\ existent}]h_{S/u,v}\\
g_S=\sum_u [(u,\text{lowbit}(S))\text{\ is\ existent}]h_{S,u}
$$

时间复杂度 $O(n^22^n)$，总共 $O(n^22^n+3^n)$。

## AC Code

```cpp
#include <bits/stdc++.h>
#define int long long
#define pii pair <int , int>
#define fir first
#define sec second
using namespace std;
const int N = 18 , M = 1 << N , inf = 1e18 + 7;
int n , q;
vector <int> G[N];
int f[M][N] , g[M] , w[M] , low[M];
signed main ()
{
	ios::sync_with_stdio (0);
	cin.tie (0) , cout.tie (0);
	cin >> n;
	for (int i = 1;i <= n;i ++)
	{
		bool fl = 1;
		for (int j = 1;j <= n;j ++)
		{
			int x;
			cin >> x;
			if (fl) G[i - 1].push_back (x - 1);
			if (x == i) fl = 0;
		}
	}
	for (int i = 0;i < n;i ++) f[1 << i][i] = 1;
	int A = 1 << n;
	for (int S = 1;S < A;S ++)
	{
		if (S & 1) low[S] = 0;
		else low[S] = low[S >> 1] + 1;
		for (int u = 0;u < n;u ++) if (S >> u & 1)
		{
			for (int v : G[u]) if (!(S >> v & 1) && v > low[S])
				f[S | (1 << v)][v] += f[S][u];
			for (int v : G[u]) if (v == low[S])
				w[S] += f[S][u];
		}
	}
	g[0] = 1;
	for (int S = 1;S < A;S ++)
	{
		for (int T = S;T;T = S & (T - 1))
			if (low[T] == low[S])
				g[S] += g[S ^ T] * w[T];
	}
	cin >> q;
	while (q --)
	{
		string s;
		cin >> s;
		int S = 0;
		for (int i = 0;i < n;i ++)
			if (s[i] == 'H') S |= (1 << i);
		cout << g[S] * g[(A - 1) ^ S] << '\n';
	}
	return 0;
}
```
