思维上还是比较绕的，看了两个多小时的 **TJ** 才看懂，但是代码并不复杂。

# Subtask 1

显然最多只能使用 $ 2 $ 种颜色进行构造，也就是说只需要考虑同色和异色的情况。这里我们将不相邻的同色也归为异色。

那么显然所有满足 $ a_{u,v} = a_{v,u} = 1 $ 的点 $ u $ 和 $ v $ 一定是同色且相邻的，这里可以直接用并查集合并成一个色块。

然后我们会发现剩下的任意两个色块都是相邻且异色的，此时随便挑一个色块作为树根，把剩下的都拼接上去即可。

这些可以全部使用并查集实现。

## Analyses：

> 相应时间复杂度 $ \Theta (\alpha N^2) $。
>
> 相应空间复杂度 $ \Theta (N^2) $。

***

# Subtask 2

这里树的结构已经确定了，那么只需要为每个节点分配一个合法的颜色即可。

首先按顺序遍历整条链，假设遍历到了 $ i $，也就是说 $ [1,i - 1] $ 的颜色已经确定了。

此时假设存在 $ j \in [1,i - 1] $ 与 $ i $ 同色，那么一定有 $ a_{j,i - 1} = a_{j,i} $。

可以反过来利用这个性质，假设 $ j $ 是 $ [1,i - 1] $ 中最大的满足 $ a_{j,i - 1} = a_{j,i} $ 的位置，很显然 $ i $ 与 $ j $ 必定同色。

:::info[证明]

当 $ j = i - 1 $ 时，显然有 $ a_{i - 1,i - 1} = a_{i - 1,i} = 1 $，结论成立。

考虑反证法，假设存在 $ j \in [1,i - 2] $ 是最大的满足 $ a_{j,i - 1} = a_{j,i} $，

首先 $ i - 1 $ 与 $ i $ 必定异色，否则 $ j $ 不会是最大的，与已知条件冲突。

其次由于 $ i $ 与 $ j $ 异色，故比存在一个点 $ k \in [j + 1,i - 2] $ 满足 $ k $ 与 $ i $ 同色，

此时 $ k $ 依然会满足 $ a_{k,i - 1} = a_{k,i} $，那么 $ j $ 也不会是最大的，与已知条件冲突。

故假设不成立，结论成立。

:::

因此我们可以从 $ i - 1 $ 开始倒序遍历查找第一个满足条件的位置，将颜色转移给 $ i $，若没找到那就再新开一个颜色即可。

## Analyses：

> 相应时间复杂度 $ \Theta (N^2) $。
>
> 相应空间复杂度 $ \Theta (N^2) $。

***

# Subtask 3

满分其实就是把以上两个部分分结合起来。

**Subtask 1** 探讨了如何建图，**Subtask 2** 研究了如何染色。

满分首先用一个并查集 $ d1 $ 合并所有 $ a_{u,v} = a_{v,u} = 1 $ 的点对 $ (u,v) $，

然后再用一个并查集 $ d2 $ 连接各个色块的“根”，从而构造一棵关于 $ d1 $ 中各个色块的生成树，

除此之外还要再用一个并查集 $ d3 $ 维护各个节点之间的染色情况。

最后把 $ d1 $ 和 $ d3 $ 合并一下就可以得到总的染色方案了。

其实直接用一个并查集维护 $ d1 $ 和 $ d3 $ 也能做，不过分开来将染色关系无向化会更清晰一点。

这里重点讲解一下树上染色的方法。

首先同样钦定一个色块为根，然后对于**每一个色块**的子树跑一遍 **dfs**，同时将其于子树中理论上应该同色的色块合并。

最后只需要统一再染个色即可。

那么如何 **dfs**。

考虑用类似 **Subtask 2** 的方法，将子树根 $ rt $ 微扰到它的一个子节点 $ son $​ 上，然后遍历 $ son $ 的子树中的每一个节点 $ u $，

此时假如满足 $ a_{u,rt} = a_{u,son} $ 且 $ u \neq son $，那么只会有两种情况：$ rt $ 与 $ son $ 同色或者 $ rt $ 与 $ u $ 同色。

那么如何判掉 $ rt $ 与 $ son $ 同色的情况，至于 $ rt $ 与 $ son $ 同色而与 $ u $ 异色的情况会在 **dfs** $ son $ 的时候间接合并到 $ rt $ 上。

此时需要再借助一个点 $ fa $，也就是 $ u $ 的父节点。

假如 $ rt $ 与 $ son $ 同色，那么一定会有 $ a_{fa,son} = a_{fa,rt} $，直接判掉即可。

## Analyses：

> 总时间复杂度 $ \Theta (\alpha N^2) $。
>
> 总空间复杂度 $ \Theta (N^2) $。

:::success[Code]

```cpp
/* reference : @Luogu.Add_Catalyst (690722) */
/* construct : NOV 18-19'25 */
#include	<algorithm>
#include	<iostream>
#include	<vector>
using namespace std;
using pii = pair<int,int>;
constexpr int maxn = 3e3+4;

int t, n;
struct DSU
{
	int h[maxn];
	int rt[maxn];
	void build (int n)
	{
		for (int i = 1; i <= n; i++)
		{
			h[i] = 1;
			rt[i] = i;
		}
	}
	int find (int x)
	{
		if (rt[x] == x)
			return x;
		else
			return rt[x] = find (rt[x]);
	}
	void unite (int x, int y)
	{
		if ((x = find (x)) == (y = find (y))) return ;
		if (h[x] < h[y])
			rt[x] = y;
		else
		{
			rt[y] = x;
			if (h[x] == h[y])
				h[x]++;
		}
	}
}
d1, d2, d3;				// d1 for adjacent node,d2 for tree construction,d3 for dyeing color
int col[maxn];
int a[maxn][maxn];
vector<int> G[maxn];

void dfs (int u, int fa, int son, int rt)
{
	if (son != u && a[u][son] == a[u][rt] && a[fa][son] != a[fa][rt])
		d3.unite(u, rt);
	for (auto v : G[u]) if (v != fa)
		dfs (v, u, son, rt);
}

signed main (void)
{
	cin >> t >> n;
	for (int i = 1; i <= n; i++)
	{
		for (int j = 1; j <= n; j++)
			cin >> a[i][j];
	}
	if (t == 1)
	{
		d1.build(n);
		for (int i = 1; i <= n; i++)
		{
			for (int j = 1; j <= n; j++)
			{
				if (a[i][j] & 1)
					d1.unite(i, j);
			}
		}
		for (int i = 1; i <= n; i++)
		{
			if (d1.find(i) == d1.find(1))
				cout << 1 << ' ';
			else
				cout << 2 << ' ';
		}
		cout << endl;
		for (int i = 1; i <= n; i++) if (d1.find(i) == i)
		{
			if (d1.find(i) != d1.find(1))
				cout << 1 << ' ' << i << endl;
			for (int j = 1; j <= n; j++) if (d1.find(j) == i && j != i)
				cout << i << ' ' << j << endl;
		}
	}
	else if (t == 2)
	{
		for (int i = 1; i <= n; i++)
		{
			for (int j = i - 1; j; j--) if (a[j][i] == a[j][i - 1])
			{
				col[i] = col[j];
				break;
			}
			if (!col[i])
				col[i] = i;
			cout << col[i] << ' ';
		}
		cout << endl;
		for (int i = 1; i < n; i++)
			cout << i << ' ' << i + 1 << endl;
	}
	else
	{
		d1.build(n);
		for (int i = 1; i <= n; i++)
		{
			for (int j = 1; j <= n; j++)
			{
				if (a[i][j] == 1)
					d1.unite(i, j);
			}
		}
		d2.build(n);
		vector<pii> e;
		for (int i = 1; i <= n; i++) if (d1.find(i) == i)
		{
			for (int j = 1; j <= n; j++) if (d1.find(j) == j)
			{
				if (a[i][j] == 2 && d2.find(i) != d2.find(j))
				{
					d2.unite(i, j);
					e.emplace_back(i, j);
					G[i].emplace_back(j);
					G[j].emplace_back(i);
				}
			}
		}
		d3.build(n);
		for (int i = 1; i <= n; i++) if (d1.find(i) == i)
		{
			for (auto j : G[i])
				dfs (j, i, j, i);
		}
		for (int i = 1; i <= n; i++) if (d1.find(i) != i)
		{
			d3.unite(i, d1.find(i));
			e.emplace_back(i, d1.find(i));
		}
		for (int i = 1; i <= n; i++)
			cout << d3.find(i) << ' ';
		cout << endl;
		for (auto [u, v] : e)
			cout << u << ' ' << v << endl;
	}
	return 0;
}

signed main (void)
{
	// freopen ("color.in", "r", stdin);
	// freopen ("color.out", "w", stdout);
	return pts100::main ();
}
```

:::
