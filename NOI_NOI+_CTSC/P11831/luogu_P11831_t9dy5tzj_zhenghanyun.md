## 前言

场上先开了 T3 并看错 T3 题面浪费了 1h+，导致最后 20min 会了这个题并在结束前 2min 写完但 sample WA 了，死了死了。

## 正文

首先先用 `bitset` 预处理每个点可达的点，这里需要手写 `bitset` 方便后续处理。

以 $w$ 为块长进行分块，先考虑没有修改的情况。

暴力枚举 $\mathcal{O}(\frac{n}{w})$ 个块，对于每个块求出能对当前查询产生贡献的有哪些，使用二进制状压，再查询这个集合能产生贡献的集合中 $b$ 最大的是哪个。

前者可以对一个块预处理一下按 $a$ 排序后的结果，查询时在上面二分计算满足 $a$ 序列限制的二进制表示，再和当前节点能到达的集合做一个按位与。

后者可以预处理按 $b$ 排序后前 $k$ 大的组成的集合，查询时二分查找。

带上修改的话直接暴力重构整个块即可。

时间复杂度 $\mathcal{O}(\frac{n(m + q)}{w} \log w)$，比大部分做法复杂度劣，但是常数很小并且时限很大，可以通过。

如果被卡常了可以加一个剪枝，如果当前这块 $b$ 序列的 $\max$ 比前面已经求得的答案小就不去计算，这样会快很多。

## 代码

[submission](https://www.luogu.com.cn/record/205693222)

``` cpp
#include <bits/stdc++.h>
using namespace std;

typedef long long ll;

const int N = 1e5 + 5;

typedef unsigned long long ull;

struct Bitset {
	ull p[1570];

	inline void clear() {
		memset(p, 0, sizeof(p));
	}

	inline void set(const int &pos) {
		p[pos >> 6] |= (1ull << (pos & 63));
	}

	inline bool query(const int &pos) const {
		return (p[pos >> 6] >> (pos & 63)) & 1;
	}

	inline void operator|=(const Bitset &rhs) {
		for (int i = 0; i < 1570; ++i) {
			p[i] |= rhs.p[i];
		}
	}
} P[N];

int c, T, n, m, q, a[N << 1], b[N << 1];

vector <int> vec[N];

ull msk1[1570][64], msk2[1570][64];

int val1[1570][64], val2[1570][64];

inline void build(int id) {
	vector <int> tmp(64);
	for (int i = 0; i < 64; ++i) {
		tmp[i] = (id << 6 | i);
	}
	sort(tmp.begin(), tmp.end(), [](int x, int y) {
		return a[x] < a[y];
	});
	for (int i = 0; i < 64; ++i) {
		if (i == 0) {
			msk1[id][i] = 0;
		} else {
			msk1[id][i] = msk1[id][i - 1];
		}
		msk1[id][i] |= (1ull << (tmp[i] & 63));
		val1[id][i] = a[tmp[i]];
	}
	sort(tmp.begin(), tmp.end(), [](int x, int y) {
		return b[x] < b[y];
	});
	for (int i = 63; ~i; --i) {
		if (i == 63) {
			msk2[id][i] = 0;
		} else {
			msk2[id][i] = msk2[id][i + 1];
		}
		msk2[id][i] |= (1ull << (tmp[i] & 63));
		val2[id][i] = b[tmp[i]];
	}
}

inline ull query1(int id, int d) {
	if (d < val1[id][0]) {
		return 0;
	}
	int sta = 0;
	for (int i = 5; ~i; --i) {
		(val1[id][sta | (1 << i)] <= d) && (sta |= (1 << i));
	}
	return msk1[id][sta];
}

inline int query2(int id, ull p) {
	if (!p) {
		return 0;
	}
	int sta = 0;
	for (int i = 5; ~i; --i) {
		(p & msk2[id][sta | (1 << i)]) && (sta |= (1 << i));
	}
	return val2[id][sta];
}

inline void solve() {
	memset(a, 0, sizeof(a));
	memset(b, 0, sizeof(b));
	cin >> n >> m >> q;
	for (int i = 1; i <= n; ++i) {
		vec[i].clear();
	}
	while (m--) {
		int u, v;
		cin >> u >> v;
		vec[u].emplace_back(v);
	}
	for (int i = 1; i <= n; ++i) {
		cin >> a[i];
	}
	for (int i = 1; i <= n; ++i) {
		cin >> b[i];
	}
	for (int i = n; i; --i) {
		P[i].clear();
		P[i].set(i);
		for (auto u: vec[i]) {
			P[i] |= P[u];
		}
	}
	for (int i = 0; i < 1570; ++i) {
		build(i);
	}
	while (q--) {
		int op;
		cin >> op;
		if (op == 1) {
			int x, y;
			cin >> x >> y;
			swap(a[x], a[y]);
			build(x >> 6), build(y >> 6);
		} else if (op == 2) {
			int x, y;
			cin >> x >> y;
			swap(b[x], b[y]);
			build(x >> 6), build(y >> 6);
		} else {
			int x, l, r, res = 0;
			cin >> x >> l >> r;
			for (int i = 0; i < 1570; ++i) {
				if (val2[i][63] < res) {
					continue;
				}
				ull p = query1(i, r) ^ query1(i, l - 1);
				p &= P[x].p[i];
				res = max(res, query2(i, p));
			}
			cout << res << "\n";
		}
	}
}

int main() {
#ifdef LOCAL
	assert(freopen("recall.in", "r", stdin));
	assert(freopen("recall.out", "w", stdout));
#endif
	ios::sync_with_stdio(false); cin.tie(nullptr); cout.tie(nullptr);
	cin >> c >> T;
	while (T--) {
		solve();
	}
	return 0;
}
```
