## 题意

给定一颗树，边权均为 $1$。求
$$
\sum_{i=1}^{n}\sum_{j=i+1}^{n}\left[d(i,j)\in[L,R]\right]d(i,j)
$$
其中 $d(i,j)$ 表示 $i,j$ 两点之间简单路径的长度。

## 解法

树上路径问题，点分治是显然的。

找到重心 $u$ 后枚举儿子 $v$，那么可以统计 $v$ 与之前统计过的儿子和 $u$ 对答案的贡献。

假设当前正在处理距离 $u$ 长度 $d$ 的 $v$ 的子孙 $t$，可以注意到转移如下（忽略 $d>L$ 或 $d>R$ 的情况）：
$$
[L-d,R-d]\to[L,R]
$$

由于答案需要统计每个长度的大小和数量，那么就不妨设之前加入的长度为 $a_i$，出现了 $b_i$ 次。

那么贡献为
$$
\sum(a_i+d)b_i=\left(\sum a_ib_i\right)+d\left(\sum b_i\right)
$$
加入长度时，等价于单点修改；查询时，等价于区间求和。树状数组可以方便的维护。

---

然后考虑 $d>L$ 的情况。此时 $u$ 到 $t$ 的路径就可以直接贡献，可以理解为长度为 $0$ 对其的贡献。

但是树状数组无法维护下标 $0$，所以这个需要特判一下。

特别地，当 $d>L$ 并且 $d>R$ 的情况，那么就完全没有贡献了。

---

就这样，套一个点分治板子就好了。

时间复杂度 $O(n\log^2 n)$。

## 代码

:::success[AC 代码]
```cpp
#include <bits/stdc++.h>
#define int long long
using lint = long long;
using pii = std::pair<int, int>;
constexpr int N = 1e6 + 10;

bool del[N];
int n, L, R, d[N];
std::vector<int> G[N];

struct FenwickTree {
#define lowbit(i) ((i)&(-(i)))
	lint w[N];
  int Tag, tag[N];

	void reset() { ++Tag; }

	void add(int pos, lint val) {
		for (int i = pos; i < N; i += lowbit(i)) {
			if (tag[i] != Tag) tag[i] = Tag, w[i] = 0;
			w[i] += val;
		}
	}

	lint ask(int pos) const {
		if (pos == 0) return 0;
		lint res = 0;
		for (int i = pos; i; i -= lowbit(i))
			if (tag[i] == Tag) res += w[i];
		return res;
	}

	lint query(int l, int r) const {
		if (l < 1) l = 0;
		if (l > r) return 0;
		return ask(r) - ask(l - 1);
	}
} T1, T2;
// T1 维护 ai*bi
// T2 维护 bi

int get_siz(int u, int fa) {
	if (del[u]) return 0;
	int res = 1;
	for (auto v : G[u])
		if (v != fa) res += get_siz(v, u);
	return res;
}

int get_son(int u, int fa, int siz, int &son) {
	if (del[u]) return 0;
	int res = 1, max = 0;
	for (auto v : G[u]) {
		if (v == fa) continue;
		int t = get_son(v, u, siz, son);
		res += t;
		max = std::max(max, t);
	}
	max = std::max(max, siz - res);
	if (max <= siz / 2) son = u;
	return res;
}

void get_dist(int u, int fa, int dis, int &len) {
	if (del[u]) return ;
	d[len++] = dis;
	for (auto v : G[u])
		if (v != fa) get_dist(v, u, dis + 1, len);
}

lint solve(int u) {
	if (del[u]) return 0;
	get_son(u, -1, get_siz(u, -1), u);
	lint res = 0;
	del[u] = true;

	T1.reset(), T2.reset();
	for (auto v : G[u]) {
		int len = 0;
		get_dist(v, -1, 1, len);
		for (int i = 0; i < len; ++i) {
			if (L > d[i]) {
				res += T1.query(L - d[i], R - d[i]) + d[i] * T2.query(L - d[i], R - d[i]);
			} else if (L <= d[i] && d[i] <= R) {
				res += d[i];
				res += T1.query(1, R - d[i]) + d[i] * T2.query(1, R - d[i]);
			}
		}
		for (int i = 0; i < len; ++i) {
			T1.add(d[i], d[i]);
			T2.add(d[i], 1);
		}
	}

	for (auto v : G[u]) res += solve(v);
	return res;
}

signed main() {
	std::cin >> n >> L >> R;
	for (int i = 2, fa; i <= n; ++i) {
		std::cin >> fa;
		G[i].emplace_back(fa);
		G[fa].emplace_back(i);
	}
	std::cout << solve(1) << std::endl;
	return 0;
}
```
:::
