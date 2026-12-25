首先，考虑哪些情况会无法平局。

- Gennady 可达状态均为无法平局。
- Georgiy 可达状态存在无法平局。

设 $f_{p=0/1,u}$ 表示在点 $u$，$0$ 表示目前 Gennady 操作，$1$ 表示目前 Georgiy 操作，该状态是否平局。

考虑建反图跑拓扑排序，具体的：

初始所有状态都设为可能平局。当一种状态不可能平局时被加入队列，显然入度为零的点是不可能平局的。除此之外：

- 当 $p=0$ 时 $f_{1,v}=0$。
- 当 $p=1$ 且 $deg_v>0$ 时 $deg_v\gets deg_v-1$。
- 当 $p=1$ 且 $deg_v=0$ 时 $f_{0,v}=0$（可达状态均被加入队列，即全部都无法平局）。

之后对无法平局的状态跑一般的有向图博弈，当可达状态。

设 $g_{p,u}$ 表示该状态（同上）的输赢（$0/1$），$deg_{p,u}$ 表示 $g_{p,u}$ 可达状态数量（不算平局）。那么：

$$
deg_{p,u}=\sum_{u\gets v} [f_{1-p,v}=0]
$$

跑拓扑时也要判是否平局。

最后，除了 $f$ 得到的平局，在跑第二次拓扑时也会得到平局。而因为此时也是平局，Georgiy 会放弃平局并选择不平局，这时 Georgiy 只能走必败态（有必胜态 Georgiy 已经赢了），Gennady 就可以获胜。

:::success[AC Code]
```cpp
#include <bits/stdc++.h>
using namespace std;
const int N = 2e5 + 5;
int n , m;
int id[N];
string s;
vector <int> G[N];
bool g[2][N] , f[2][N] , vis[2][N];
int deg[N] , deg_[N] , d[2][N];
queue <pair <bool , int> > q;
signed main ()
{
	ios::sync_with_stdio (0);
	cin.tie (0) , cout.tie (0);
	cin >> n >> m;
	for (int i = 1;i <= m;i ++)
	{
		int u , v;
		cin >> u >> v;
		G[v].push_back (u);
		deg[u] ++ , deg_[u] ++;
	}
	for (int i = 1;i <= n;i ++) if (!deg_[i])
	{
		q.push ({0 , i});
		q.push ({1 , i});
	}
	else f[0][i] = f[1][i] = 1;
	while (!q.empty ())
	{
		bool p = q.front ().first;
		int u = q.front ().second;
		q.pop ();
		for (int v : G[u]) if (f[!p][v])
		{
			if (p == 0) f[!p][v] = 0 , q.push ({!p , v});
			else if (p == 1 && !--deg[v]) f[!p][v] = 0 , q.push ({!p , v}); 
		}
	}
	for (int i = 1;i <= n;i ++)
	{
		if (!deg_[i])
		{
			vis[0][i] = vis[1][i] = 1;
			q.push ({0 , i});
			q.push ({1 , i});
		}
		if (!f[0][i]) for (int v : G[i]) d[1][v] ++;
		if (!f[1][i]) for (int v : G[i]) d[0][v] ++; 
	}
	while (!q.empty ())
	{
		bool p = q.front ().first;
		int u = q.front ().second;
		q.pop ();
		for (int v : G[u]) if (!f[!p][v])
		{
			d[!p][v] --;
			if (!vis[!p][v] && !g[p][u]) vis[!p][v] = g[!p][v] = 1 , q.push ({!p , v});
			else if (!vis[!p][v] && !d[!p][v]) vis[!p][v] = 1 , g[!p][v] = 0 , q.push ({!p , v}); 
		}
	}
	for (int i = 1;i <= n;i ++)
	{
		if (!vis[0][i]) g[0][i] = 1;
		if (!vis[1][i]) g[1][i] = 0;
	}
	for (int p = 0;p < 2;p ++)
	{
		for (int u = 1;u <= n;u ++)
		{
			if (!f[p][u]) cout << (g[p][u] ? "W" : "L");
			else cout << "D";
		}
		cout << '\n';
	}
	return 0;
}
```
:::
