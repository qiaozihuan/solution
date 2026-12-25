# [P5563 [Celeste-B] No More Running](https://www.luogu.com.cn/problem/P5563)

本做法截止至 2024/11/15 [最优解榜一](https://www.luogu.com.cn/record/188865256)。

## $\text{Description}$

给定一棵 $n$ 个节点的带边权树，求对于每个节点 $u$，以 $u$ 为端点的路径长度 **在模 $k$ 意义下** 最长为多少。

数据范围：$1 \leq n \leq 10 ^ 5$, $k \in \{2, 32, 65536\}$。

## $\text{Solution}$

### 前置知识

- [**点分治**](https://www.luogu.com.cn/problem/P3806)

### 符号约定

- $|u|$：$u$ 所在的集合大小，在本题的语境中特指 $u$ 连通块点集的大小。
- $\operatorname{dis}(u, v)$：$u \rightarrow v$ 路径的长度，在本题中是在模 $k$ 意义下的。

### 分析

树上路径问题一般考虑点分治，点分治的套路不再赘述，我们考虑如何统计答案。

对于一个节点 $u$，以 $u$ 为端点的路径以下两部分：

- 以 $u$ 为点分治中心时，由 $u$ 延展到 $u$ 所在连通块的所有路径。
- 其他点分治中心在 $\text{DFS}$ 扫到 $u$ 时所走的路径。

对于第一类路径的统计是非常容易的，如何统计第二类路径？

一种做法是，在点分治路径统计完成后，对于 $u$ 连通块中的每个节点 $v$，计算 $v$ 到 $u$ 子树中 $v_0$ 的距离并使用它更新 $v$，需要注意 $v$ 和 $v_0$ 不可以在 $u$ 的同一棵子树内。

纯暴力计算一次的时间复杂度就是 $O(|u| ^ 2)$ 的。

可以考虑使用一个数据结构维护分治中心 $u$ 的连通块，该数据结构包含 $u$ 到连通块的所有路径的长度。

在计算 $u$ 的每棵子树中的点前，先把该子树中的所有路径从该数据结构中删除，然后统计模 $k$ 意义下的 $\max{\operatorname{dis}(u, v) + \operatorname{dis}(u, v_0)}$，容易发现这个式子 $< 2k$，即最多只会溢出一次。

- 如果溢出了 $0$ 次，那么 $\operatorname{dis}(u, v_0) < k - \operatorname{dis}(u, v)$ 最大时原式最大。
- 如果溢出了 $1$ 次，那么 $\operatorname{dis}(u, v_0) < k < 2k - \operatorname{dis}(u, v)$ 最大时原式最大，即此时对 $\operatorname{dis}(u, v_0)$ 无限制。

因此我们维护一个有序的，可删除的数据结构统计 $\operatorname{dis}(u, v_0)$，每次二分查找最大的满足要求的值即可。

这样计算一次的时间复杂度就是 $O(|u|p)$ 的，其中 $O(p)$ 是数据结构进行一次操作的时间复杂度。

倘若使用平衡树来实现，则总的时间复杂度是 $O(n \log ^ 2 n)$ 的。[代码](https://www.luogu.com.cn/paste/qitwfqwv)

### 优化

在其他题解中大多使用 `std::multiset` 来维护 $u$ 所在的连通块，也有人用 `__gnu_pbds::tree` 来优化，但不要忘记一个传奇数据结构：

$$\texttt{std::bitset 永远的神！}$$

注意到本题的 $k$ 较小，因此可以使用 `std::bitset` 开一个桶来维护，**注意这个桶下标 $i$ 的位置储存的是 $k - 1 - i$**，即这是一个反向的桶，因为 `std::bitset` 只有 `_Find_first()` 和 `_Find_next()` 操作，无法查询最大值。

计算一个节点 $u$ 的时间复杂度为 $O(\frac{k}{w} \times |u|)$，因此总时间复杂度为 $O(\frac{k}{w} \times n \log n)$，且由于 `std::bitset` 使用了硬件指令优化，常数极小，实测比平衡树快了五倍。

### $\text{tricks}$

- 由于 $k$ 是 $2$ 的整数幂，因此可以用按位与来替代取模。
- 可以在每一层点分治时记录子树的 $\text{DFN}$ 序，后续的遍历枚举 $\text{DFN}$ 序列即可，从而减小常数。
- [数据生成器](https://www.luogu.com.cn/paste/ad3gic2s)。

## $\text{Code}$

非关键代码进行了轻度压行，但总体上可读性应该尚可，如有需要，可以自己格式化一下。

```cpp
#include <bits/extc++.h>

#define inline __always_inline
template <typename T> inline void chkmax(T &x, const T &y) { if (x < y) x = y; }
template <typename T> inline void read(T &x)
{
	char ch;
	for (ch = getchar(); !isdigit(ch); ch = getchar());
	for (x = 0; isdigit(ch); ch = getchar()) x = x * 10 + (ch - '0');
}
const int MaxN = 1e5 + 5, MaxA = 65536;

struct edge_t { int v, w; }; std::vector<edge_t> graph[MaxN];
inline void add_edge(int u, int v, int w) { graph[u].push_back({v, w}), graph[v].push_back({u, w}); }
int n, mod, rt; char vis[MaxN];
int Size(int u, int fa)
{
	int s = 1;
	for (auto &&[v, w] : graph[u]) if (!vis[v] && v != fa) s += Size(v, u);
	return s;
}
int Root(int u, int fa, int sum)
{
	int su = 1, sv, max = 0;
	for (auto &&[v, w] : graph[u]) if (!vis[v] && v != fa) su += sv = Root(v, u, sum), chkmax(max, sv);
	chkmax(max, sum - su); if (max <= sum >> 1) rt = u; return su;
}
inline int Root(int u) { Root(u, 0, Size(u, 0)); return rt; }
int seq[MaxN], dis[MaxN], max[MaxN], t[MaxN], cnt[MaxA], top;
std::bitset<MaxA> rev;
inline void add(int d) { if (!cnt[d]++) rev[mod - d] = 1; }
inline void del(int d) { if (!--cnt[d]) rev[mod - d] = 0; }
void Dis(int u, int fa, int d)
{
	seq[top] = u, add(dis[top++] = d), chkmax(max[u], d);
	for (auto &&[v, w] : graph[u]) if (!vis[v] && v != fa) Dis(v, u, (d + w) & mod);
}
inline void calc(int u)
{
	vis[u] = 1, top = 0;
	for (auto &&[v, w] : graph[u]) if (!vis[v]) Dis(v, u, w), t[v] = top;
	for (int i = 0; i < top; i++) chkmax(max[u], dis[i]);
	chkmax(max[u], mod - (int)rev._Find_first()); 
	top = 0;
	for (auto &&[v, w] : graph[u])
		if (!vis[v])
		{
			for (int i = top; i < t[v]; i++) del(dis[i]);
			for (int i = top; i < t[v]; i++)
			{
				const int &u = seq[i], &exp = dis[i], &a = rev._Find_first(), &b = rev._Find_next(exp - 1);
				if (a != MaxA) chkmax(max[u], exp + mod - a & mod);
				if (b != MaxA) chkmax(max[u], exp + mod - b);
			}
			for (int i = top; i < t[v]; i++) add(dis[i]);
			top	= t[v];
		}
	while (top != 0) del(dis[--top]);
}
void dfs(int u)
{
	calc(u);
	for (auto &&[v, w] : graph[u]) if (!vis[v]) dfs(Root(v));
}
int main()
{
	read(n), read(mod), mod--;
	for (int i = 1, u, v, w; i < n; i++) read(u), read(v), read(w), add_edge(u, v, w & mod);
	dfs(Root(1));
	for (int i = 1; i <= n; i++) printf("%d\n", max[i]);
	return 0;
}
```
