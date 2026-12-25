#### 题目大意

就是不断加边，然后判断加的边两端是否属于同一个边双，如果是的话，求边双的点数。

---

#### 思路

我们先想一下如果加的一条边刚好导致这两个点到一个边双中是什么情况。

它们一定是把边双缩点之后在一棵树上，然后新加了一条返祖或者横叉边，导致它们形成了一个环，变成边双。

然后继续往下想，如果我们可以高效率地把新的边双缩成点，保留在树上，我们就做完了。

但是这个高效率的缩点看起来不是很容易。

我们可以找到它们的 LCA（可以直接暴力跳，因为每跳一步点就少一个，可以保证时间复杂度），每次将更深的一个往上跳一步，然后更新边双大小 $siz$（初始化为 $1$）和并查集（维护边双，每个连通块代表一个边双）。具体的实现如下：

```cpp
int lca(int uu, int vv)
{
	uu = fd(uu), vv = fd(vv); 
    // 连接 uu 和 vv 并将 uu -> lca(uu, vv) -> vv -> uu 
    // 的环缩成点 (f 是并查集的数组，fa[i] 代表这个树上 i 的父亲)
    while (uu != vv)
	{
		if (dep[uu] < dep[vv]) swap(uu, vv);
		siz[fd(fa[uu])] += siz[uu];
		uu = f[uu] = f[fa[uu]];
        // 直接暴力往上跳，合并并查集代表在一个边双中
	} return siz[uu];
}
```

我们只要一开始按输入的顺序遍历所有边，如果这条边的两个端点不在同一个连通块中就加入这条边，然后就建出一棵树。

然后不断处理上述的情况即可。上面已经简单证过了暴力跳不会超时。

其余部分的实现是简单的，注意一开始的建树要包括询问中的边和 $f$ 数组作用的转换（从建树维护连通性到“缩点”时维护边双），两部分维护的不是一个东西。

```cpp
const int N = 5e5 + 50;
int n, m, p, fa[N], u[N], v[N], op[N], f[N];
int cnt, siz[N], dep[N], ans[N];
vector<int> g[N]; 

int fd(int x)
{
	if (x == f[x]) return x;
	return f[x] = fd(f[x]);
}
void dfs(int x, int pre)
{
	dep[x] = dep[pre] + 1;
	fa[x] = pre;
	for (auto v : g[x])
	{
		if (v == pre) continue;
		dfs(v, x);
	}
}
void mg(int x, int y) 
{
	g[x].push_back(y);
	g[y].push_back(x);
	x = fd(x), y = fd(y);
	f[x] = y;
}
int lca(int uu, int vv)
{
	uu = fd(uu), vv = fd(vv);
	while (uu != vv)
	{
		if (dep[uu] < dep[vv]) swap(uu, vv);
		siz[fd(fa[uu])] += siz[uu];
		uu = f[uu] = f[fa[uu]];
	} return siz[uu];
}
signed main()
{
	cin.tie(0)->sync_with_stdio(0);
	cin >> n >> m >> p, cnt = n;
	r(n) f[i] = i, siz[i] = 1; // f 维护连通性
	r(m + p)
	{
		cin >> u[i] >> v[i];
		if (fd(u[i]) != fd(v[i])) 
			mg(u[i], v[i]), op[i] = 1;
	} 
	r(n) if (!dep[i]) dfs(i, i);
	r(n) f[i] = i; // 现在维护的是边双，所以要重置
	r(m) if (!op[i]) lca(u[i], v[i]);
	r(p)
	{
		if (op[m + i]) { cout << "No\n"; continue; }
		cout << lca(u[m + i], v[m + i]) << "\n";
	}
	return 0;
}
```
