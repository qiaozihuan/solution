## $\text{Task}$

题目链接：[na12xy](https://www.luogu.com.cn/problem/P11866)。

给定 $n$ 个结点的树。要求以长度为 $12$ 的空序列 $a$，通过以下两种操作构造出给定的树：

- `1 x y`，$a_x\leftarrow y$，要求所有操作一的 $y$ 互不相同。
- `2 x y`，在 $a_x,a_y$ 之间连边。

## $\text{Solution}$

树相关的构造，可以考虑两种特殊情况：
- 考虑**链**，通过链剖分将树问题拆解成若干条链的问题，再进行组合。
- 考虑**菊花**，暂时没想到怎么用，若相关题目求推荐，感激不尽。

树构造需要的性质，一般由两个特殊位置提供：
- 考虑**重心**，在**子树大小**上提供性质。
- 考虑**直径**，在**结点距离**上提供性质。

组合起来一共四种情况，因此这类题目可以挨个套进去看看。

---

回归本题，首先考虑链如何解决，显然，从链的开头向结尾滚动，只需两个位置即可完成构造。

在树上去掉一条链后，其余点分成若干棵子树组成的森林，这些子树可以视作子问题。链上的某个点 $u$ 会对与其相连的子树的子问题产生一个位置的后效性，这是因为子树内某点需与 $u$ 连边，且在处理完子树后 $u$ 需与链上的下一个结点连边，因此 $u$ 占据的位置必须保留。

如此，只需保证这样的子问题分治过程至多只有 $12$ 层即可。

考虑如何使得**树上子问题分治**层数尽可能少，容易想到类似于**点分治**的算法，即找出当前子树的重心。

找到重心后剖出以其为根的重链，计算子问题，可以做到至多 $\log_2 n$ 层分治，显然不能通过。

剖掉重链后，由于以重心为根，结合重儿子的定义，根节点重儿子一侧产生的子树大小一定不大于原本树大小的 $\frac{1}{4}$，而根节点的轻儿子的最大大小为原本树大小的 $\frac{1}{2}$。可以发现子问题的规模并不平均，这造成这种算法并不优秀。

弄清为何只剖根节点的重链不优后，优化是显然的：剖掉重链和次大子树的重链的拼接即可。

这种算法的极限情况为根节点有且仅有三棵大小完全相等的子树，此时子问题最大规模为原问题的 $\frac{1}{3}$，因此可以做到至多 $\log_3 n$ 层分治，足以通过此题。

## $\text{Code}$

```c++
#include <bits/stdc++.h>
using namespace std;

#define I inline
#define reg register

namespace FastIO { /*省略*/ }
using namespace FastIO;

const int N = 4e5+5;
typedef tuple<int, int, int> Tint;
#define rk1(x) get<0>(x)
#define rk2(x) get<1>(x)
#define rk3(x) get<2>(x)

int n, mark[N], a[20];
vector<int> anc[N];
int sz[N], son[N];
vector<Tint> rst;
struct Edge { int to, next; } e[N<<1];
int head[N], cnt;
I void add(int u, int v) {
	e[cnt] = Edge{v, head[u]};
	head[u] = cnt++;
}

int getsize(int u, int fa) {
	int rst = 1;
	for (int i = head[u]; ~i; i = e[i].next) {
		int v = e[i].to;
		if (v != fa && !mark[v]) rst += getsize(v, u);
	}
	return rst;
}
int find_centre(int u, int fa, int all, int& mx, int& ct) {
	int rst = 1, now = 0;
	for (int i = head[u]; ~i; i = e[i].next) {
		int v = e[i].to;
		if (v != fa && !mark[v]) {
			int tmp = find_centre(v, u, all, mx, ct);
			rst += tmp; now = max(now, tmp);
		}
	}
	now = max(now, all-rst);
	if (now < mx) { mx = now, ct = u; }
	return rst;
}

void dfs(int u, int fa) {
	sz[u] = 1; son[u] = 0;
	for (int i = head[u]; ~i; i = e[i].next) {
		int v = e[i].to;
		if (v != fa && !mark[v]) {
			dfs(v, u);
			sz[u] += sz[v];
			if (!son[u] || sz[v] > sz[son[u]]) son[u] = v;
		}
	}
}

vector<int> route[N];
void find_route(int ct) {
	dfs(ct, -1);
	int mx1 = 0, pos1 = 0, mx2 = 0, pos2 = 0;
	for (int i = head[ct]; ~i; i = e[i].next) {
		int v = e[i].to;
		if (!mark[v]) {
			if (sz[v] > mx1) {
				mx1 = mx1; pos2 = pos1;
				mx1 = sz[v]; pos1 = v;
			} else if (sz[v] > mx2) {
				mx2 = sz[v]; pos2 = v;
			}
		}
	}
	while (pos1) { route[ct].emplace_back(pos1); pos1 = son[pos1]; }
	reverse(route[ct].begin(), route[ct].end());
	route[ct].push_back(ct);
	while (pos2) { route[ct].emplace_back(pos2); pos2 = son[pos2]; }
}

void perform(int rt) {
	int all = getsize(rt, -1), mx = INT_MAX, ct = -1, p = -1;
	find_centre(rt, -1, all, mx, ct);
	find_route(ct);
	for (auto x : route[ct]) mark[x] = true;
	for (int i = 0; i < (int)route[ct].size(); i++) {
		int u = route[ct][i], np = -1;
		for (int j = 1; j <= 12; j++)
			if (!a[j]) { np = j; break; }
		a[np] = u;
		rst.emplace_back(1, np, u);
		if (~p) rst.emplace_back(2, p, np);
		for (auto x : anc[u]) rst.emplace_back(2, x, np);
		a[p] = 0; p = np;
		for (int t = head[u]; ~t; t = e[t].next) {
			int v = e[t].to;
			if (!mark[v]) { 
				anc[v].emplace_back(np); perform(v);
			}
		}
	}
	a[p] = 0;
}

int main() {
	n = read();
	memset(head, -1, sizeof head);
	for (int i = 1; i < n; i++) {
		int u = read(), v = read();
		add(u, v); add(v, u);
	}
	perform(1);
	printf("%d\n", (int)rst.size());
	for (auto x : rst) printf("%d %d %d\n", rk1(x), rk2(x), rk3(x));
	return 0;
}
```
