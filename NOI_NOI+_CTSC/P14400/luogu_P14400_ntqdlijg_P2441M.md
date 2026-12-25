## 题意

给定一个 $n$ 个点的环，点 $i$ 初始权值为 $a_i$。$q$ 次询问 $l,r,x$，依次遍历点 $i=l,\cdots,r$：

- 若 $a_i>x$，交换 $a_i$ 和 $x$ 的值。

对每个询问回答 $x$ 的最终值。$1\leq n\leq 4\times 10^5$，$1\leq q\leq 2.5\times 10^4$。

## 题解

清新分块题。

首先这个环是来搞笑的，把它变成序列，若 $l>r$ 拆成两段区间即可。

考虑分块。

不妨先想整块怎么做。此时我们不妨只关注块中元素构成的可重集 $S$ 的变化。设 $S$ 中元素的最大值为 $mx$，考虑不同的 $x$ 带来的影响：

- $x\geq mx$：操作对该块没有影响。
- $x<mx$：此时我们会从 $S$ 中删除 $mx$，再插入 $x$。而 $x$ 的值会对应变成 $mx$。

于是我们只需在每个块上用一个大根堆维护 $S$ 即可。

再来考虑散块怎么做。由于处理整块时我们只关心元素构成的可重集，所以每个位置对应的数我们并不清楚。考虑如何由整块上的所有操作构成的可重集 $P=\{x_1,x_2,\cdots,x_m\}$，还原整块中每个位置对应的数。

不妨先考察整块中的第一个元素 $a_p$ 如何变化。考虑 $mn=\min\limits_{x\in P}x$，不难发现若 $mn\geq a_p$ 则无事发生，否则 $a_p$ 会变成 $mn$，并且此时，**我们可以等效地在 $P$ 中用 $a_p$ 代替 $mn$**。对于 $a_{p+1}$，同样考察 $P$ 中最小值即可，以此类推。我们发现，我们完全可以用和刚才类似的方法维护这个过程，更具体地，我们用小根堆维护 $P$，然后遍历块中元素对应更新即可。

设块长为 $B$，则时间复杂度为 $\mathcal{O}((B+\dfrac{n}{B})\log{n})$，取 $B=\sqrt{n}$ 即可 $\mathcal{O}(\sqrt{n}\log{n})$ 地解决本题。

:::success[代码]

```cpp
int n, q, B, a[N];
int bl[N], lb[BC], rb[BC];
priority_queue<int> P[BC];
priority_queue<int, vector<int>, greater<>> Q[BC];

inline void rebuild(int id) {
	auto &pq = Q[id];
	if (pq.empty()) return;
	int l = lb[id], r = rb[id];
	for (int i = l; i <= r; ++i)
		if (a[i] > pq.top()) pq.push(a[i]), a[i] = pq.top(), pq.pop();
	priority_queue<int, vector<int>, greater<>>().swap(pq);
}
inline int query(int l, int r, int x) {
	int b1 = bl[l], b2 = bl[r];
	if (b1 == b2) {
		rebuild(b1);
		for (int i = l; i <= r; ++i) if (a[i] > x) swap(a[i], x);
		return priority_queue<int>(a + lb[b1], a + rb[b1] + 1).swap(P[b1]), x;
	}
	rebuild(b1), rebuild(b2);
	for (int i = l; i <= rb[b1]; ++i) if (a[i] > x) swap(a[i], x);
	priority_queue<int>(a + lb[b1], a + rb[b1] + 1).swap(P[b1]);
	for (int i = b1 + 1, tp; i < b2; ++i) {
		if (x >= P[i].top()) continue;
		Q[i].push(x);
		P[i].push(x), x = P[i].top(), P[i].pop();
	}
	for (int i = lb[b2]; i <= r; ++i) if (a[i] > x) swap(a[i], x);
	return priority_queue<int>(a + lb[b2], a + rb[b2] + 1).swap(P[b2]), x;
}
```

:::
