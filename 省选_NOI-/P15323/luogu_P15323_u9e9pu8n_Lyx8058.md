### 前言

为什么加了剪枝才能过，而且少了 $10 ^ 5$ 次询问次数？

出题人太毒瘤了，严厉惩戒 QwQ。

[提交记录/乐子](https://www.luogu.com.cn/record/list?pid=P15323&user=1135241)

### 题意

$2 \leq n \leq 4 \times 10 ^ 3$。

给定一个 `query(u, v)` 函数，询问包含 $u$ 和 $v$ 两个节点的链的条数，并且链中不能有重复节点。

要求在 $4 \times 10 ^ 6$ 的询问次数调用下还原整棵树。

### 思路

注意到 $4\times 10 ^ 6 = \frac{n ^ 2}{4}$。

考虑从叶子遍历到根，每一次寻找父亲，显然一条链会被卡成 $\frac{n\times (n - 1)}{2}$ 的询问次数。

首先知道：

- 两个点的 `query` 答案是将两点间简单路径断开后，其两个连通块的大小乘积。

- 上面的特殊条件，即两个节点用一条边连接，那么 `query` 为 $x \times (n - x)$，其中 $x$ 表示其中一个连通块大小。

那么发现上述引理比较有用，如果两点是父子关系，`query` 为 $siz_v \times (n - siz_v)$，其中 $v$ 是儿子。关键点是如何快速计算子树大小。

其实很容易，我们仅需要找到一个叶子节点 $x$，然后 `query(i, x)` 即可知道以 $x$ 为根下 $i$ 子树的大小。

那么问题就是怎么找叶子节点。

在原树中，如果 $u$ 是 $v$ 的父亲，显然 `query(root, u)` $>$ `query(root, v)`，那么遍历一遍 `query(root, i)`，找到最小的 `query` 值的时候所传入的 $i$ 即可。

显然之后以该叶子节点为根，然后知道所有子树大小，最后维护还没有父亲的端点编号，每一次找到新节点后扫一下集合，处理即可。

### 梳理

遍历询问一遍 `query(root, i)`（`root` 为初始确定的根，显然随便是什么节点都可以），以最小返回值的 $i$ 找到叶子节点。

接下来，以叶子节点（称为 $root'$）为根，询问 `query(root', i)`，返回值为 $siz_i$，也就是以 $i$ 为根的子树大小。

然后按 $siz$ 将节点从小到大排序，这样可以保证从叶子向上遍历。

维护集合表示未匹配父亲的节点，每一次进行匹配然后将匹配的节点删除、进行连边。

然后没了。

### 复杂度/调用查询次数分析

初始调用 $2\times(n - 1)$ 次，遍历时最劣显然是遍历一遍后仅找到一个匹配，所以复杂度大致是未匹配个数乘以匹配个数，显然当两个个数都为 $\frac{n}{2}$ 时取最大，即 $\frac{n ^ 2}{4}$，但是显然小于此询问次数。加上初始的一点差不多是 $\frac{n ^ 2}{4}$，多了一点点询问，所以考虑剪枝。

### 剪枝/小优化

- 显然如果询问过一次 `query(u, v)` 的话不需要再花一次询问，开一个记忆化存储已有的询问。

- 显然若 $siz_u = siz_v$ 的时候，$u$、$v$ 不可能构成父子关系（除非父亲权值是 $0$，但这显然不可能）。

- 第一个剪枝优化是去除了冗余重复询问。

- 第二个剪枝优化较大的原因是若该数据要将以上卡慢，必然要写入 $\frac{n}{2}$ 个叶子节点，在该情景下减少了 $\frac{n ^ 2}{8}$ 次询问。

### 代码

```cpp
#include <bits/stdc++.h>

using namespace std;
int query(int u, int v);

const int N = 4e3 + 3;
vector<pair<int, int> > ans;
bool vis[N];
int mn = INT_MAX;
int siz[N];
map<pair<int, int>, int> mp;
int p[N];
int Query(int u, int v) {
	if (u == v) return -1;
	if (mp[{u, v}]) return mp[{u, v}];
	return mp[{u, v}] = query(u, v);
}
bool cmp(int x, int y) {
	return siz[x] < siz[y];
}
std::vector<std::pair<int, int> > guess(int n) {
	srand(time(0));
	int rs = rand() % n + 1;
	int rt = rs;
	siz[rs] = n * (n - 1) / 2;
	for (int i = 1; i <= n; i++) {
		if (rs == i) continue;
		siz[i] = Query(i, rs);
		if (siz[rs] > siz[i]) {
			siz[rs] = siz[i];
			rt = i;
		}
	}
	for (int i = 1; i <= n; i++) {
		if (i == rs) continue;
		if (i != rt) siz[i] = Query(rt, i);
	}
	siz[rt] = n;
	for (int i = 1; i <= n; i++) {
		p[i] = i;
	}
	sort(p + 1, p + n + 1, cmp);
	set<int> st;
	for (int i = 1; i <= n; i++) {
		if (siz[p[i]] == 1) {
			st.insert(p[i]);
			continue;
		}
		vector<int> ps;
		for (int u : st) {
            if (siz[u] >= siz[p[i]]) continue;//这个很厉害了
			int x = Query(p[i], u);
			if (x != siz[u] * (n - siz[u])) continue;
			ans.emplace_back(make_pair(p[i], u));
			ps.emplace_back(u);
		}
		for (int v : ps) {
			st.erase(v);
		}
		st.insert(p[i]);
	}
	return ans;
}
```

### 附带/题目手写交互库

```cpp
#include <bits/stdc++.h>

using namespace std;
vector<pair<int, int> > guess(int n_interactive);
const int NN = 4e3 + 3;
const int G = log2(NN) + 1;
int n_interactive;
vector<int> edge_interactive[NN];
int f_interactive[NN][G], dep_interactive[NN], siz_interactive[NN];
int cnt = 0;
inline int lca(int u, int v) {
	if (dep_interactive[u] < dep_interactive[v]) swap(u, v);
	for (int j = G - 1; j >= 0; j--) {
		if (dep_interactive[f_interactive[u][j]] < dep_interactive[v]) continue;
		u = f_interactive[u][j];
	}
	if (u == v) return u;
	for (int j = G - 1; j >= 0; j--) {
		if (f_interactive[u][j] == f_interactive[v][j]) continue;
		u = f_interactive[u][j];
		v = f_interactive[v][j];
	}
	return f_interactive[u][0];
}
int query(int u, int v) {
	++cnt;
	if (u == v) return -1;
	if (lca(u, v) != v && lca(u, v) != u) {
		return siz_interactive[u] * siz_interactive[v];
	}
	else {
		if (dep_interactive[u] > dep_interactive[v]) swap(u, v);
		int ans = siz_interactive[v];
		for (int j = G - 1; j >= 0; j--) {
			if (dep_interactive[f_interactive[v][j]] <= dep_interactive[u]) continue;
			v = f_interactive[v][j];
		}
		ans = ans * (n_interactive - siz_interactive[v]);
		return ans;
	}
	return 666;
}
inline void dfs(int u, int fa_interactive) {
	f_interactive[u][0] = fa_interactive;
	for (int j = 1; j < G; j++) f_interactive[u][j] = f_interactive[f_interactive[u][j - 1]][j - 1];
	dep_interactive[u] = dep_interactive[fa_interactive] + 1;
	for (int v : edge_interactive[u]) {
		if (v == fa_interactive) continue;
		dfs(v, u);
		siz_interactive[u] += siz_interactive[v];
	}
	siz_interactive[u]++;
	return ;
}
signed main() {
	cin >> n_interactive;
	set<pair<int, int> > st;
	for (int i = 1; i < n_interactive; i++) {
		int u, v;
		cin >> u >> v;
		edge_interactive[u].emplace_back(v);
		edge_interactive[v].emplace_back(u);
		if (u > v) swap(u, v);
		st.insert(make_pair(u, v));
	}
	dfs(1, 0);
	vector<pair<int, int> > ans = guess(n_interactive);
	if (ans.size() != n_interactive - 1) {
		cout << "Wrong Answer..\n";
		cout << "Your graph isn't have n-1 lines\n";
		cout << "\n";
		cout << ans.size() << '\n';
		for (pair<int, int> k : ans) cout << k.first << ' ' << k.second << '\n';
		return 0;
	}
	cerr << '\n';
	if (cnt > (int)4e6) {
		cout << "Have too much queries!";
		return 0;
	}
	for (pair<int, int> k : ans) {
		if (k.first > k.second) swap(k.first, k.second);
		if (!st.count(k)) {
			cout << "Wrong Answer..\n";
			cout << "Don't have the " << k.first << ' ' << "and the " << k.second << '\n';
			return 0;
		}
		cerr << k.first << ' ' << k.second << '\n';
		st.erase(k);
	}
	cout << "ok Accepted.\n";
  cout << "You cost " << cnt << " queries of this Question";
	return 0;
}
```

[讨论区链接](https://www.luogu.com.cn/discuss/1278968)

交互库有问题可以在讨论区里面发出来，记得 @ 我。
