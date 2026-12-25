我们追踪队首是什么。容易发现并归纳证明，队首维护的是前缀严格最大值，下简称前缀 $\max$。

将查询的序列中的前缀 $\max$ 去除，剩下一个序列 $a'$，当加入 $a'$ 中的元素 $a_i'$ 时，队尾一定会变为 $a_i'$，根据前一个队尾即 $a_{i - 1}'$ 与 $a_i'$ 的大小关系，若 $a_{i - 1}' \ge a_i'$，则队列长度加一。

于是答案即为 $1 + \sum[a_{i - 1}' \ge a_i']$。我们认为 $a'_0$ 是 $a_l$，即加入的第一个元素。

这个做法目前和暴力模拟复杂度相同，考虑优化。

首先需要维护前缀 $\max$，这实际上就是单调栈。倒着扫一遍 $a_i$，单调栈里面维护一个严格上升序列即可。

然后需要维护 $\sum[a_{i - 1}' \ge a_i']$。若 $a_x$ 对应 $a_i'$，我们在 $x$ 这一处令 $v_x = [a_{i - 1}' \ge a_i']$，那么查询 $[l, r]$ 就相当于扫到 $l$ 时，查询 $\sum_{i = l} ^ r v_i$。尝试维护 $v$ 的变化，当单调栈弹出一个下标 $y$ 时，此时 $y$ 前面的数都不是前缀 $\max$，$v_y$ 变为 $[a_y\le a_{y - 1}]$；同时 $y$ 右边第一个非前缀 $\max$ 的数 $\text{nxt}_y$，其 $v$ 值变为 $[a_{\text{nxt}_y}\le a_y]$。

$\text{nxt}_i$ 可以在单调栈插入新值时维护，$v$ 可以用树状数组做单点加区间查。$v_i$ 值变化可以视作减去 $v_i$ 再加上变化成的新值，一个常数更小的方法是，维护 $\text{to}_i$ 表示 $v_i=[a_i\le a_{\text{to}_i}]$，然后每次修改就减掉 $[a_i\le a_{\text{to}_i}]$，然后更新 $\text{to}_i$。

时间复杂度 $\Omicron((n + q)\log n)$。

:::info[code]
```cpp
#include <bits/stdc++.h>
using namespace std;
typedef long long ll;
const int maxn = 500007, p = 998244353;
int n, q, a[maxn], nxt[maxn], to[maxn], ans[maxn];
struct Qry {
	int r, id;
};
vector<Qry> Q[maxn];
struct BIT {
	int val[maxn];
	void add(int x, int k) {
		for (; x <= n; x += x & (-x)) val[x] += k;
	}
	int ask(int x) {
		int E = 0;
		for (; x; x -= x & (-x)) E += val[x];
		return E;
	}
}tr;
int main(void) {
	//freopen("data.in", "r", stdin);
	//freopen("data.out", "w", stdout);
	ios::sync_with_stdio(0), cin.tie(0);
	
	cin >> n >> q;
	for (int i = 1; i <= n; i++) cin >> a[i];
	for (int i = 1, l, r; i <= q; i++) {
		cin >> l >> r;
		Q[l].emplace_back(Qry{r, i});
	}
	vector<int> st;
	for (int i = n; i >= 1; i--) {
		for (; !st.empty() && a[st.back()] <= a[i]; ) {
			int v = st.back();
			tr.add(nxt[v], (a[nxt[v]] <= a[v]) - (a[nxt[v]] <= a[to[nxt[v]]]));
			to[nxt[v]] = v;
			tr.add(v, a[v] <= a[v - 1]), to[v] = v - 1;
			st.pop_back();
		}
		nxt[i] = i + 1;
		if (!st.empty() && st.back() == i + 1) nxt[i] = nxt[i + 1];
		st.emplace_back(i);
		for (auto x : Q[i]) {
			ans[x.id] = tr.ask(x.r) + 1;
		}
	}
	for (int i = 1; i <= q; i++) {
		cout << ans[i] << "\n";
	}
	
	return 0;
}
```
:::
