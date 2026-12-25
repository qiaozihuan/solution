~~据说在 NOIP 考试之前写题解可以增加 RP。~~

题目大意：给你一棵树，点有点权，支持子树修改、树上路径查询。

考虑使用树链剖分，但这个题目和模板不同之处在于：对于每次询问，你需要求 $k$ 个树上路径的**并集**的点权和。所以我们还需要专门处理一下有关求区间并集的操作（~~当然你也可以使用[珂朵莉树](https://oi-wiki.org/misc/odt/)~~），可以参考这个题目：[P2082 区间覆盖（加强版）](https://www.luogu.com.cn/problem/P2082)。

这里给出一个简单的区间合并方法：

1. 先用树链剖分的方法提取出待合并的区间。

```
vector< pair<int, int> > chain;
void split(int x, int y) {// 提取区间
	while (top[x] != top[y]) {
		if (dep[top[x]] < dep[top[y]]) swap(x, y);
		chain.push_back(make_pair(dfn[top[x]], dfn[x]));
		x = fa[top[x]];
	}
	chain.push_back(make_pair(min(dfn[x], dfn[y]), max(dfn[x], dfn[y])));
}
```

2. 再进行区间合并。

```
vector< pair<int, int> > merge(vector< pair<int, int> > arr) {// 合并区间
	if (arr.empty()) return {};// 如果区间为空，就返回空

	sort(arr.begin(), arr.end());
	unique(arr.begin(), arr.end());

	vector< pair<int, int> > res;
 	for (auto i : arr) {
		int l = i.first, r = i.second;
        // 如果 res 为空或当前区间与 res 里最后一个区间不重叠，则直接添加
		if (res.empty() || res.back().second < l) res.push_back(make_pair(l, r));
        // 如果有重叠，则合并区间，更新右端点为较大值
		else res.back().second = max(res.back().second, r);
	}
	return res;
}
```

接下来就好办了，直接对合并后的区间挨个查询就行了。总体时间复杂度为 $O(m \log n + T \log^2 n)$，其中 $m$ 为操作 0 的总个数，$T$ 为所有操作 1 中 $k$ 的总和（即总点对数量）。最坏情况下（即全为查询操作）的时间复杂度为 $O(Q k \log^2 n)$。

另外，这个题目记得要开 long long（别问我为什么知道）。

最后，祝大家 NOIP 2025 RP++！

::::success[AC Code]
```cpp
#include <bits/stdc++.h>
namespace FastIO {
	template<typename T> bool rData(T &x) {
		x = 0;
		T f = 1;
		char c = getchar();
		if (c == EOF) return 0;
		while (!isdigit(c)) {
			if (c == '-') f = -1;
			c = getchar();
		}
		while (isdigit(c)) {
			x = x * 10 + c - '0';
			c = getchar();
		}
		x *= f;
		return 1;
	}
	template<typename T> void wData(T x) {
		if (x < 0) {
			putchar('-');
			x = -x;
		}
		if (x > 9) wData(x / 10);
		putchar(x % 10 + '0');
	}
}
using namespace std;
using namespace FastIO;
const int MAXN = 2e5 + 10, MOD = 1 << 31;
struct STree {
	struct Data {
		long long x, tag;
	} dat[MAXN << 2];
	
	bool InRange(int L, int R, int l, int r) {
		return (l <= L) && (R <= r);
	}
	bool OutOfRange(int L, int R, int l, int r) {
		return (L > r) || (R < l);
	}

	void maketag(int u, int len, long long x) {
		(dat[u].x += len * x % MOD) %= MOD;
		(dat[u].tag += x) %= MOD;
	}
	void pushup(int u) {
		dat[u].x = (dat[u * 2].x + dat[u * 2 + 1].x) % MOD;
	}
	void pushdown(int u, int L, int R) {
		if (dat[u].tag) {
			int M = (L + R) >> 1;
			maketag(u * 2, M - L + 1, dat[u].tag);
			maketag(u * 2 + 1, R - M, dat[u].tag);
			dat[u].tag = 0;
		}
	}
	void update(int u, int L, int R, int l, int r, int x) {
		if (InRange(L, R, l, r)) maketag(u, R - L + 1, x);
		else if (OutOfRange(L, R, l, r)) return;
		else {
			pushdown(u, L, R);
			int M = (L + R) >> 1;
			update(u * 2, L, M, l, r, x);
			update(u * 2 + 1, M + 1, R, l, r, x);
			pushup(u);
		}
	}
	long long query(int u, int L, int R, int l, int r) {
		if (InRange(L, R, l, r)) return dat[u].x;
		if (OutOfRange(L, R, l, r)) return 0;

		pushdown(u, L, R);
		int M = (L + R) >> 1;
		return (query(u * 2, L, M, l, r) + query(u * 2 + 1, M + 1, R, l, r)) % MOD;
	}
} stree;
int n, m, root;
int DFN;
int fa[MAXN], wc[MAXN], sz[MAXN], top[MAXN], dep[MAXN], dfn[MAXN];
vector<int> G[MAXN];
void add(int u, int v) {
	G[u].push_back(v);
	G[v].push_back(u);
}
void dfs1(int u, int Fa) {
	fa[u] = Fa;
	sz[u] = 1;
	dep[u] = dep[Fa] + 1;
	for (auto v : G[u]) {
		if (v == Fa) continue;
		dfs1(v, u);
		sz[u] += sz[v];
		if (sz[v] > sz[wc[u]]) wc[u] = v;
	}
}
void dfs2(int u, int Top) {
	dfn[u] = ++DFN;
	top[u] = Top;
	
	if (wc[u]) dfs2(wc[u], Top);
	for (auto v : G[u]) {
		if (v == fa[u] || v == wc[u]) continue;
		dfs2(v, v);
	}
}
vector< pair<int, int> > chain;
void split(int x, int y) {// 提取区间
	while (top[x] != top[y]) {
		if (dep[top[x]] < dep[top[y]]) swap(x, y);
		chain.push_back(make_pair(dfn[top[x]], dfn[x]));
		x = fa[top[x]];
	}
	chain.push_back(make_pair(min(dfn[x], dfn[y]), max(dfn[x], dfn[y])));
}
vector< pair<int, int> > merge(vector< pair<int, int> > arr) {// 合并区间
	if (arr.empty()) return {};

	sort(arr.begin(), arr.end());
	unique(arr.begin(), arr.end());

	vector< pair<int, int> > res;
 	for (auto i : arr) {
		int l = i.first, r = i.second;
		if (res.empty() || res.back().second < l) res.push_back(make_pair(l, r));
		else res.back().second = max(res.back().second, r);
	}
	return res;
}
int main() {
	// freopen(".in", "r", stdin);
	// freopen(".out", "w", stdout);
	// ios::sync_with_stdio(0); cin.tie(0); cout.tie(0);

	rData(n);
	root = 1;
	for (int i = 1; i < n; i++) {
		int u, v;
		rData(u), rData(v);
		add(u, v);
	}
	dfs1(root, 0);
	dfs2(root, 0);
	rData(m);
	while (m--) {
		int op, x;
		rData(op), rData(x);
		if (!op) {
			int y;
			rData(y);
			stree.update(1, 1, n, dfn[x], dfn[x] + sz[x] - 1, y);
		}
		else {
			chain.clear();
			for (int i = 1; i <= x; i++) {
				int u, v;
				rData(u), rData(v);
				split(u, v);
			}

			vector< pair<int, int> > merged = merge(chain);

			long long ans = 0;
			for (auto i : merged) {
				int l = i.first, r = i.second;
				(ans += stree.query(1, 1, n, l, r)) %= MOD;
			}
			wData(ans);
			putchar('\n');
		}
	}
	return 0;
}
```
::::
