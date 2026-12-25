[题面](https://www.luogu.com.cn/problem/P11801)

怎么全是倍增？来一发重链剖分的题解~

翻译一下就是给定一个无向图，每次询问从 $s$ 到 $t$ 的路径，路径上任意一点点权不小于此前经过的任何一个点的点权就有 $1$ 的代价，求最小代价。点权等于点的编号，这等价于点权为 $1$ 到 $N$ 的一个排列。

先考虑一次走怎么才是最优的。

![](https://cdn.luogu.com.cn/upload/image_hosting/mr8s6g1u.png)

如图，假设从 $5$ 开始，此时到 $1$ 和 $2$ 是不需要花费代价的。

那假如要扩展应该怎么扩展呢？直接说结论：选能一步到达的点里面权值最大的。假如我要到另一个比目前大但是比能到的最大的小的，因为是无向图，所以到了最大的之后一样可以回那个小的。

比如在图中我要到 $6$。花费 $1$ 的代价可以直接到 $6$ 也可以先去一次 $8$ 然后再回到 $6$。但如果我是要到 $7$ 呢？这样先到 $6$ 会多 $1$ 的代价，而先走 $8$ 是不劣的。

![](https://cdn.luogu.com.cn/upload/image_hosting/fa1pov71.png)

如此，我们维护每个点所有点权不大于自己的点构成的连通分量的邻域里点权最大的点。发现这构成了一棵树 $T_1$。

但是求答案不能简单地直接在这棵树上求，如 $s=1,t=2$ 可以直接通过 $3$ 连接，但若直接求 LCA，则会到 $7$，得到 $2$ 的错误代价。

如图 $T_2$ 是原图按 $\max(u,v)$ 为边权的最小生成树。

在 $T_2$ 上求简单路径 $(u,v)$ 上最大的点权 $k$，因为是最小生成树，所以 $k$ 也同时是路径 $(u,v)$ 在原图上最大点权的最小值。题目中点权即为点编号，所以等价于求 $T_1$ $u$ 到 $\ge k$ 的点的最短距离。因为是单调的所以可以重链剖分然后挂在链顶上二分查找。

但是这个 $k$ 有点难求。考虑猎奇做法，$T_2$ 不用直接维护最小生成树，而是用一个类似 Leafy Tree 的结构维护。每个非叶子节点维护其下方点权最大值，$(u,v)$ LCA 即可求 $k$。

![](https://cdn.luogu.com.cn/upload/image_hosting/z4hufmgu.png)

:::success[[Accepted](https://www.luogu.com.cn/record/295214282)]

```cpp
namespace fastIO
{
	// www.luogu.com.cn/paste/ntid3vxs
	// www.luogu.me/paste/ntid3vxs
}
using namespace std;
using fastIO::read;
using fastIO::write;
typedef long long ll;
typedef unsigned long long ull;
typedef long double ld;
typedef unsigned int ui;
#define maxn 200000
#define maxm 200000
#define maxq 200000
struct union_find
{
	// need vector
	typedef unsigned int ui;
	vector<ui> f, sz;
	void kuorong(ui nsz)
	{
		if (nsz > f.size())
		{
			ui st = f.size();
			f.resize(nsz);
			for (; st < nsz; st++) f[st] = st;
		}
		if (nsz > sz.size())
		{
			ui st = sz.size();
			sz.resize(nsz);
			for (; st < nsz; st++) sz[st] = 1;
		}
	} // 神人自适应并查集
	void clear()
	{
		f.clear();
		sz.clear();
	}
	ui find(ui x)
	{
		kuorong(x + 1);
		return find_inside(x);
	}
	ui find_inside(ui x) {return x == f[x] ? x : f[x] = find_inside(f[x]);}
	pair<bool, ui> merge(ui x, ui y)
	{
		kuorong(max(x, y) + 1);
		x = find(x), y = find(y);
		if (x == y) return {false, x};
		if (sz[x] > sz[y]) swap(x, y);
		f[x] = y;
		sz[y] += sz[x];
		return {true, y};
	}
	bool tong(ui x, ui y)
	{
		return find(x) == find(y);
	}
} bcj1, bcj2;
int n, m, q;
struct edge
{
	int u, v, w;
	bool operator < (const edge &obj) const
	{
		return w < obj.w;
	}
	edge(int u_, int v_) : u(u_), v(v_), w(max(u, v)) {}
};
vector<edge> eg;
vector<int> g[maxn + 1];
int tot;
// 纯粹的树剖地狱
// 神所创造的世界，并非完美……
void init()
{
	read(n, m, q);
	for (int i = 1; i <= m; i++)
	{
		int u, v;
		read(u, v);
		eg.emplace_back(u, v);
		g[u].push_back(v);
		g[v].push_back(u);
	}
}
int T1fa[maxn + 1];
int T1subroot[maxn + 1]; // 仅用于联系并查集和实际子树的根
vector<int> T1son[maxn + 1];
int top1[maxn + 1];
vector<int> gua[maxn + 1]; // 挂在重链上
int hson[maxn + 1];
int T1sz[maxn + 1];
int depT1[maxn + 1];
void dfs1(int u)
{
	// cerr << "into " << u << endl; 
	assert(1 <= u && u <= n);
	T1sz[u] = 1;
	hson[u] = 0;
	for (auto v : T1son[u])
	{
		depT1[v] = depT1[u] + 1;
		dfs1(v);
		T1sz[u] += T1sz[v];
		if (!hson[u] || T1sz[hson[u]] < T1sz[v]) hson[u] = v;
	}
}
void dfs1_tp(int u)
{
	if (hson[u]) top1[hson[u]] = top1[u], dfs1_tp(hson[u]);
	for (auto v : T1son[u]) if (v != hson[u]) top1[v] = v, dfs1_tp(v);
}
void getT1()
{
	for (int u = 1; u <= n; u++)
	{
		T1fa[u] = u;
		for (auto v : g[u])
		{
			if (v > u) T1fa[u] = max(T1fa[u], v); // 可以到达
			else T1fa[u] = max(T1fa[u], T1fa[T1subroot[bcj1.find(v)]]);
		}
		T1subroot[bcj1.find(u)] = u;
		for (auto v : g[u])
		{
			if (v > u || !bcj1.merge(u, v).first) continue;
			T1subroot[bcj1.find(u)] = u; // 连通块对应子树的根
		}
	}
	for (int u = 1; u <= n; u++) 
	{
		#ifdef debug
		cerr << u << " fa = " << T1fa[u] << endl;
		#endif
		if (T1fa[u] != u) T1son[T1fa[u]].push_back(u);
	}
	// + 重链上维护
	for (int u = 1; u <= n; u++) if (T1fa[u] == u) depT1[u] = 0, dfs1(u);
	for (int u = 1; u <= n; u++) if (T1fa[u] == u) top1[u] = u, dfs1_tp(u);
	for (int u = 1; u <= n; u++) gua[top1[u]].push_back(u); // 保证有序，可以二分查找
}
vector<int> T2son[2 * maxn + 1];
int T2fa[2 * maxn + 1], top2[2 * maxn + 1];
int depT2[2 * maxn + 1];
int T2subroot[2 * maxn + 1]; // 仅用于联系并查集和实际子树的根
int mxp[2 * maxn + 1];
int T2root;
int hs2[2 * maxn + 1], T2sz[2 * maxn + 1];
void dfsT2(int u)
{
    T2sz[u] = 1;
    hs2[u] = 0;
	mxp[u] = u > n ? 0 : u;
	for (auto v : T2son[u])
	{
        depT2[v] = depT2[u] + 1;
		dfsT2(v);
		mxp[u] = max(mxp[u], mxp[v]);
        T2sz[u] += T2sz[v];
        if (!hs2[u] || T2sz[v] > T2sz[hs2[u]]) hs2[u] = v;
    }
}
void dfsT2_tp(int u)
{
    if (hs2[u]) top2[hs2[u]] = top2[u], dfsT2_tp(hs2[u]);
    for (auto v : T2son[u]) if (v != hs2[u]) top2[v] = v, dfsT2_tp(v);
}
int T2_LCA(int x, int y)
{
    while (top2[x] != top2[y])
    {
        if (depT2[top2[x]] < depT2[top2[y]]) swap(x, y);
        x = T2fa[top2[x]];
    }
    if (depT2[x] < depT2[y]) swap(x, y);
    return y;
}
void getT2()
{
	sort(eg.begin(), eg.end());
	tot = n; // 已有 n 个点
	for (int i = 1; i <= n; i++) T2subroot[i] = i; // T2 上每个连通块对应的子树的根
	for (auto e : eg)
	{
		if (bcj2.tong(e.u, e.v)) continue;
		int fu = bcj2.find(e.u), fv = bcj2.find(e.v);
		int T2u = T2subroot[fu], T2v = T2subroot[fv];
		++tot; T2fa[T2v] = T2fa[T2u] = tot;
		T2son[tot].push_back(T2u);
		T2son[tot].push_back(T2v);
		bcj2.merge(tot, fu); bcj2.merge(tot, fv);
		T2subroot[bcj2.find(tot)] = tot; // 连通块对应子树的根
		// 构造 T2 树上结构
	} // 有点类似笛卡尔树，但对左右顺序无要求
	// 不依赖并查集内部关系的实现
	// + LCA
	T2root = ++tot;
	for (int i = 1; i < tot; i++) if (!T2fa[i]) T2fa[i] = T2root, T2son[T2root].push_back(i);
	depT2[T2root] = 0, dfsT2(T2root), top2[T2root] = T2root, dfsT2_tp(T2root);
}
// 这里是……地狱吗……
void solve()
{
	for (int i = 1; i <= q; i++)
	{
		int ans = 1;
		int s, t;
		read(s, t);
		// 求 LCA
		// s 重链往上跑
		int stlca = T2_LCA(s, t);
		int k = mxp[stlca];
        // write(k, ' ');
		while (s != T1fa[top1[s]] && top1[s] < k) ans += depT1[s] - depT1[T1fa[top1[s]]], s = T1fa[top1[s]];
		int to = *lower_bound(gua[top1[s]].begin(), gua[top1[s]].end(), k);
		if (depT1[s] > depT1[to]) ans += depT1[s] - depT1[to];
		write(ans, '\n');
	}
}
int main()
{
	init();
	getT1();
	getT2();
	solve();
	return 0;
}
// 看完还能绷住不笑的睡一觉起来自动变成白丝香甜软糯猫耳小萝莉
```

:::

总复杂度 $\mathcal{O}((n+q)\log n)$。

## 创作声明

本文遵循 [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/deed.zh-hans) 协议。

坚持原汁原味手工 CCB 一百年，没有 AI 辅助。

用到的工具：
- [Another Graph Editor](https://anacc22.github.io/another_graph_editor/)
- [Solution Formatter](https://tj.imken.dev/#/)

转载例如下：

> ```py
> [原文](https://www.luogu.com.cn/article/iz9cmbog)作者为 [clx201022](https://www.luogu.com.cn/user/552688)，转载人保证会遵循 [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/deed.zh-hans) 协议：以适当的方式署名，不以盈利为目的进行转载，并以相同方式共享。
> ```
