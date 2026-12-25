首先考虑怎么判 `infinity`。

我们容易给出一个超强结论：如果对于图中的每个点 $u$，都存在两个与它相邻的点 $v_1$ 和 $v_2$，使得 $a_{v_1}=0$ 且 $a_{v_2}=1$，那么输出 `infinity`。也就是说，如果图中每个点都与一个 $0$ 和一个 $1$ 直接相连，那么输出 `infinity`。

但是这个结论太强了，我们完全可以把上面的“图”换成连通块。

接着考虑，如果一个点 $u$ 与一个 $0$ 和一个 $1$ 直接相连，那么这个点的度数至少为 $2$；如果有许多这样的点 $u$ 连通了，那么连通块中必然存在环。于是我们给出了一个稍弱结论：如果图中存在一个环，且对于环上的任意点，与它相邻的两个点的 $a$ 值一个是 $0$，一个是 $1$，那么输出 `infinity`。

这意味着，如果我们给环定一个起始点，然后把环断成链，这条链只会有四种形态：

-	形态 $0$：$001100110011\dots$
-	形态 $1$：$011001100110\dots$
-	形态 $2$：$100110011001\dots$
-	形态 $3$：$110011001100\dots$

我们把形态为这四种之一的链称为“特殊链”。

知道了这个，我们就可以来说解法了。

对于每个原图中的点 $u$，在虚拟图中建点 $u_0$ 和 $u_1$。对于原图中的每条**无向**边 $(u,v)$，在虚拟图中建**有向**边 $(u_{a_v\oplus 1},v_{a_u})$ 和 $(v_{a_u\oplus 1},u_{a_v})$。这样建图的实际意义是：$u_i$ 表示 $u$ 在“特殊链”上的上一个点的 $a$ 值是 $i$，那么 $u$ 下一步就要走到一个 $a$ 值是 $i\oplus 1$ 的点上去。

容易发现，虚拟图中的任意一条链都对应着原图的一条特殊链，于是如果虚拟图中有环，那么输出 `infinity`；否则，输出四种形态的特殊链的最小长度 $+2$（链长度定义为边数，那么链上点数就是边数 $+1$，答案是点数 $+1$）。也正是因为这样，要特判答案是 $1$ 的情况。

可以用拓扑排序维护这个过程，时间复杂度 $O(n+m)$。

```cpp
#include <queue>
#include <cstdio>
#include <vector>
inline void read(int &x)
{
	x = 0;
	char c = getchar();
	while (c < '0' || c > '9')
		c = getchar();
	for (; c >= '0' && c <= '9'; c = getchar())
		x = (x << 3) + (x << 1) + (c & 15);
}
const int MAXN = 3e5 + 7;
int n, m, a[MAXN], d[MAXN << 1], dis[MAXN << 1], dans[4];
bool allsame = true, vis[MAXN << 1];
std::vector<int> g[MAXN << 1]; // 存图
std::queue<int> q;
inline bool topo() // 拓扑排序
{
	for (int i = 1; i <= (n << 1); ++i)
		!d[i] && (q.push(i), vis[i] = true);
	while (q.size())
	{
		int u = q.front(); q.pop();
		for (int v : g[u])
			if (vis[v]) // 有环
				return false;
			else if (!(--d[v]))
				q.push(v), dis[v] = std::max(dis[v], dis[u] + 1), vis[v] = true;
	}
	for (int i = 1; i <= (n << 1); ++i)
		if (!vis[i]) // 没遍历到，说明处于一个环中
			return false;
	return true;
}
int main()
{
	read(n), read(m);
	for (int i = 1; i <= n; ++i)
		read(a[i]), allsame &= (a[i] == a[1]);
	if (allsame) // 如果全部相同，答案为 1
		return putchar('1'), 0;
	for (int i = 1, u, v; i <= m; ++i) // 建虚拟图的反图，方便找最长链
		read(u), read(v), g[v + a[u] * n].push_back(u + (a[v] ^ 1) * n), g[u + a[v] * n].push_back(v + (a[u] ^ 1) * n), ++d[u + (a[v] ^ 1) * n], ++d[v + (a[u] ^ 1) * n];
	if (topo())
	{
		for (int i = 1; i <= n; ++i)
			dans[a[i] << 1] = std::max(dans[a[i] << 1], dis[i]), dans[(a[i] << 1) | 1] = std::max(dans[(a[i] << 1) | 1], dis[i + n]); // 四种形态的链最长长度
		printf("%d", std::min(std::min(dans[0], dans[1]), std::min(dans[2], dans[3])) + 2); // 取最小值并 + 2
	}
	else
		printf("infinity"); // 无解
	return 0;
}
```
