需要维护：动态加边，链覆盖，链查。

骗你的，根本不需要动态。

我们先将操作离线下来，用一个并查集来维护，将一操作还不在一个连通块内的点连起来。

注意最后没有保证连出来是一棵树，所以我们将所有不在一个连通块的都连一条边到根就行。

现在就是一棵树了，我们对其树剖，需要维护的就是简单的链改和链查。

注意把边权转成点权，时间复杂度 $O(n\log^2 n)$。

:::success[Code]
```c++
i64 find (i64 x) noexcept {return s[x] == x ? x : s[x] = find (s[x]);} /*并查集*/

void dfs1 (i64 u, i64 dad) noexcept {
	size[u] = 1, fa[u] = dad, dep[u] = dep[dad] + 1;
	
	for (auto it : G[u]) {
		if (it != dad) {
			dfs1 (it, u), size[u] += size[it];
			if (size[it] > size[son[u]]) son[u] = it;	
		}
	}
} /*树剖*/

void dfs2 (i64 u, i64 dad) noexcept {
	if (son[u]) {
		id[son[u]] = ++dfn, top[son[u]] = top[u], rev[dfn] = son[u];
		dfs2 (son[u], u);
	}
	
	for (auto it : G[u]) {
		if (!id[it]) {
			id[it] = ++dfn, top[it] = it, rev[dfn] = it;
			dfs2 (it, u);
		}
	}
} /*树剖*/

inline void upd (i64 x, i64 y) noexcept {
	while (top[x] != top[y]) {
		if (dep[top[x]] < dep[top[y]]) std::swap (x, y);
		Tr.change (1, 1, n, id[top[x]], id[x]);
		x = fa[top[x]];
	}
	
	if (dep[x] < dep[y]) std::swap (x, y);
	if (id[y] + 1 <= id[x])
		Tr.change (1, 1, n, id[y] + 1, id[x]);
} /*将两点的路径覆盖成 1，注意转成点权*/

inline i64 ask (i64 x, i64 y) noexcept {
	i64 res = 0/*这个是已经覆盖的长度*/, w = 0;
	while (top[x] != top[y]) {
		if (dep[top[x]] < dep[top[y]]) std::swap (x, y);
		res += Tr.query (1, 1, n, id[top[x]], id[x]),
		w += dep[x] - dep[top[x]] + 1;
		x = fa[top[x]];
	}
	
	if (dep[x] < dep[y]) std::swap (x, y);
	w += dep[x] - dep[y]; /*这个是一共的长度*/
	if (id[y] + 1 <= id[x])
		res += Tr.query (1, 1, n, id[y] + 1, id[x]);
	return w - res;
} /*查询两点路径*/

int main() noexcept{
	read (n, q);

	for (i32 i = 1; i <= n; i++) s[i] = i;
	for (i32 i = 1; i <= q; i++) {
		read (g[i].op, g[i].x, g[i].y);
		i64 x = find (g[i].x), y = find (g[i].y);
		if (x != y && g[i].op == 1)	
			s[x] = y, 
			G[g[i].x].push_back (g[i].y), G[g[i].y].push_back (g[i].x); /*如果不在一个连通块，那么我们先预处理合并*/
	}
	
	for (i32 i = 1; i <= n; i++) 
		if (find (i) != find (1))
			G[1].push_back (i), G[i].push_back (1),
			s[find (i)] = find (1); /*最后连出来可能不是一棵树，为了方便树剖，我们连一条边，对结果不会有影响*/ 
	
	dfs1 (1, 0);
	id[1] = ++dfn, top[1] = 1, rev[dfn] = 1;
	dfs2 (1, 0); /*树剖*/
	
	for (i32 i = 1; i <= n; i++) s[i] = i;
	
	for (i32 i = 1; i <= q; i++) {
		i64 x = find (g[i].x), y = find (g[i].y);
		if (g[i].op == 1) 
			if (x != y) s[x] = y;
			else upd (g[i].x, g[i].y);
		else 			
			put (x != y ? - 1 : ask (g[i].x, g[i].y));
	}/*查询*/
    return 0;
}
```
:::
