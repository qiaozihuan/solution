# 背包

## 题面

本题中，你需要解决完全背包问题。

有 $n$ 种物品，第 $i$ 种物品单个体积为 $v_i$、价值为 $c_i$。

$q$ 次询问，每次给出背包的容积 $V$，你需要选择若干个物品，每种物品可以选择任意多个（也可以不选），在选出物品的体积的和**恰好**为 $V$ 的前提下最大化选出物品的价值的和。你需要给出这个最大的价值和，或报告不存在体积和恰好为 $V$ 的方案。

对于所有测试数据，$1 \le n \le 50, 1 \le v_i \le 10^5, 1 \le c_i \le 10^6, 1 \le q \le 10^5, 10^{11} \le V \le 10^{12}$。

## 分析

我们先考虑没有价值时该怎么做。

显然，我们可以选取一个 $v_i$ 最小的物品的体积记为模数 $m$，然后从所有 $0\leq j<m$ 的 $j$ 到 $(j+v_i)\bmod m$ 连接一条长度为 $v_i$ 的边，然后跑一边最短路即可得到答案。

但是这道题有价值，怎么办呢？

我们先选取 $\frac{c_i}{v_i}$ 最大的一个物品的体积 $v_i$ 记为模数 $m$，价值记为 $w$。

然后考虑对于两个方案 $(v_x,c _x), (v_y, c_y)$ 在 $v_x\equiv v_y\pmod m$ 时如何判断哪个方案更优，不妨假设此时 $v_x<v_y$，则可以得到其权值为 $c_y+\frac{v_x-v_y}{m}\times w$，那么最大化 $c_y-\frac{v_y}{m}\times w$，也即只需要在图上跑最长路，求最大的 $\frac{v}{m}\times w$ 就可以得到答案了。

因为这张图不包含正环，且我们不经过重复点（可以证明经过重复点一定不优），所以最优方案得到的 $V$ 一定有 $V\leq m^2=10^{10}$，根据题目数据范围的 $V\geq 10^{11}$ 即可保证正确性。

## 代码

```cpp
#include <bits/stdc++.h>

int main() {
#define int long long
//	freopen("in.txt", "r", stdin);
//	freopen("out.txt", "w", stdout);
	constexpr int inf = 0x3f3f3f3f3f3f3f3f;
	constexpr int inf2 = 0x3f3f3f3f3f3f3f;
	std::ios::sync_with_stdio(false);
	std::cin.tie(nullptr);
	int n, q;
	std::cin >> n >> q;
	std::vector<int> v(n + 1), c(n + 1);
	int w = 0, m = 1;
	for (int i = 1; i <= n; ++i) {
		std::cin >> v.at(i) >> c.at(i);
		if(w * v.at(i) < m * c.at(i)) {
			w = c.at(i);
			m = v.at(i);
		}
	}
	std::vector<int> _v(n + 1), _d(n + 1);
	for (int i = 1; i <= n; ++i) {
		_v.at(i) = v.at(i) % m;
		_d.at(i) = v.at(i) / m;
	}
	std::vector<int> f(m + 1, -inf);
	f.at(0) = 0;
	for (int i = 1; i <= n; ++i) {
		auto gcd = [&](int x, int y) {
			int cnt = 0;
			while (y != 0) {
				if (x < y) {
					x ^= y ^= x ^= y;
				}
				if ((x & 1) && (y & 1)) {
					x -= y;
				} else if (x & 1) {
					y >>= 1;
				} else if (y & 1) {
					x >>= 1;
				} else {
					x >>= 1;
					y >>= 1;
					++cnt;
				}
			}
			return x << cnt;
		};
		for (int j = 0; j < gcd(v.at(i), m); ++j) {
			int cur = 0;
			int t = j;
			while (cur < 2) {
				int q = t + _v.at(i), d = _d.at(i);
				if(q >= m) {
					q -= m;
					d++;
				}
				f.at(q) = std::max(f.at(q), f.at(t) + c.at(i) - d * w);
				t = q;
				if (t == j) {
					++cur;
				}
			}
		}
	}
	for(int i = 1; i <= q; ++i) {
		int V;
		std::cin >> V;
		int p = V % m;
		if(f.at(p) <= -inf2) {
			std::cout << "-1\n";
		} else {
			std::cout << f.at(p) + V / m * w << "\n";
		}
	}
	return 0;
}
```
