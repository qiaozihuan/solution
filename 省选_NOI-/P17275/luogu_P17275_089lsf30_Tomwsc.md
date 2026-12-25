很套路的题。

题意便是求每条树的直径上有多少种不同的颜色并求和。

这里有一个经典结论：

- 如果树的直径长度为奇数，则所有的直径交于一条边，且该边为所有直径的正中间的边。
- 如果树的直径长度为偶数，则所有的直径交于一点，且该点为所有直径的中心点。

考虑按这两种情况分讨：

- 如果直径长度为奇数。则取出那段中间的边，剩下的树被分成两部分。我们考虑对这两部分进行答案的统计。

  发现直接做是困难的，所以我们考虑拆贡献，并先求出容易得到的答案，再对这个答案进行去重。

  设分割出的两棵子树的根分别为 $x,y$。我们仅讨论其中一个子树。设 $u$ 为 $x$ 子树中的点，且以 $u$ 为根的子树中有 $sz_u$ 个直径的端点。则 $u$ 有贡献当且仅当 $u\to x$ 的路径上不存在 $a_u$ 这种颜色。这样 $u$ 对答案的贡献为 $sz_u\times sz_y$。

  我们对两棵子树都做一遍这个事情，但是此时会算重，我们考虑如何去重。发现，如果 $u\to x\to y\to v$ 这样的路径上 $a_u$ 和 $a_v$ 相同，则会多算一次且仅会多算一次。所以我们开个桶维护有贡献的 $a_i$ 的出现次数，将其贡献删去即可。

- 如果直径长度为偶数。同样的，取出中点，不过此时树被分割成了数个连通块。

  我们仿照奇数的情况做，先拆贡献求出答案，然后进行去重。

  统计答案的部分和奇数的情况是类似的，仍然开桶记录即可。对于去重部分，我们钦定顺序访问子节点的顺序，删掉重复贡献即可。

  不过需要注意的是，根节点比较特殊，需要单独计算。所以我们需要再次 DFS 一遍，统计所有不存在 $a_{root}$ 作为路径上颜色的直径，将这个数量加上即可。

这样的总时间复杂度是线性的。

代码稍微有点长，不过没什么细节：

::::success[Code]
```cpp
ll teamfulness(int n, int k, vector<int> a, vector<int> U, vector<int> V) {
	vector<vector<int>> adj(n);
	rep(i, 0, n - 1) {
		adj[U[i]].emplace_back(V[i]);
		adj[V[i]].emplace_back(U[i]);
	}
	vector<int> depth(n);
	function<void(int, int)> dfs = [&](int u, int fa) {
		for (auto v : adj[u]) {
			if (v == fa) continue;
			depth[v] = depth[u] + 1;
			dfs(v, u);
		}
	};
	dfs(0, -1);
	int maxn = *rgs::max_element(depth), l = rgs::find(depth, maxn) - depth.begin();
	rgs::fill(depth, 0);
	dfs(l, -1);
	maxn = *rgs::max_element(depth);
	int r = rgs::find(depth, maxn) - depth.begin();
	vector<int> sz(n), path; sz[r] = 1;
	function<void(int, int)> S = [&](int u, int fa) {
		for (auto v : adj[u]) {
			if (v == fa) continue;
			S(v, u);
			sz[u] += sz[v];
		}
		if (sz[u]) path.emplace_back(u);
	};
	S(l, -1);
	int len = path.size(), nd[2] = {path[len / 2 - 1], path[len / 2]};
	int target[2] = {len / 2, len / 2};
	rgs::fill(sz, 0), rgs::fill(depth, 0);
	if (len % 2 == 0) {
		vector<int> cur(k);
		vector<vector<int>> tot(k, vector<int> (2));
		depth[nd[0]] = depth[nd[1]] = 1;
		function<void(int, int, int)> P = [&](int u, int fa, int id) {
			if (depth[u] == target[id]) sz[u] = 1;
			for (auto v : adj[u]) {
				if (v == fa) continue;
				depth[v] = depth[u] + 1;
				P(v, u, id);
				sz[u] += sz[v];
			}
		};
		P(nd[0], nd[1], 0), P(nd[1], nd[0], 1);
		ll ans = 0;
		function<void(int, int, int)> calc = [&](int u, int fa, int id) {
			if (!cur[a[u]]) {
				ans += 1ll * sz[u] * sz[nd[id ^ 1]];
				tot[a[u]][id] += sz[u];
			}
			cur[a[u]]++;
			for (auto v : adj[u]) {
				if (v == fa) continue;
				calc(v, u, id);
			}
			cur[a[u]]--;
		};
		calc(nd[0], nd[1], 0), calc(nd[1], nd[0], 1);
		function<void(int, int, int)> del = [&](int u, int fa, int id) {
			if (!cur[a[u]]) {
				ans -= 1ll * tot[a[u]][id ^ 1] * sz[u];
			}
			cur[a[u]]++;
			for (auto v : adj[u]) {
				if (v == fa) continue;
				del(v, u, id);
			}
			cur[a[u]]--;
		};
		del(nd[1], nd[0], 1);
		return ans;
	} else {
		int x = nd[1], t = len / 2;
		vector<bool> flag(n);
		function<void(int, int)> P = [&](int u, int fa) {
			if (depth[u] == t) sz[u] = 1;
			for (auto v : adj[u]) {
				if (v == fa) continue;
				depth[v] = depth[u] + 1;
				P(v, u);
				sz[u] += sz[v];
			}
			if (sz[u]) flag[u] = true;
		};
		P(x, -1);
		ll ans = 0;
		vector<int> cur(k), tot(k);
		function<void(int, int, int)> calc = [&](int u, int top, int fa) {
			if (!cur[a[u]]) {
				ans += 1ll * sz[u] * (sz[x] - sz[top]);
			}
			cur[a[u]]++;
			for (auto v : adj[u]) {
				if (v == fa || !flag[v]) continue;
				calc(v, top, u);
			}
			cur[a[u]]--;
		};
		for (auto v : adj[x]) {
			calc(v, v, x);
		}
		function<void(int, int)> del = [&](int u, int fa) {
			if (!cur[a[u]]) {
				ans -= 1ll * tot[a[u]] * sz[u];
			}
			cur[a[u]]++;
			for (auto v : adj[u]) {
				if (v == fa || !flag[v]) continue;
				del(v, u);
			}
			cur[a[u]]--;
		};
		function<void(int, int)> add = [&](int u, int fa) {
			if (!cur[a[u]]) {
				tot[a[u]] += sz[u];
			}
			cur[a[u]]++;
			for (auto v : adj[u]) {
				if (v == fa || !flag[v]) continue;
				add(v, u);
			}
			cur[a[u]]--;
		};
		for (auto v : adj[x]) {
			if (!flag[v]) continue;
			del(v, x);
			add(v, x);
		}
		int cnt = 0, num = 0;
		function<void(int, int)> rt = [&](int u, int fa) {
			if (!flag[u]) return;
			if (u != x) cur[a[u]]++;
			if (adj[u].size() == 1 && !cur[a[x]]) {
				cnt++;
			}
			for (auto v : adj[u]) {
				if (v == fa) continue;
				rt(v, u);
				if (u == x) {
					ans += 1ll * num * cnt;
					num += cnt;
					cnt = 0;
				}
			}
			if (u != x) cur[a[u]]--;
		};
		rt(x, -1);
		return ans;
	}
}
```
::::
