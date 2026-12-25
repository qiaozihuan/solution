:::info[AI 使用说明]
本文在写作完成后使用 DeepSeek-R1 进行了润色。
:::

:::info[工具使用说明]
本文在写作完成后使用[格式化工具](https://tj.imken.dev/)进行了润色，仅对部分行修改。
:::

题意很清楚，直接说解法。

## 解法

## 73pts

考虑先将区间转换成点。

一个位于 $i \in [l, l + len)$ 的点，它可以移动到 $i'$，由于任意次操作，若 $i' \in [l', l' + len')$，毫无疑问可以再度转换。

从而将区间转换成点，考虑将 $i \in [0, len)$，那么可以将 $l + i$ 与 $r + i$ 连边，然后 DFS 求出能连接到的最小值。

但是考虑对于 $u$ 和 $v$ 两点连边，那么两者能达到的最小值就是 $\min ({mn_u, mn_v})$，最大值同理，所以并查集即可。

### 代码

```cpp
#include <bits/stdc++.h>

using namespace std;

template <int N>
struct dsutr {
	int _[N];

	dsutr() { for (int i = 1; i < N; i ++) _[i] = i; }

	void reset(int n = N) { for (int i = 1; i < n; i ++) _[i] = i; }
	int query(int u) { return u == _[u] ? u : _[u] = query(_[u]); }
	bool samfa(int u, int v) { return query(u) == query(v); }
	int cqury(int u) const { return u == _[u] ? u : cqury(_[u]); }
	bool csmfa(int u, int v) const { return cqury(u) == cqury(v); }

	bool merge(int u, int v) {
		u = query(u), v = query(v);
		return u == v ? false : _[u] = v;
	}
};

constexpr int N = 1e4 + 1;
int n, q;
dsutr<N> dsu;

signed main() {
	ios::sync_with_stdio(false);
	cin.tie(nullptr);

	cin >> n >> q;
	for (int o, l, r, len; q; q --)
		if (cin >> o >> l; o & 1) {
			for (int i = 1; i <= n; i ++)
				if (dsu.samfa(i, l)) {
					cout << i << ' ';
					break;
				}

			for (int i = n; i; i --)
				if (dsu.samfa(i, l)) {
					cout << i << '\n';
					break;
				}
		} else {
			cin >> r >> len;

			for (int i = 0; i < len; i ++)
				dsu.merge(l + i, r + i);
		}

	return 0;
}
```

## 110pts

为什么这样很慢，因为做了大量的无效操作，很多区间本质不需要再度操作。

复杂度层面上，似乎可以考虑 $\operatorname{O}(N)$ 或者 $\operatorname{O}(N \log N)$ 甚至 $\operatorname{O}(N \sqrt N)$ 或 $\operatorname{O}(N \log^2 N)$？

考虑题目中的 $(l, r, len)$ 操作，我们很明显发现它拆为 $(l, r, len_1)$、$(l + len_1, r + len_1, len_2)$、$\cdots$（$\sum len_i = len$）。

甚至还有一定的可重复合并的性质（73pts 慢就因为此）。

考虑将其分为几个大区间，大区间如果合并直接跳过，否则继续做，如同线段树 `update` 一样推下去，合并过则跳过，否则合并。

那么考虑 ST 表。

令 $\log N$ 层，每层基本 $n$ 个点，$i$ 层管理 $[l, l + 2^i)$，考虑如同上上段的操作即可。

然后可以倍增的处理询问，然后稀疏表或者倍增式的处理询问，递归处理下一层。

然后做完了。

### 复杂度

至于复杂度，考虑总共 $\log N$ 层，每层 $N$ 个点。

考虑原来有 $N \log N$ 的连通块，每一次操作都会少一个，最终只会有 $\log N$ 连通块，所以最多合并 $N \log N - \log N$ 次。

既然查询明显 $\operatorname{O}(1)$（并查集不算），每次合并调用只会往下 $\log N$ 次，所以复杂度为 $\operatorname{O}(N \log^2 N)$。

### 代码（非完整）

```cpp
void solve(int l, int r, int k) {
	if (dsu[k].samfa(l, r)) return ; 
	if (!k) {
		l = dsu[k].query(l);
		r = dsu[k].query(r);

		mn[l] = mn[r] = min(mn[l], mn[r]); 
		mx[l] = mx[r] = max(mx[l], mx[r]);

		dsu[k].merge(l, r);

		return ;
	}
	
	dsu[k].merge(l, r);

	solve(l, r, k - 1);
	solve(l + (1 << (k - 1)), r + (1 << (k - 1)), k - 1);
}
```
