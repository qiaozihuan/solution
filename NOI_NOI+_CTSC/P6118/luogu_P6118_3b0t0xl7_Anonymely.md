要求的是对于每个点为根时，距离它相同的点数只有 $1$ 的集合并大小。

考虑每个点出发的最长链，能贡献的点一定在最长链上，而每个点出发的最长链至少有一个在树的直径上，故以直径为起始点考虑，最后取 $\max$ 即可。

对于一个点 $u$，需要维护他到根路径上能产生贡献的点，我们 dfs 一遍整棵树，从节点 $u$ 进入节点 $v$ 时，唯一的变化是计算点 $u$ 不在 $v$ 内的最长链 $l$，然后将距离点 $u$ 小于等于 $l$ 的贡献点删掉。

求最长链和次长链可以类似长链剖分，维护时拿一个栈即可。


```cpp
signed main() {
	ios::sync_with_stdio(0), cin.tie(0);
	int n, m;
	cin >> n >> m;
	vector < vector <int> > e(n);
	vector <int> c(n);
	for (int i = 1, u, v; i < n; i++) {
		cin >> u >> v, u--, v--;
		e[u].emplace_back(v), e[v].emplace_back(u);
	}
	for (int i = 0; i < n; i++) cin >> c[i], c[i]--;
	int res = 0;
	vector <int> dep(n), son(n), len(n), cnt(m), ans(n);
	stack <int> stk;
	auto push = [&](int u) {
		stk.emplace(u);
		if (!cnt[c[u]]) res++;
		cnt[c[u]]++;
	};
	auto pop = [&]() {
		cnt[c[stk.top()]]--;
		if (cnt[c[stk.top()]] == 0) res--;
		stk.pop();
	};
	auto dfs = [&](auto self, int u, int fa) -> void {
		dep[u] = (fa == -1 ?  0 : dep[fa]) + 1, len[u] = 0, son[u] = -1;
		for (auto v : e[u]) {
			if (v == fa) continue;
			self(self, v, u);
			if (son[u] == -1 || len[v] > len[son[u]]) son[u] = v;
		}
		len[u] = (son[u] == -1 ? 0 : len[son[u]]) + 1;
	};
	auto work = [&](auto self, int u, int fa) -> void {
		if (son[u] == -1) return ckmax(ans[u], res), void();
		int rl = 0;
		for (auto v : e[u]) if (v != fa && v != son[u]) ckmax(rl, len[v]);
		while (!stk.empty() && dep[stk.top()] >= dep[u] - rl) pop();
		push(u);
		self(self, son[u], u);
		for (auto v : e[u]) if (v != fa && v != son[u]) {
			while (!stk.empty() && dep[stk.top()] >= dep[u] - len[son[u]]) pop();
			push(u);
			self(self, v, u);
		}
		while (!stk.empty() && dep[stk.top()] >= dep[u] - len[son[u]]) pop();
		ckmax(ans[u], res);
	};
	int S = 0, T = 0;
	dfs(dfs, 0, -1);
	for (int i = 0; i < n; i++) if (dep[i] > dep[S]) S = i;
	dfs(dfs, S, -1), work(work, S, -1);
	for (int i = 0; i < n; i++) if (dep[i] > dep[T]) T = i;
	dfs(dfs, T, -1), work(work, T, -1);
	for (auto x : ans) cout << x << '\n';
	QwQ01AwA;
}
```
