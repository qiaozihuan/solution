不难发现，若我们从根走到 $u$，我们实际上只会走到：

- 从 $1$ 到 $u$ 路径上的点；
- 路径上每个点子树内最浅的白点。

于是设 $f_u$ 表示从根走到 $u$ 的最小距离，$g_u$ 表示从根走到 $u$ 子树内最浅白点的最小距离，分别考虑 $f \to g, f \to f, g \to g, g \to f$ 四种转移。

转移形如一些 dep 上的限制，可以值域线段树维护。

```cpp
#include <bits/stdc++.h>
using namespace std;

const int N = 1e6 + 5;

int n, k;
char s[N];
vector<int> G[N];

int f[N], u, v, dep[N];

struct node
{
	int l, r, mini, min2;
} tree[N << 2];

void build(int l, int r, int x)
{
	tree[x] = {l, r, (int) 1e9, (int) 1e9};
	if(l == r) return;
	int mid = (l + r) >> 1;
	if(l <= mid) build(l, mid, x << 1);
	if(mid < r) build(mid + 1, r, x << 1 | 1);
	return;
}

void pushup(int x)
{
	tree[x].mini = min(tree[x << 1].mini, tree[x << 1 | 1].mini);
	tree[x].min2 = min(tree[x << 1].min2, tree[x << 1 | 1].min2);
}

void update(int p, int k, int x)
{
	if(tree[x].l == tree[x].r)
	{
		tree[x].mini = min(tree[x].mini, k);
		return;
	}
	int mid = (tree[x].l + tree[x].r) >> 1;
	if(p <= mid) update(p, k, x << 1);
	if(mid < p) update(p, k, x << 1 | 1);
	pushup(x);
	return;
}

void update_cov(int p, int k, int x)
{
	if(tree[x].l == tree[x].r)
	{
		tree[x].mini = k;
		return;
	}
	int mid = (tree[x].l + tree[x].r) >> 1;
	if(p <= mid) update_cov(p, k, x << 1);
	if(mid < p) update_cov(p, k, x << 1 | 1);
	pushup(x);
	return;
}

void update2(int p, int k, int x)
{
	if(tree[x].l == tree[x].r)
	{
		tree[x].min2 = min(tree[x].min2, k);
		return;
	}
	int mid = (tree[x].l + tree[x].r) >> 1;
	if(p <= mid) update2(p, k, x << 1);
	if(mid < p) update2(p, k, x << 1 | 1);
	pushup(x);
	return;
}

void update2_cov(int p, int k, int x)
{
	if(tree[x].l == tree[x].r)
	{
		tree[x].min2 = k;
		return;
	}
	int mid = (tree[x].l + tree[x].r) >> 1;
	if(p <= mid) update2_cov(p, k, x << 1);
	if(mid < p) update2_cov(p, k, x << 1 | 1);
	pushup(x);
	return;
}


int query(int l, int r, int x)
{
	if(l > r) return 1e9;
	if(l <= tree[x].l && tree[x].r <= r) return tree[x].mini;
	int mid = (tree[x].l + tree[x].r) >> 1, res = 1e9;
	if(l <= mid) res = min(res, query(l, r, x << 1));
	if(mid < r) res = min(res, query(l, r, x << 1 | 1));
	return res;
}

int query2(int l, int r, int x)
{
	if(l > r) return 1e9;
	if(l <= tree[x].l && tree[x].r <= r) return tree[x].min2;
	int mid = (tree[x].l + tree[x].r) >> 1, res = 1e9;
	if(l <= mid) res = min(res, query2(l, r, x << 1));
	if(mid < r) res = min(res, query2(l, r, x << 1 | 1));
	return res;
}

int white[N]; // white[u]: 子树内最浅的白点的深度
int gt[N];

int g[N], fth[N];

void dfs0(int u, int fa)
{
	fth[u] = fa;
	dep[u] = dep[fa] + 1;
	gt[u] = 1e9;
	for(auto v : G[u])
	{
		if(v == fa) continue;
		dfs0(v, u);
		if(white[v] < 1e9) gt[u] = min(gt[u], white[v] - dep[u]);		
		white[u] = min(white[u], white[v]);
	}
	if(s[u] == '1') white[u] = dep[u];
	return;
}

void dfs(int u, int fa)
{
	if(u == 1) f[u] = 0, g[u] = 1e9;
	else
	{
		f[u] = g[u] = 1e9;
		int x = fa;
		f[u] = min(f[u], query(max(1, dep[u] - k), dep[u] - 1, 1));
		
		if(gt[u] != 1e9)
		{
			g[u] = min(g[u], query(max(1, gt[u] + dep[u] - k), 2 * n, 1));
		}
		
		f[u] = min(f[u], query2(dep[u], 2 * n, 1));
		
		if(gt[u] != 1e9)
			g[u] = min(g[u], query2(dep[u] + gt[u], 2 * n, 1));
		
		/*
		while(x)
		{
			if(dep[u] - dep[x] <= k) f[u] = min(f[u], f[x]); // f -> f
			
			if(gt[u] != 1e9) // f -> g
			{
				if(dep[x] >= gt[u] + dep[u] - k) g[u] = min(g[u], f[x]);
			}
			
			if(gt[x] != 1e9) // g -> f
			{
				if(dep[u] <= k - gt[x] + dep[x]) f[u] = min(f[u], g[x]);
			}
			
			if(gt[u] != 1e9 && gt[x] != 1e9)
			{
				if(dep[u] + gt[u] <= k + dep[x] - gt[x]) g[u] = min(g[u], g[x]);
			}
			
			if(dep[u] <= k - gt[x] + dep[x]) 
			x = fth[x];
		}
		*/
		f[u] += (s[u] == '0');
	}
	
	update(dep[u], f[u], 1);
	
	int r1 = -1;
	
	if(k - gt[u] + dep[u] >= 1)
	{
		int pos = min(n, k - gt[u] + dep[u]);
		r1 = query2(pos, pos, 1);
		update2(pos, g[u], 1);
	}
	for(auto v : G[u])
	{
		if(v == fa) continue;
		dfs(v, u);
	}
	update_cov(dep[u], 1e9, 1);
	if(k - gt[u] + dep[u] >= 1)
	{
		int pos = min(n, k - gt[u] + dep[u]);
		update2_cov(pos, r1, 1);
	}
	return;
}

void solve()
{
	cin >> n >> k;
	for(int i = 1; i <= n; i++) cin >> s[i];
	for(int i = 1; i <= n; i++) G[i].clear(), white[i] = 1e9;
	for(int i = 1; i < n; i++)
	{
		cin >> u >> v;
		G[u].push_back(v);
		G[v].push_back(u);
	}
	build(1, n * 2, 1);
	dfs0(1, 0);
	dfs(1, 0);
	for(int i = 2; i <= n; i++) cout << f[i] << ' ';
	cout << '\n';
	return;
}

int main()
{
	ios :: sync_with_stdio(false);
	cin.tie(0), cout.tie(0);
	int t; cin >> t;
	while(t--) solve();	
	return 0;
}
```
