[Link](https://www.luogu.com.cn/problem/P17738)

::::warning[观前提示]{open}
这篇题解里的做法可能**不是正解**，也许是因为 computer faster 才使得这种思路可以通过该题，勿喷。

本文较长，所以适当使用了折叠块，供读者更方便的阅读。
::::

::::info[题意简述]
给出一个长度为 $N$ 的硬币序列 $a$ 的初始面值和 $Q$ 次操作，有两种不同的操作：

- 操作 $1$：将第 $x$ 个硬币面值改成 $y$，也就是把 $a_x$ 改成 $y$。
- 操作 $2$：查询最小的数 $cur$ 满足无法用 $\{a_l, \dots, a_r\}$ 的任何一个子集，使得子集中的硬币面值之和等于 $cur$。
::::

下面给出一种分块做法。

::::info[预处理序列 $a$]
先把序列 $a$ 按顺序分成若干长度不大于 $B$ 的块，对于第 $i$ 个块，我们可以这样处理：记录块内元素从小到大排序后的序列 $v_i$，并用 $s_{i, j}$ 记录 $\sum_{k=1}^{j} v_{i,k}$。
::::

预处理的时间复杂度是 $O(N \log B)$。

::::info[操作 $1$]
对于操作 $1$，可以直接修改 $a_x$，然后把 $a_x$ 所属的块重建。
::::

这样一次操作 $1$ 的时间复杂度是 $O(B\log B)$。

::::info[操作 $2$]
对于操作 $2$，发现不能直接做，我们可以把操作 $2$ 进行如下转化：

设当前已经能够表示出 $[0,cur]$ 内的所有整数，设 $sum$ 为区间内所有面值不大于 $cur + 1$ 的硬币面值之和。

- 若 $sum = cur$，说明区间内不存在面值为 $cur + 1$ 的硬币，那么 $cur + 1$ 就无法被表示，因此答案就是 $cur + 1$，跳出循环。
- 否则，也就是 $sum > cur$，那么说明加入所有面值为 $cur + 1$ 的硬币后，可以表示 $[0,sum]$ 内的所有整数，令 $cur \leftarrow sum$ 继续循环。

为了方便理解，给出部分代码：

```cpp
cur = 0;
while (1) {
	sum = qry(x, y, cur + 1); // 查询区间 [x, y] 内所有面值不大于 cur + 1 的硬币面值之和
	if (sum == cur) {
		break;
	}
	cur = sum;
}
std::cout << cur + 1 << '\n';
```

:::info[正确性证明]
当 $sum > cur$ 时，说明存在面值等于 $cur + 1$ 的硬币，因为目前可以表示 $[0, cur]$ 内的所有整数，那么加入一个面值为 $cur + 1$ 的硬币后可以表示 $[0, 2cur + 1]$ 内的所有整数，继续加入剩余面值为 $cur + 1$ 的硬币会持续拓展可以表示的数的右区间，直到变成 $[0, sum]$，也就是上面所说的，加入所有面值为 $cur + 1$ 的硬币后，可以表示 $[0,sum]$ 内的所有整数。
:::

这样操作 $2$ 的难点就转化成查询区间内面值不大于 $cur + 1$ 的硬币面值之和了。

那该如何快速查询呢？依旧考虑分块。

- 对于散块的部分我们可以暴力查找；
- 对于整块的部分，假设我们现在查询第 $x$ 个块，因为我们已经对一个块内的数进行了排序，所以我们可以进行二分查找不超过 $cur + 1$ 的最大的数的位置 $pos$，然后加上这个位置的前缀和 $s_{x,pos}$ 即可。
::::

一次操作 $2$ 的时间复杂度：散块查询是 $O(B)$ 的，整块查询是 $O(\frac{N}{B} \log B)$，而由于 $cur$ 的更新次数不会超过 $\log V$ 次，所以复杂度是 $O(\log V(B + \frac{N}{B} \log B))$。其中 $V$ 是 $a_i$ 的上限，也就是 $2\times 10^5$。

::::info[$$cur$$ 更新次数不会超过 $\log V$ 的证明]
由于每次更新时 $sum$ 相较于 $cur$ 都会加上面值等于 $cur + 1$ 的硬币，所以 $sum \ge 2cur + 1$，所以更新次数不会超过 $\log V$。
::::

综上所述，整个程序总时间复杂度为 $O(N \log B + Q(B \log B + \log V(B + \frac{N}{B} \log B)))$，实测发现 $B$ 取 $\sqrt N$ 时跑得很快，此时时间复杂度是 $O(N\log \sqrt N + Q\log V\sqrt N \log \sqrt N)$，可能需要一些卡常才能通过。

::::success[AC 代码]
```cpp
// Problem: P17738 [ICPC 2019 Xuzhou R] Yuuki and a problem
// Contest: Luogu
// URL: https://www.luogu.com.cn/problem/P17738
// Memory Limit: 512 MB
// Time Limit: 4000 ms

#include <iostream>
#include <algorithm>

namespace Qwarth {

using i64 = long long;

const int N = 200007;
const int B = 500;
const int V = 200000;

int n, m, Q;
int a[N], L[N], R[N];
int v[N / B + 5][B + 5];
i64 s[N / B + 5][B + 5];

inline void build(int x) {
	int sz = R[x] - L[x] + 1;
	for (int i = L[x]; i <= R[x]; ++i) {
		v[x][i - L[x] + 1] = a[i];
	}
	std::sort(v[x] + 1, v[x] + 1 + sz);
	s[x][0] = 0;
	for (int i = 1; i <= sz; ++i) {
		s[x][i] = s[x][i - 1] + v[x][i];
	}
}

inline i64 qry(int l, int r, int x) {
	i64 res = 0;
	int bl = (l - 1) / B + 1, br = (r - 1) / B + 1;
	if (bl == br) {
		for (int i = l; i <= r; ++i) {
			res += (a[i] <= x) ? a[i] : 0;
		}
	} else {
		for (int i = l; i <= R[bl]; ++i) {
			res += (a[i] <= x) ? a[i] : 0;
		}
		for (int i = bl + 1; i < br; ++i) {
			if (x < v[i][1]) {
				continue;
			}
			int sz = R[i] - L[i] + 1;
			if (x >= v[i][sz]) {
				res += s[i][sz];
			} else {
				int lo = 1, hi = sz, pos = 0;
				while (lo <= hi) {
					int mid = (lo + hi) >> 1;
					if (v[i][mid] <= x) {
						pos = mid;
						lo = mid + 1;
					} else {
						hi = mid - 1;
					}
				}
				res += s[i][pos];
			}
		}
		for (int i = L[br]; i <= r; ++i) {
			if (a[i] <= x) {
				res += a[i];
			}
		}
	}
	return res;
}

void main() {
	std::cin >> n >> Q;
	m = (n - 1) / B + 1;
	for (int i = 1; i <= n; ++i) {
		std::cin >> a[i];
	}
	for (int i = 1; i <= m; ++i) {
		L[i] = R[i - 1] + 1;
		R[i] = std::min(n, i * B);
		build(i);
	}
	while (Q--) {
		int op, x, y;
		std::cin >> op >> x >> y;
		if (op == 1) {
			a[x] = y;
			build((x - 1) / B + 1);
		} else {
			i64 cur = 0;
			while (1) {
				int lim = (cur + 1 > V) ? V : (int)(cur + 1);
				i64 sum = qry(x, y, lim);
				if (sum == cur) {
					std::cout << cur + 1 << '\n';
					break;
				}
				cur = sum;
			}
		}
	}
}
}  // namespace Qwarth

int main() {
	// freopen(".in", "r", stdin);
	// freopen(".out", "w", stdout);
	std::ios::sync_with_stdio(false);
	std::cin.tie(nullptr);
	int _T = 1;
	// std::cin >> _T;
	while (_T--) {
		Qwarth::main();
	}
	return 0;
}
```
::::

再次说明一下，这个做法虽然不能算是正解，但是也算是一种做题思路，提供给大家参考。

最后感谢洛谷管理员的耐心审核。
