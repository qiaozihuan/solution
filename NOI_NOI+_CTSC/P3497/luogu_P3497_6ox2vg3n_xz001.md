首先我们考虑限制，对于 $i<j<k$，若 $a_k<a_i<a_j$，则 $i$ 和 $j$ 不可能用同一个栈，因为如果用了由于 $a_k$ 要先出去，必然会导致 $a_j$ 压在 $a_i$ 上面。

$O(n^2)$ 做法是对于所有 $i$，找到最靠后的大于 $a_i$ 的位置 $k$，那么就是对 $[i+1,k-1]$ 内所有大于 $a_i$ 的点连边表示不能在同一个栈内，跑二分图染色即可。

考虑线段树优化建图，对 $[i+1,k-1]$ 内大于 $a_i$ 的点连边，显然主席树，但是主席树不好处理插入时间，所以考虑维护每个数值出现的位置，然后倒着按照值域建主席树，这样主席树表示的就是大于 $a_i$ 的位置集合，在这颗主席树上的相应区间连边即可，注意一开始主席树上是没有限制边的，后来如果一个节点被连上了边，那么它的子树节点都要连向它们的父亲要求一个颜色，记得标记每个子树有没有被整体连边即可。

时间复杂度和空间复杂度都是 $O(n\log n)$。

```cpp
#include <bits/stdc++.h>

using namespace std;

const int N = 1e5 + 5;

int n, a[N], mi[N], id[N], rt[N], idx;

vector <pair <int, bool> > g[N * 32];

struct node {
	int ls, rs; 
};

node t[32 * N];

bool is[32 * N];

int fz (int p) {
	t[ ++ idx] = t[p];
	return idx;
} 

int update (int l, int r, int p, int x) {
	p = fz(p);
	if (l == r) return p;  
	int mid = (l + r) >> 1;
	if (x <= mid) t[p].ls = update(l, mid, t[p].ls, x);
	else t[p].rs = update(mid + 1, r, t[p].rs, x);
	return p;
}

void add (int l, int r, int p) {
	if (is[p]) return;
	is[p] = true;
	if (l == r) {
		g[p].push_back({l, 0});
		g[l].push_back({p, 0});
		return;  
	}
	int mid = (l + r) >> 1;
	if (t[p].ls) {
		g[p].push_back({t[p].ls, 0});
		g[t[p].ls].push_back({p, 0});
		add(l, mid, t[p].ls);
	}
	if (t[p].rs) {
		g[p].push_back({t[p].rs, 0});
		g[t[p].rs].push_back({p, 0});  
		add(mid + 1, r, t[p].rs);
	}
    return;
}

void upd (int L, int R, int p, int l, int r, int x) {
	if (!p) return;
	if (l <= L && R <= r) {
		g[p].push_back({x, 1});
		g[x].push_back({p, 1});
		add(L, R, p);
		return;
	}
	int mid = (L + R) >> 1;
	if (l <= mid) upd(L, mid, t[p].ls, l, r, x);
	if (r >  mid) upd(mid + 1, R, t[p].rs, l, r, x);
	return;
}

int c[32 * N];

bool ok;

void dfs (int u, int now) {
	c[u] = now;
	for (auto j : g[u]) {
		int v = j.first, w = j.second;
		if (c[v] == -1) {
			dfs(v, now ^ w);
		} else if (c[v] != (now ^ w)) {
			ok = true;
		}
	}
	return;
}

signed main() {
	ios :: sync_with_stdio(0), cin.tie(0), cout.tie(0);
	
	cin >> n;
	for (int i = 1; i <= n; ++ i ) cin >> a[i], id[a[i]] = i;
	
	mi[n + 1] = 1e9;
	for (int i = n; i >= 1; -- i ) mi[i] = min(mi[i + 1], a[i]);
	
	idx = n;
	for (int i = n; i >= 1; -- i ) {
		rt[i] = update(1, n, rt[i + 1], id[i]);
	}
	
	for (int i = 1; i <= n; ++ i ) {
		if (mi[i] < a[i]) {
			int l = i + 1, r = n, at = n + 1;
			while (l <= r) {
				int mid = (l + r) >> 1;
				if (mi[mid] < a[i]) {
					at = mid;
					l = mid + 1;
				} else {
					r = mid - 1;
				}
			}
			if (i + 1 <= at - 1) {
				upd(1, n, rt[a[i] + 1], i + 1, at - 1, i);
			}
		}
	}
	
	memset(c, -1, sizeof(c));
	
	for (int i = 1; i <= idx; ++ i ) {
		if (c[i] != -1) continue;
		dfs(i, 0);
		if (ok) {
			cout << "NIE" << '\n';
			return 0;
		}
	}
	
	cout << "TAK" << '\n';
    for (int i = 1; i <= n; ++ i ) cout << c[i] + 1 << ' ';
    cout << '\n';
	
	return 0;
}
```
