蒟蒻刚学完线段树分治，刚好找到这题练手，所以来写份题解加深一下记忆。

## Sol

前置芝士：[P5787 【模板】线段树分治 / 二分图](https://www.luogu.com.cn/problem/P5787)

先考虑没有删除的时候怎么做。

首先，对于一个区间 $[l_1,r_1]$ 与另一个区间 $[l_2,r_2]$ 如果有交且不包含，那么必须满足一下两种情况种的一种：

- $l_2 < l_1 \le r_2 < r_1$
- $l_1 < l_2 \le r_1 < r_2$

拆开来看就是：

- $l_2 < l_1, l_1 \le r_2 < r_1$
- $r_2 > r_1, l_1 < l_2 \le r_1$

不难发现，这些条件可以用线段树维护。对于第一个条件，由于要求 $l_2 < l_1$，所以自然是 $l_2$ 越小越好，所以对于每一个 $r_2$ 存所对应的 $l_2$ 的最小值，查询是判断 $[l_1, r_1)$ 之间的最小值是否小于 $l_1$ 即可，对于第二个条件，大体思路是一样的，只是是记录最大值。

加入删除操作之后，我们发现原先的方法不在能满足我们的需求，所以，我们想到先将其离线下来，在使用线段树分治来解决。把询问操作看做时间轴，那么每次勘探就对应着时间轴上的线段（如果没有删除那么终点就是 $q$，否则就是删除的那个操作的时间减 $1$），把这些线段挂到一个线段树上，每次进入一个节点就把挂到这个节点上的线段加进去，离开时在回退回去（可以用一个栈记录），到达叶子节点时如果还是可行那么就是可行的，反之亦然，如果不可行那么就把这一块全部标记为不可行，不用再向下遍历了。

最后输出答案即可（我是在中途就输出的）。

~~由于蒟蒻太菜，所以可能对于线段树分治这一块讲的不是很好，不理解的同学可以去模版题的题解看看。~~

:::success[Code]
```cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long
#define rep(i, s, t) for (int i = s; i <= t; i++)
#define pre(i, s, t) for (int i = s; i >= t; i--)
#define ls u << 1
#define rs u << 1 | 1
#define mid (((l) + (r)) >> 1)
using PII = pair<int, int>;
const int N = 2e5 + 2, INF = 2e9;
int n, m, q, t[2][N << 2];
vector<PII> tr[N << 2];
struct node { int l, r, ltm, rtm; } a[N];
int cal(int x, int y, int op) { return !op ? min(x, y) : max(x, y); }
void pushup(int u, int op) { t[op][u] = cal(t[op][ls], t[op][rs], op); }
void build(int u, int l, int r) {
	t[0][u] = INF, t[1][u] = 0;
	if (l == r) return;
	build(ls, l, mid), build(rs, mid + 1, r);
}
void modify(int u, int l, int r, int p, int d, int op, vector<PII> &s) {
	if (l > p || r < p) return;
	s.push_back({u, t[op][u]});
	if (l == r) return t[op][u] = cal(t[op][u], d, op), void();
	modify(ls, l, mid, p, d, op, s), modify(rs, mid + 1, r, p, d, op, s), pushup(u, op);
}
int query(int u, int l, int r, int ql, int qr, int op) {
	if (l > qr || r < ql) return !op ? INF : 0;
	if (ql <= l && r <= qr) return t[op][u];
	return cal(query(ls, l, mid, ql, qr, op), query(rs, mid + 1, r, ql, qr, op), op);
}
void update(int u, int l, int r, int ql, int qr, PII v) {
	if (l > qr || r < ql) return;
	if (ql <= l && r <= qr) return tr[u].push_back(v);
	update(ls, l, mid, ql, qr, v), update(rs, mid + 1, r, ql, qr, v);
}
void printNo(int k) { while (k--) cout << "No\n"; }
void back(vector<PII> s[]) {
	rep(i, 0, 1) reverse(begin(s[i]), end(s[i]));
	for (auto [x, y] : s[0]) t[0][x] = y;
	for (auto [x, y] : s[1]) t[1][x] = y;
}
void dfs(int u, int l, int r) {
	vector<PII> s[2];
	for (auto [L, R] : tr[u]) {
		if (query(1, 1, n, L, R - 1, 0) < L) return printNo(r - l + 1), back(s);
		if (query(1, 1, n, L + 1, R, 1) > R) return printNo(r - l + 1), back(s);
		modify(1, 1, n, R, L, 0, s[0]), modify(1, 1, n, L, R, 1, s[1]);
	}
	if (l == r) return cout << "Yes\n", back(s);
	dfs(ls, l, mid), dfs(rs, mid + 1, r), back(s);
}
signed main() {
	ios::sync_with_stdio(0);
	cin.tie(0), cout.tie(0);
	cin >> n >> q;
	for (int op, x, y, i = 1; i <= q && cin >> op >> x; i++)
		if (op == 1 && cin >> y) a[i] = {x, y, i, q};
		else a[x].rtm = i - 1;
	build(1, 1, n);
	rep(i, 1, q) if (a[i].l) update(1, 1, q, a[i].ltm, a[i].rtm, {a[i].l, a[i].r});
	return dfs(1, 1, q), 0;
}
```
:::

感觉这题还是比较码农的，建议是两个树（最大值与最小值）一起维护（用 $op$ 区分），不然我都不知道要敲多少。
