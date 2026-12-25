## 题意简述

有一个长度为 $n$ 的数列 $a$，你需要把它分成若干组，使得每组都只有**一个或两个元素**。

每个组的权值定义为该组所有元素之和，请求出**最大组权值**与**最小组权值**的**差值**。

有多测，$1 \leq n \leq 10^5$，$-10^9 \leq a_i \leq 10^9$，$\sum n \leq 10^6$。

## 题解

这题可以采用**广义矩阵快速幂**（本质上是“动态”DP）做，但有另一种更简单的方法。

如果暴力对每一个元素进行分组，时间复杂度显然是过不了的，所以考虑优化。


------------


由于要求出最大和最小组权值的差值，然而在遍历数组的过程中这两个值都会不断变化，所以我们考虑**固定最小值**，并求出**最大值的最小值**使得差值最小。

如何固定最小值？**枚举**即可。把每个元素单独一组和两个元素一组的权值都求出来，再枚举这些权值。

容易发现只有 $O(n)$ 个权值，准确地说是有 $2 \times n - 1$ 个。


------------


然后我们对这些权值进行**排序**。

显然，我们固定了最小值，接下来的分组产生的组权值**就不能比目前最小值小**。所以对权值排序，保证权值的有序性，使得后续分组的权值都不小于当前固定的最小值。


------------


问题就转化为了：知道最小值，如何求出后续分组**最小的最大组权值**？（即如何分组使得最大值最小？）

考虑从**区间**扩展到**全局数列**，发现最大组权值可以通过两个小区间合并出大区间的答案。具有“归并”的性质，所以尝试用**线段树**处理。

- 由于肯定要求出整个区间的答案，所以用 `all` 来记录它。
- 由于两个区间需要合并，而合并有一种**特殊情况**：两个区间相邻的端点合并为一组，所以我们需要记录如下信息：
    - 除了右端点的区间答案 `ls`（`left`）、除了左端点的区间答案 `rs`（`right`），除去左右端点的答案 `md`（由于重名缩写 `mid`）。
    - 这四个值显然都可以通过两个子区间求出。
- 这四个值的转移方式都一样，对以下两个值取min：
    - 合并相邻端点为一个组，两个较短子区间和新的一组（端点）拼在一起。
    - 不创建新的组，直接两个区间拼在一起

```cpp
void pushup(int u) {
	int mid = tr[u].l + tr[u].r >> 1;   //mid 为左子区间的右端点，mid + 1 为右子区间的左端点
	long long val = a[mid + n]; //这两个端点的权值和
	
	tr[u].ls = min(max({val, tr[u << 1].ls, tr[u << 1 | 1].md}), max(tr[u << 1].all, tr[u << 1 | 1].ls));
	tr[u].rs = min(max({val, tr[u << 1].md, tr[u << 1 | 1].rs}), max(tr[u << 1].rs, tr[u << 1 | 1].all));
	tr[u].md = min(max({val, tr[u << 1].md, tr[u << 1 | 1].md}), max(tr[u << 1].rs, tr[u << 1 | 1].ls));
	tr[u].all = min(max({val, tr[u << 1].ls, tr[u << 1 | 1].rs}), max(tr[u << 1].all, tr[u << 1 | 1].all));
}
```

那么就可以直接遍历排序后的权值，分别以每个数作为**当前最小值**。

后续分组最大权值即为 `tr[1].all`，也就是整个区间的 `all` 最大值。

由于建树的时候把所有权值都插入到线段树中，所以每次计算完一个最小值，就要把它从线段树中删除。

### 注意事项

1. 不开 `long long` 见祖宗。
2. 正无穷如果取 `0x3f3f3f3f` 太小。

## 代码

```cpp
#include <bits/stdc++.h>
using namespace std;
const int N = 1e6 + 15;
long long INF = 1e15;
int n;
long long a[N << 1];

struct Tree {
	int l, r;
	long long ls, rs, md, all;	//无右端点、无左端点、无左右端点、有左右端点	的最大权值
} tr[N << 2];

void pushup(int u) {
	int mid = tr[u].l + tr[u].r >> 1;
	long long val = a[mid + n];
	tr[u].ls = min(max({val, tr[u << 1].ls, tr[u << 1 | 1].md}), max(tr[u << 1].all, tr[u << 1 | 1].ls));
	tr[u].rs = min(max({val, tr[u << 1].md, tr[u << 1 | 1].rs}), max(tr[u << 1].rs, tr[u << 1 | 1].all));
	tr[u].md = min(max({val, tr[u << 1].md, tr[u << 1 | 1].md}), max(tr[u << 1].rs, tr[u << 1 | 1].ls));
	tr[u].all = min(max({val, tr[u << 1].ls, tr[u << 1 | 1].rs}), max(tr[u << 1].all, tr[u << 1 | 1].all));
}

void update(int u) {
	tr[u].ls = tr[u].rs = -INF;
	tr[u].md = INF;
	tr[u].all = a[tr[u].l];
}

void build(int u, int l, int r) {
	tr[u].l = l, tr[u].r = r;
	if (l == r) {
		update(u);
		return;
	}
	int mid = l + r >> 1;
	build(u << 1, l, mid);
	build(u << 1 | 1, mid + 1, r);
	pushup(u);
}

void change(int u, int x) {
	if (tr[u].l == tr[u].r) {
		update(u);
		return;
	}
	int mid = tr[u].l + tr[u].r >> 1;
	if (x <= mid) change(u << 1, x);
	else change(u << 1 | 1, x);
	pushup(u);
}

long long b[N << 1], m = 0, ans;

bool cmp(int x, int y) {
	return a[x] < a[y];
}

int main() {
	long long T; scanf("%lld", &T);
	while (T--) {
		scanf("%lld", &n); m = n;
		for (register int i = 1; i <= n; i++) scanf("%lld", &a[i]);
		for (register int i = 1; i < n; i++) a[++m] = a[i] + a[i + 1];
		for (register int i = 1; i <= m; i++) b[i] = i; a[m + 1] = INF;
		sort(b + 1, b + 1 + m, cmp);
		build(1, 1, n);
		ans = INF;
		for (register int i = 1; i <= m; i++) {
			if (tr[1].all == INF) break;
			ans = min(ans, tr[1].all - a[b[i]]);
			a[b[i]] = INF;
			change(1, (b[i] > n) ? (b[i] - n) : b[i]);
		}
		printf("%lld\n", ans);
	}
	return 0;
}
```
