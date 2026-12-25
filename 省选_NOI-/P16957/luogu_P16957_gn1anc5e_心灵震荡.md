考虑当你交换两个位置 $a_x, a_{x+1}$ 的时候，只有 $r= a_x/a_{x+1}$ 的答案会发生改变，因此只需要考虑这两个点之间的影响。若这两个位置不存在祖先关系，只有这两个子树内的贡献分别会变化 $+1, -1$。存在祖先关系的话需要特判一下，也是容易的。因此维护这些操作是容易的，拍到 dfn 序上用线段树维护区间加区间最小值即可。

现在的问题是，对原序列求出每个点为根的答案。

不妨对每个满足 $x < y$ 且 $a_y$ 是 $a_x$ 祖先的 $(a_x, a_y)$，统计它对哪些根 $r$ 产生了贡献。当 $a_y$ 固定的时候，我们发现其实只关心 $a_y$ 的每个子树内分别有多少个 $a_x$，而会产生贡献的 $r$ 的范围是整棵树扣掉 $a_x$ 所在的那个子树。这个在 dfn 序上可以简单拆成不超过两个区间，因此形如一个二维数点问题，可以主席树预处理。

```cpp
#include <bits/stdc++.h>
using namespace std;

#define int long long
const int N = 2e5 + 5;

int n, q, a[N], u, v, x, dfn[N], fth[N], bit[N], b[N], root[N], rk[N], dep[N], siz[N], f[N][21];
int lc[N << 5], rc[N << 5], sum[N << 5], idx;
vector<int> g[N];

void dfs(int u, int fa)
{
	dep[u] = dep[fa] + 1;
	siz[u] = 1, f[u][0] = fa;
	fth[u] = fa, dfn[u] = ++idx, rk[idx] = u;
	for(int i = 1; i <= 20; i++)
		f[u][i] = f[f[u][i - 1]][i - 1];
	for(auto v : g[u])
	{
		if(v == fa) continue;
		dfs(v, u);
		siz[u] += siz[v];
	}
	return;
}

inline int LCA(int x, int y)
{
	if(dep[x] > dep[y]) swap(x, y);
	for(int i = 20; i >= 0; i--)
		if(dep[f[y][i]] >= dep[x]) y = f[y][i];
	if(x == y) return x;
	for(int i = 20; i >= 0; i--)
		if(f[x][i] != f[y][i]) x = f[x][i], y = f[y][i];
	return f[x][0];
}

inline int gp2(int x, int fg)
{
	for(int i = 20; i >= 0; i--)
		if(dep[f[x][i]] - dep[fg] >= 1) x = f[x][i];
	return x;
}

int update(int l, int r, int p, int x)
{
	if(l > r) return x;
	int y = ++idx;
	lc[y] = lc[x], rc[y] = rc[x], sum[y] = sum[x] + 1;
	if(l == r) return y;
	int mid = (l + r) >> 1;
	if(p <= mid) lc[y] = update(l, mid, p, lc[y]);
	if(mid < p) rc[y] = update(mid + 1, r, p, rc[y]);
	return y;
}

int query(int l, int r, int L, int R, int x, int y)
{
	if(l > r || L > R || !y) return 0;
	if(L <= l && r <= R) return sum[y] - sum[x];
	int mid = (l + r) >> 1, res = 0;
	if(L <= mid) res += query(l, mid, L, R, lc[x], lc[y]);
	if(mid < R) res += query(mid + 1, r, L, R, rc[x], rc[y]);
	return res;
}

struct SEGT
{
	struct node
	{
		int l, r, mini, tag;
	} tree[N << 2];
	
	void build(int l, int r, int x)
	{
		tree[x] = {l, r, 0, 0};
		if(l == r) return;
		int mid = (l + r) >> 1;
		build(l, mid, x << 1);
		build(mid + 1, r, x << 1 | 1);
		return;
	}
	
	void pushup(int x)
	{
		tree[x].mini = min(tree[x << 1].mini, tree[x << 1 | 1].mini);
	}	
	
	void maketag(int x, int k)
	{
		tree[x].mini += k, tree[x].tag += k;
	}
	
	void pushdown(int x)
	{
		maketag(x << 1, tree[x].tag);
		maketag(x << 1 | 1, tree[x].tag);
		tree[x].tag = 0;
	}
	
	void update(int l, int r, int k, int x)
	{
		if(l > r) return;
		if(l <= tree[x].l && tree[x].r <= r)
			return (void) maketag(x, k);
		int mid = (tree[x].l + tree[x].r) >> 1;
		pushdown(x);
		if(l <= mid) update(l, r, k, x << 1);
		if(mid < r) update(l, r, k, x << 1 | 1);
		pushup(x);
		return;
	}
	
	int query(int l, int r, int x)
	{
		if(l > r) return 1e18;
		if(l <= tree[x].l && tree[x].r <= r)
			return tree[x].mini;
		int mid = (tree[x].l + tree[x].r) >> 1, res = 1e18;
		pushdown(x);
		if(l <= mid) res = min(res, query(l, r, x << 1));
		if(mid < r) res = min(res, query(l, r, x << 1 | 1));
		return res;
	}
} segt;

signed main()
{
	ios :: sync_with_stdio(false);
	cin.tie(0), cout.tie(0);
	cin >> n >> q;
	for(int i = 1; i <= n; i++) cin >> a[i], b[a[i]] = i;
	for(int i = 1; i < n; i++)
	{
		cin >> u >> v;
		g[u].push_back(v);
		g[v].push_back(u);
	}
	dfs(1, 0);
	for(int i = 1; i <= n; i++)
		root[i] = update(1, n, b[rk[i]], root[i - 1]);
	segt.build(1, n, 1);
	for(int y = 1; y <= n; y++)
	{
		for(auto x : g[y])
		{
			if(x == fth[y])
			{
				int sr = query(1, n, 1, b[y] - 1, root[0], root[n])
					   - query(1, n, 1, b[y] - 1, root[dfn[y] - 1], root[dfn[y] + siz[y] - 1]);
				segt.update(dfn[y], dfn[y] + siz[y] - 1, sr, 1);
			}
			else
			{
				int sr = query(1, n, 1, b[y] - 1, root[dfn[x] - 1], root[dfn[x] + siz[x] - 1]);
				segt.update(1, n, sr, 1);
				segt.update(dfn[x], dfn[x] + siz[x] - 1, -sr, 1);
			}
		}
	}
	cout << segt.tree[1].mini << '\n';
	for(int i = 1; i <= q; i++)
	{
		cin >> x;
		int lca = LCA(a[x], a[x + 1]);
		if(lca == a[x])
		{
			segt.update(dfn[a[x + 1]], dfn[a[x + 1]] + siz[a[x + 1]] - 1, -1, 1);
			int dt = gp2(a[x + 1], a[x]);
			segt.update(1, dfn[dt] - 1, 1, 1);
			segt.update(dfn[dt] + siz[dt], n, 1, 1);
		}
		else if(lca == a[x + 1])
		{
			segt.update(dfn[a[x]], dfn[a[x]] + siz[a[x]] - 1, 1, 1);
			int dt = gp2(a[x], a[x + 1]);
			segt.update(1, dfn[dt] - 1, -1, 1);
			segt.update(dfn[dt] + siz[dt], n, -1, 1);
		}
		else
		{
			segt.update(dfn[a[x]], dfn[a[x]] + siz[a[x]] - 1, 1, 1);
			segt.update(dfn[a[x + 1]], dfn[a[x + 1]] + siz[a[x + 1]] - 1, -1, 1);
		}
		swap(a[x], a[x + 1]);
		cout << segt.tree[1].mini << '\n';
	}
	return 0;
}
```
