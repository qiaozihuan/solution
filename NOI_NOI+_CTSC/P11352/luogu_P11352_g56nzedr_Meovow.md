## [题目传送门](https://www.luogu.com.cn/problem/P11352)

### Description

给定 $m$ 对前后关系，问对于每一个点，在给出了前几对前后关系时可以确定它的位置。

### Solution

首先我们知道，在第 $k$ 个时刻，$p_i$ 要被确定，需要满足它的前面和后面都确定。

我们先将全部 $m$ 条边加入图中，求出拓扑序，记为 $p_1, p_2, \ldots, p_n$。维护 $pos_u$ 表示点 $u$ 在该拓扑序中的下标。因为前 $k$ 条边构成的图 $G_k$ 是最终图 $G_m$ 的生成子图，所以 $p_1, p_2, \ldots, p_n$ 同样是任意时刻图 $G_k$ 的一个合法拓扑序。因此在时刻 $k$，拓扑序排在 $p_i$ 后面的点绝对不会到达 $p_i$。所以 $p_i$ 在时刻 $k$ 的排名要被确定，需要同时满足两个条件：
- **前缀全可达**：所有 $p_1, p_2, \ldots, p_{i-1}$ 都能在 $G_k$ 中到达 $p_i$。
- **后缀全可达**：$p_i$ 能在 $G_k$ 中到达所有 $p_{i+1}, p_{i+2}, \ldots, p_n$。

在拓扑序 $p_1, \ldots, p_n$ 中，$p_1, \ldots, p_{i-1}$ 都能到达 $p_i$ 的充要条件是：对于每一个 $j \in [1, i-1]$，都存在一条有向边 $p_j \to p_r$，满足 $j < r \le i$。

也就是说对于每个 $j$，都应该有一条边指向比 $j$ 大且不超过 $i$ 的点 $r$。

:::info[证明]{open} 

**必要性**：若存在某个 $j < i$，其所有出边都指向下标大于 $i$ 的点，则在拓扑序中 $p_j$ 无法走到 $[j + 1, i]$ 内的任何点，自然无法到达 $p_i$。

**充分性**：对 $j$ 从 $i - 1$ 倒推至 $1$ 进行数学归纳。当 $j = i - 1$ 时，$p_{i - 1}$ 必有直接连向 $p_i$ 的边。假设 $p_{j + 1}, \ldots, p_{i - 1}$ 均能到达 $p_i$，因为 $p_j$ 存在连向某个 $p_r$（$j < r \le i$）的边，所以 $p_j$ 也可由 $p_r$ 到达 $p_i$。

:::

我们设 $f(j, i)$ 表示最早出现一条边 $p_j \to p_r$ 的边的序号（$j < r \le i$）。所以 $p_i$ 满足前缀全可达的最早时刻为：$\max_{1 \le j < i} f(j, i)$。

我们维护 $A_j = f(j, i)$，观察 $i$ 从 $1$ 递增到 $n$ 时 $A_j$ 的变化：

- 初始时所有 $A_j = +\infty$；
- 当扫描到位置 $i$ 时，枚举 $p_i$ 在最终图中的所有入边 $v \to p_i$，其中边的序号为 $id$，且 $pos_v < i$。这条边会让 $pos_v$ 多了一个合法的后继 $i$，于是单点更新最小值：$A_{pos_v} = \min(A_{pos_v}, id)$；
- 更新完 $u$ 的所有入边后，直接查询区间最大值即可得到 $\max_{1 \le j \le i-1} A_j$。

同理，我们将拓扑序反转，用出边 $u \to v$ 更新 $B_{pos_v} = \min(B_{pos_v}, id)$ 并查询后缀最大值 $\max_{i + 1 \le j \le n} B_j$，可得后缀全可达的最早时刻。

则答案就是两者取最大值。

时间复杂度 $O(n \log n)$。

### AC code

```cpp
#include <bits/stdc++.h>
#define int long long

using namespace std;
using pii = pair<int, int>;

const int N = 2e5 + 5, INF = 1e18;

int n, m, in[N], qq[N], p[N], pos[N], tl[N], tr[N], ans[N], idx, cnt;
vector<pii> G[N], G2[N];

struct Segment_Tree {
	struct Tree {
		int maxx;
	} tr[N << 2];
	void Push_up (int i) {
		tr[i].maxx = max (tr[i << 1].maxx, tr[i << 1 | 1].maxx);
	}
	void Build (int i, int l, int r) {
		tr[i].maxx = INF;
		if (l == r) {
			return ;
		}
		int Mid = l + r >> 1;
		Build (i << 1, l, Mid);
		Build (i << 1 | 1, Mid + 1, r);
	}
	void Modify (int i, int l, int r, int x, int val) {
		if (l == r) {
			if (val < tr[i].maxx) {
				tr[i].maxx = val;
			}
			return ;
		}
		int Mid = l + r >> 1;
		if (x <= Mid) {
			Modify (i << 1, l, Mid, x, val);
		} else {
			Modify (i << 1 | 1, Mid + 1, r, x, val);
		}
		Push_up (i);
	}
	int Query (int i, int l, int r, int L, int R) {
		if (L > R) return 0;
		if (L <= l && r <= R) {
			return tr[i].maxx;
		}
		int Mid = l + r >> 1, res = 0;
		if (L <= Mid) {
			res = max (res, Query (i << 1, l, Mid, L, R));
		} 
		if (R > Mid) {
			res = max (res, Query (i << 1 | 1, Mid + 1, r, L, R));
		}
		return res;
	}
} Tr;

void Topo () {
	queue<int> q;
	for (int i = 1; i <= n; i++) {
		if (!in[i]) {
			qq[++idx] = i;
			q.push (i);
		}
	}
	while (!q.empty ()) {
		int now = q.front ();
		q.pop ();
		p[++cnt] = now;
		pos[now] = cnt;
		for (pii it : G[now]) {
			int v = it.first;
			in[v]--;
			if (!in[v]) {
				qq[++idx] = v;
				q.push (v);
			}
		}
	}
}

signed main() {
    ios::sync_with_stdio(false);
    cin.tie(0), cout.tie(0);
	cin >> n >> m;
	for (int i = 1, x, y; i <= m; i++) {
		cin >> x >> y;
		G[x].push_back (make_pair (y, i));
		G2[y].push_back (make_pair (x, i));
		in[y]++;
	}
	Topo ();
	Tr.Build (1, 1, n);
	for (int i = 1; i <= n; i++) {
		int u = p[i];
		for (pii it : G2[u]) {
			int v = it.first, id = it.second;
			Tr.Modify (1, 1, n, pos[v], id);
		}
		tl[i] = Tr.Query (1, 1, n, 1, i - 1);
	}
	Tr.Build (1, 1, n);
	for (int i = n; i >= 1; i--) {
		int u = p[i];
		for (pii it : G[u]) {
			int v = it.first, id = it.second;
			Tr.Modify (1, 1, n, pos[v], id);
		}
		tr[i] = Tr.Query (1, 1, n, i + 1, n);
	}
	for (int i = 1; i <= n; i++) {
		int res = max (tl[i], tr[i]);
		ans[p[i]] = (res >= INF ? -1 : res);
	}
	for (int i = 1; i <= n; i++) {
		cout << ans[i] << ' ';
	}
    return 0;
}
```
