小 trick 题，学到了。一直在想什么启发式合并然后对于每个点双指针，但是优化不下去，其实还可以整体双指针！哇哦！

遇到极差最小的题，可以想到双指针，我们钦定选中第 $l$ 长的交易，我们希望找出最小的 $r$ 使得存在一个可以作为答案的集合 $S$ 满足 $|S|\ge k$ 且 $S\subseteq T=\bigcup\limits_{i=l}^rtrade_i$，其中 $trade$ 为题目给定的交易，按长度排序。我们维护每一个点被当前的 $T$ 覆盖的次数 $cnt$，发现：$S$ 存在当且仅当 $\max cnt\ge k$，我们选出包含一个 $cnt_i\ge k$ 的 $i$ 的所有交易组成 $k$ 即可。

我们还显然知道 $r$ 随 $l$ 增加不降，我们双指针维护 $l$ 和 $r$，支持删掉或增加一个交易，这是一个树上路径点权加一或减一，同时需要支持随时查询最大值，树剖之后开线段树维护加法懒标记和区间最大值就做完了。

妙妙题，分析完上面的东西，敲若干个板子即可。

```cpp
#define MAXN 200005
int n, m, k, fa[MAXN], dep[MAXN], sz[MAXN], anc[MAXN][20], dfn[MAXN];
pair<pii, pii> trade[MAXN];
array_fs<int, MAXN * 2> e;
namespace hld {
	int hs[MAXN], head[MAXN], stamp;
	void dfs(int id) {
		dfn[id] = ++stamp;
		if (hs[fa[id]] == id) {
			head[id] = head[fa[id]];
		} else {
			head[id] = id;
		}
		for (int i : e[id]) {
			if (i != fa[id]) {
				if (sz[i] > sz[hs[id]]) {
					hs[id] = i;
				}
			}
		}
		if (hs[id]) {
			dfs(hs[id]);
			for (int i : e[id]) {
				if (i != fa[id] && i != hs[id]) {
					dfs(i);
				}
			}
		}
	}
}
namespace sgt {
	int maxn[MAXN * 4], tag[MAXN * 4];
	int sgt_x, sgt_y, sgt_k;
	void update_dfs(int id, int l, int r) {
		if (sgt_x <= l && r <= sgt_y) {
			tag[id] += sgt_k;
			maxn[id] += sgt_k;
			return;
		}
		maxn[id << 1] += tag[id];
		tag[id << 1] += tag[id];
		maxn[id << 1 | 1] += tag[id];
		tag[id << 1 | 1] += tag[id];
		tag[id] = 0;
		int mid = (l + r) >> 1;
		if (sgt_x <= mid) {
			update_dfs(id << 1, l, mid);
		}
		if (sgt_y > mid) {
			update_dfs(id << 1 | 1, mid + 1, r);
		}
		maxn[id] = max(maxn[id << 1], maxn[id << 1 | 1]);
	}
	void update(int l, int r, int k) {
		if (l > r) swap(l, r);
		sgt_x = l;
		sgt_y = r;
		sgt_k = k;
		update_dfs(1, 1, n);
	}
}
void dfs(int id, int fa, int dep) {
	anc[id][0] = ::fa[id] = fa;
	::dep[id] = dep;
	sz[id] = 1;
	for (int i : e[id]) {
		if (i != fa) {
			dfs(i, id, dep + 1);
			sz[id] += sz[i];
		}
	}
}
void update(int trade_id, int k) {
	int x = trade[trade_id].second.first;
	int y = trade[trade_id].second.second;
	while (true) {
		int hx = hld::head[x];
		int hy = hld::head[y];
		if (hx == hy) {
			sgt::update(dfn[x], dfn[y], k);
			break;
		}
		if (dep[hx] > dep[hy]) {
			sgt::update(dfn[hx], dfn[x], k);
			x = fa[hx];
		} else {
			sgt::update(dfn[hy], dfn[y], k);
			y = fa[hy];
		}
	}
}
signed main() {
	cin >> n >> m >> k;
	for (int i = 1, u, v; i < n; i++) {
		cin >> u >> v;
		e[u].push_back(v);
		e[v].push_back(u);
	}
	dfs(1, 0, 1);
	doubling_anc(anc, n);
	hld::dfs(1);
	for (int i = 1; i <= m; i++) {
		cin >> trade[i].second.first >> trade[i].second.second;
		trade[i].first.first = dep[trade[i].second.first] + dep[trade[i].second.second] - dep[trade[i].first.second = doubling_LCA(anc, dep, trade[i].second.first, trade[i].second.second)] * 2;
	}
	sort(trade + 1, trade + m + 1);
	update(1, 1);
	int ans = INF;
	for (int l = 1, r = 1; l <= m; l++) {
		while (r < m && sgt::maxn[1] < k) {
			update(++r, 1);
		}
		if (sgt::maxn[1] >= k) {
			ckmin(ans, trade[r].first.first - trade[l].first.first);
		}
		update(l, -1);
	}
	cout << ans << endl;
	return 0;
}
```
