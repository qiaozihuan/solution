垃圾根号做法，喜提最劣解。

首先离散化，将 $n$ 降到 $2q$ 级别。

对于操作 1，考虑珂朵莉树，将其转化为 $\mathcal O(n+q)$ 次“将一段颜色相同的区间推平成另一种颜色”操作。对于操作 2，将全局 $=x$ 的数改为 $y$。这两种操作可以合并为：将区间 $=x$ 的数改为 $y$。这是经典问题。考虑分块，每个块维护数组 $rt_{0 \dots m}$ 表示一个颜色的代表元，再开一个并查集。散块暴力，对于整块：

- 如果块内不存在 $x$：跳过。
- 如果块内不存在 $y$：$rt_y \gets rt_x, a_{rt_x} \gets y, rt_x \gets 0$。
- 否则如果都存在：并查集中将 $rt_x$ 的 father 设为 $rt_y$。

这样任意时刻想查询 $i$ 的真实值，在并查集上跳到根，根的颜色就是所求。

类似的，对于操作 3，散块暴力，整块如果 $x,y$ 中有至少一个没出现就用上面同样的方法，否则如果都出现过，分别交换 $a_{rt_x},a_{rt_y}$ 和 $rt_x,rt_y$ 即可。

操作 4 要求的是每种颜色的出现次数，直接在上面的过程里顺便维护，每次操作都是对 $\mathcal O(1)$ 个位置修改。操作 5 需要查询全局最大值，线段树/优先队列即可，这里不是瓶颈。

总复杂度 $\mathcal O(q\sqrt q)$。

:::success[Code]
```cpp
#include <bits/stdc++.h>

using namespace std;

const int N = 2e5 + 10, B = sqrt(N), M = N / B + 5;

int n, m, q, nums[N], ct, p[N], rt[M][N / 2], id[N], L[N], R[N], a[N], b[N];

struct Query {
	int op, l, r, x, y;
}que[N];

int get(int x) { return lower_bound(nums + 1, nums + ct + 1, x) - nums; }

struct Node {
	int l, r;
	bool operator <(const Node &h) const {
		return l < h.l;
	}
};

set<Node> ODT;

set<Node>::iterator split(int x) {
	auto it = ODT.lower_bound({x, 0});
	if (it != ODT.end() && it->l == x) return it;
	it -- ;
	auto [l, r] = *it;
	ODT.erase(it);
	ODT.insert({l, x - 1});
	return ODT.insert({x, r}).first;
}

struct DS {
	int a[N];
	set<pair<int, int>, greater<>> S;
	void modify(int x, int d) {
		S.erase({a[x], -x});
		S.insert({a[x] += d, -x});
	}
	int query() {
		for (auto it = S.begin(); ; ++ it )
			if (it->second) {
				if (it->first) return -(it->second);
				return 0;
			}
	}
}ds;

int fifa(int x) { return x == p[x] ? x : p[x] = fifa(p[x]); }

void clear(int x) {
	for (int i = L[x]; i <= R[x]; ++ i ) b[i] = a[fifa(i)];
	for (int i = L[x]; i <= R[x]; ++ i ) a[i] = b[i], rt[x][a[i]] = 0, p[i] = i;
}

void build(int x) {
	for (int i = L[x]; i <= R[x]; ++ i ) rt[x][a[i]] = i;
	for (int i = L[x]; i <= R[x]; ++ i ) p[i] = rt[x][a[i]];
}

void work(int l, int r, int &x, int y) {
	if (x == -1) x = a[fifa(l)];
	if (x == y) return;
	if (id[l] == id[r]) {
		clear(id[l]);
		for (int i = l; i <= r; ++ i )
			if (a[i] == x) a[i] = y;
		build(id[l]);
	} else {
		clear(id[l]);
		for (int i = l; i <= R[id[l]]; ++ i )
			if (a[i] == x) a[i] = y;
		build(id[l]);
		
		clear(id[r]);
		for (int i = L[id[r]]; i <= r; ++ i )
			if (a[i] == x) a[i] = y;
		build(id[r]);
		
		for (int i = id[l] + 1; i < id[r]; ++ i ) {
			if (rt[i][x] == 0) continue;
			if (rt[i][y] == 0) {
				a[rt[i][x]] = y;
				rt[i][y] = rt[i][x];
				rt[i][x] = 0;
			} else {
				p[rt[i][x]] = rt[i][y];
				rt[i][x] = 0;
			}
		}
	}
}

void Swap(int x, int y) {
	for (int i = 1; i <= id[ct - 1]; ++ i ) {
		if (rt[i][x] == 0 && rt[i][y] == 0) continue;
		if (rt[i][y] == 0) {
			a[rt[i][x]] = y;
			rt[i][y] = rt[i][x];
			rt[i][x] = 0;
		} else if (rt[i][x] == 0) {
			a[rt[i][y]] = x;
			rt[i][x] = rt[i][y];
			rt[i][y] = 0;
		} else {
			swap(a[rt[i][x]], a[rt[i][y]]);
			swap(rt[i][x], rt[i][y]);
		}
	}
}

signed main() {
	ios::sync_with_stdio(0);
	cin.tie(0), cout.tie(0);
	cin >> n >> m >> q;
	nums[ ++ ct] = 1, nums[ ++ ct] = n + 1;
	for (int i = 1; i <= q; ++ i ) {
		cin >> que[i].op;
		if (que[i].op == 1) {
			cin >> que[i].l >> que[i].r >> que[i].x;
			nums[ ++ ct] = que[i].l, nums[ ++ ct] = que[i].r + 1;
		} else if (que[i].op == 2) cin >> que[i].x >> que[i].y;
		else if (que[i].op == 3) cin >> que[i].x >> que[i].y;
		else if (que[i].op == 4) cin >> que[i].x;
	}
	sort(nums + 1, nums + ct + 1);
	ct = unique(nums + 1, nums + ct + 1) - nums - 1;
	
	for (int i = 1; i <= ct - 1; ++ i ) {
		id[i] = (i + B - 1) / B;
		R[id[i]] = i, L[id[i]] = L[id[i]] ?: i;
	}
	
	for (int i = 1; i <= id[ct - 1]; ++ i ) build(i);
	ds.a[0] = nums[ct] - nums[1];
	for (int i = 0; i <= m; ++ i ) ds.S.emplace(ds.a[i], -i);
	
	ODT.insert({1, ct - 1});
	for (int i = 1; i <= q; ++ i ) {
		auto [op, l, r, x, y] = que[i];
		if (op == 1) {
			l = get(l), r = get(r + 1) - 1;
			auto R = split(r + 1), L = split(l);
			for (auto it = L; it != R; ++ it ) {
				int y = -1;
				work(it->l, it->r, y, x);
				int len = nums[(it->r) + 1] - nums[it->l];
				ds.modify(y, -len);
				ds.modify(x, len);
			}
			ODT.erase(L, R);
			ODT.insert({l, r});
		} else if (op == 2) {
			int len = ds.a[x];
			ds.modify(x, -len);
			ds.modify(y, len);
			work(1, ct - 1, x, y);
		} else if (op == 3) {
			int p = ds.a[x], q = ds.a[y];
			Swap(x, y);
			ds.modify(x, q - p);
			ds.modify(y, p - q);
		} else if (op == 4) {
			cout << ds.a[x] << '\n';
		} else {
			cout << ds.query() << '\n';
		}
	}
	
	return 0;
}
```
