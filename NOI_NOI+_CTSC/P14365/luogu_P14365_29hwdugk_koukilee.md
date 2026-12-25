来发珂朵莉颜色段均摊。

因为树的形态是固定的，所以我们可以先把树离线建下来，再处理询问。

先树剖，如果放在一个序列上来，那么我们需要找到一个数据结构来维护满足 $s < t\wedge C_s > C_t$ 的对数。

容易发现，其实就是求的逆序对数量，用树状数组可以轻松实现。

至于将其放到序列上的操作，我们可以使用珂朵莉树实现。

复杂度合理的原因在于，存在**查询之后覆盖**的操作，[复杂度证明](https://oi-wiki.org/misc/odt/#%E5%A4%8D%E6%9D%82%E5%BA%A6%E5%88%86%E6%9E%90)。

总时间复杂度均摊 $O(n\log^2 n)$。

:::success[code]
```c++
struct ODT { /*珂朵莉板子*/
	struct Chtholly {
		i64 l, r; mutable i64 v;
		
		Chtholly (i64 L, i64 R = 0, i64 V = 0) : l (L), r (R), v (V) {}
	
		bool operator < (const Chtholly& nex) const {
			return l < nex.l;
		}
	} ;
	
	std::set <Chtholly> s;
	
	inline auto split (i64 pos) noexcept {
		auto it = s.lower_bound (Chtholly (pos));
		if (it != s.end () && it -> l == pos) return it;
		--it;
		i64 l = it -> l, r = it -> r, v = it -> v;
		s.erase (it), s.insert (Chtholly (l, pos - 1, v));
		return s.insert (Chtholly (pos, r, v)).first;
	} /*分裂*/
	
	inline void ins (i64 l, i64 r, i64 v) noexcept {
		s.insert (Chtholly (l, r, v));
	} /*插入*/
	
	void assign (i64 l, i64 r, i64 v) noexcept {
		auto itr = split (r + 1), itl = split (l);
		s.erase (itl, itr), ins (l, r, v);
	} /*推平*/
	
	inline void ask (i64 l, i64 r) noexcept {
		auto itr = split (r + 1), itl = split (l);
		std::vector <std::pair <i64, i64> > G;
		for (auto it = itl; it != itr; it++) 
			G.push_back ({it -> r - it -> l + 1, it -> v});
		std::reverse (G.begin (), G.end ());
		for (auto it : G) F.push_back (it);
	} /*询问，直接把链爬下来，注意是反着的*/
} Tr;

struct Fenwick_Tree {
	i64 tree[MAXN];
	
	inline i64 lowbit (i64 x) noexcept {return x & -x;}
	inline void update (i64 x, i64 v) noexcept {
		while (x <= cnt)
			tree[x] += v, x += lowbit (x);
	}
	inline i64 ask (i64 x) noexcept {
		i64	res = 0;
		while (x)
			res += tree[x], x -= lowbit (x);
		return res;
	}
} Fr; /*树状数组维护逆序对*/

void dfs1 (i64 u, i64 dad) noexcept {
	fa[u] = dad, dep[u] = dep[dad] + 1, size[u] = 1;
	
	for (auto it : G[u]) {
		if (it != dad) {
			dfs1 (it, u), size[u] += size[it];
			if (size[it] > size[son[u]]) son[u] = it;
		}
	}
} /*树剖预处理*/

void dfs2 (i64 u, i64 dad) noexcept {
	if (son[u]) {
		dfn[son[u]] = ++id, top[son[u]] = top[u], rev[id] = son[u];
		dfs2 (son[u], u);
	}
	
	for (auto it : G[u]) {
		if (!dfn[it]) {
			dfn[it] = ++id, top[it] = it, rev[id] = it;
			dfs2 (it, u);
		}
	}
	
	Tr.ins (dfn[u], dfn[u], s[u]);
}

inline i64 query (i64 x, i64 v) noexcept {
	i64 res = 0; F.clear ();
	while (x) {
		Tr.ask (dfn[top[x]], dfn[x]),
		Tr.assign (dfn[top[x]], dfn[x], v);
		x = fa[top[x]];
	}
	std::reverse (F.begin (), F.end ());
	/*先把链爬下来*/
	i64 sum = 0;
	for (auto it : F) {
		Fr.update (it.second, it.first); sum += it.first;
		res += (sum - Fr.ask (it.second)) * it.first;
	} /*求逆序对*/
	for (auto it : F) 
		Fr.update (it.second, -it.first);
	/*不用全局清空，不然复杂度会爆炸*/
	return res;
}

int main() noexcept{
	read (n);

	for (i32 i = 1; i <= n; i++)
		read (s[i]), b[++cnt] = s[i];
	
	std::sort (b + 1, b + cnt + 1);
	cnt = std::unique (b + 1, b + cnt + 1) - (b + 1);
	for (i32 i = 1; i <= n; i++)
		s[i] = std::lower_bound (b + 1, b + cnt + 1, s[i]) - b; /*离散化*/
	
	for (i32 i = 1; i < n; i++) {
		read (g[i].x, g[i].y);
		G[g[i].x].push_back (g[i].y), G[g[i].y].push_back (g[i].x);
	}
	
	dfs1 (1, 0);
	dfn[1] = ++id, top[1] = 1, rev[id] = 1;
	dfs2 (1, 0); /*树剖*/
	
	for (i32 i = 1; i < n; i++) 
		put (query (g[i].x, s[g[i].y])); /*查询*/
    return 0;
}
```
:::
