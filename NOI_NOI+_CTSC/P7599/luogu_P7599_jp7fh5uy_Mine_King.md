## Problem

[APIO2021 雨林跳跃](https://www.luogu.com.cn/problem/P7599)

**题目大意：**

有一个长度为 $n$ 的序列 $h$，每次可以从一个位置跳到它左边或右边第一个大于它的位置。$q$ 次询问，每次询问 $A, B, C, D (A \le B < C \le D)$，要求在 $[A, B]$ 中找一个点 $s$，在 $[C, D]$ 中找一个点 $e$，从 $s$ 跳到 $e$，使得跳跃次数最少，输出次数或报告无解。

## Solution

提供一种笛卡尔树的做法。

先建出笛卡尔树，观察发现一段区间在笛卡尔树上一定存在一个最高点，使得这个区间都在该最高点的子树内。因此 check 是否有解就是找到 $[C, D]$ 的最大值，然后看 $B$ 是否在子树内。

我们取出子树内 $[A, B]$ 区间内的点，称之为起始点，称 $[C, D]$ 中的点为目标点，大胆猜想最优解一定是起始点中的最高点跳到目标点最高点所在的连通块中。

考虑证明这个，如果是某个起始点（记为 $s'$）跳到不在目标点最高点连通块的点（记为 $e'$），说明 $[B + 1, C - 1]$ 中所有数都小于 $s'$，此时一定可以从起始点的最高点一步跳到目标点最高点所在的连通块中，矛盾。

然后剩下来的就是暴力在树上跳了，先跳祖先，再跳父亲，用倍增维护，本质与其他题解相同，这里不再赘述。

## Code

```cpp
// 長い夜の終わりを信じながら
// Think twice, code once.
#include "jumps.h"
#include <vector>
#include <cstdio>
#include <string>
#include <cstring>
#include <iostream>
#include <algorithm>
#define eputchar(c) putc(c, stderr)
#define eprintf(...) fprintf(stderr, __VA_ARGS__)
#define eputs(str) fputs(str, stderr), putc('\n', stderr)
using namespace std;

int l[200005], r[200005], lg[200005], mx[200005][18], f[200005][18], g[200005][18];

int query(int l, int r) {
	int k = lg[r - l + 1];
	return max(mx[l][k], mx[r - (1 << k) + 1][k]);
}
int getmx(int l, int r) {
	int val = query(l, r);
	int le = l, ri = r;
	while (le < ri) {
		int mid = (le + ri) / 2;
		if (query(l, mid) == val) ri = mid;
		else le = mid + 1;
	}
	return ri;
}

void init(int n, vector<int> h) {
	reverse(h.begin(), h.end());
	h.push_back(0);
	reverse(h.begin(), h.end());
	lg[0] = -1;
	for (int i = 1; i <= n; i++) lg[i] = lg[i >> 1] + 1;
	for (int i = 1; i <= n; i++) mx[i][0] = h[i];
	for (int i = 1; i < 18; i++)
		for (int j = 1; j + (1 << i) - 1 <= n; j++)
			mx[j][i] = max(mx[j][i - 1], mx[j + (1 << (i - 1))][i - 1]);
	vector<int> stk;
	for (int i = 1; i <= n; i++) {
		while (!stk.empty() && h[stk.back()] < h[i]) stk.pop_back();
		if (!stk.empty()) l[i] = stk.back();
		stk.push_back(i);
	}
	vector<int>().swap(stk);
	for (int i = n; i >= 1; i--) {
		while (!stk.empty() && h[stk.back()] < h[i]) stk.pop_back();
		if (!stk.empty()) r[i] = stk.back();
		stk.push_back(i);
	}
	for (int i = 1; i <= n; i++) {
		if (h[l[i]] >= h[r[i]]) f[i][0] = l[i];
		else f[i][0] = r[i];
		g[i][0] = r[i];
		// eprintf("%d\n", f[i][0]);
	}
	for (int i = 1; i < 18; i++)
		for (int j = 1; j <= n; j++)
			f[j][i] = f[f[j][i - 1]][i - 1], g[j][i] = g[g[j][i - 1]][i - 1];
	return ;
}

int minimum_jumps(int sl, int sr, int el, int er) {
	sl++, sr++, el++, er++;
	int rt = getmx(el, er);
	if (sr <= l[rt]) return -1;
	int st = getmx(max(sl, l[rt] + 1), sr);
	// eprintf("%d %d %d\n", rt, l[rt], r[rt]);
	// eprintf("%d\n", query(sr + 1, el - 1));
	int ans = 0, limit = query(sr, el - 1);
	for (int i = 17; i >= 0; i--)
		if (f[st][i] && mx[f[st][i]][0] <= limit) {
			st = f[st][i];
			ans += 1 << i;
		}
	if (g[st][0] < el && f[st][0] && mx[f[st][0]][0] <= mx[rt][0]) st = f[st][0], ans++;
	// eprintf("%d %d\n", st, ans);
	if (el <= st && st <= er) return ans;
	for (int i = 17; i >= 0; i--)
		if (l[rt] < g[st][i] && g[st][i] < el) {
			st = g[st][i];
			ans += 1 << i;
		}
	return ans + 1;
}

```
