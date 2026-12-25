## Solution P6122 [NEERC2016] Mole Tunnels
### 写在前面
有的题解没有具体说明模拟费用流更新流量的具体过程，而是直接上结论，这篇题解会较详细的解释这一过程。

同时推荐一题 [k-Maximum Subsequence Sum](https://www.luogu.com.cn/problem/CF280D)，这题的思维难度较低，对本题也有启发作用。

### 具体过程
题目要求最小的距离，首先可以想到的做法是[费用流](https://oi-wiki.org/graph/flow/min-cost/)的做法：
* 树上的每条边都连接双向边，容量为 $\infty$，费用为 $1$。
* 源点向所有鼹鼠连边，所有有食物的点向汇点连边。

如此跑费用流，但是会超时。


------------

我们采用模拟费用流的方式优化。每加入一个点（增广），都需要找到一条树上的路径 $p\to x\to y$，$x$ 是 $p$ 和 $y$ 的 lca，$y$ 是一个有食物的点。

对于每条边，我们维护这些信息：
* $xtof1_i$ 表示点 $i$ 到 $fa_i$ 的正边流量，费用为 $1$。
* $xtof2_i$ 表示点 $i$ 到 $fa_i$ 的反边流量，费用为 $-1$。
* $ftox1_i$ 表示点 $fa_i$ 到 $i$ 的正边流量，费用为 $1$。
* $ftox2_i$ 表示点 $fa_i$ 到 $i$ 的反边流量，费用为 $-1$。

当我们从 $i$ 走向 $fa_i$ 时：
* 若 $ftox2_i>0$，我们走这条反边，只需付出 $-1$ 的费用。
* 否则走 $xtof1_i$ 这条正边，付出 $1$ 的费用。

当我们从 $fa_i$ 走向 $i$ 时：
* 若 $xtof2_i>0$，我们走这条反边，只需付出 $-1$ 的费用。
* 否则走 $ftofx_i$ 这条正边，付出 $1$ 的费用。


------------

具体而言，我们在树上维护 $dmin_x$ 和 $pmin_x$，分别表示以 $x$ 为子树中的最小距离和这个点（即上文的 $x\to y$），这可以用树型 dp 解决。

那么分为以下几步：
1. 先不断做 $p\leftarrow fa_p$，找到祖先 $x$。
2. 减少 $c_x$。
3. 将 $p\to x$ 和 $x\to y$ 的路径流量更新。
4. 记得将 $x\to root$ 的路径也要更新。

可以发现这是一棵完全二叉树，不断跳父亲的时间复杂度为 $O(\log n)$，那么总的时间复杂度为 $O(n\log n)$，可以通过本题

### 完整代码
```cpp
#include <bits/stdc++.h>
#define fa(x) (x / 2)
#define lc(x) (x * 2)
#define rc(x) (x * 2 + 1)
using namespace std;

const int INF = 0x3f3f3f3f, N = 300005;

int n, m;
int c[N];

int xtof1[N]; // x->fa flow cost  1
int xtof2[N]; // x<-fa flow cost -1
int ftox1[N]; // fa->x flow cost  1
int ftox2[N]; // fa<-x flow cost -1

int dmin[N], pmin[N], flg[N];

inline void pushup(int x) {
	dmin[x] = c[x] > 0 ? 0 : INF;
	pmin[x] = c[x] > 0 ? x : -1;
	flg[x] = x;
	int d;
	if (lc(x) <= n) {
		if (xtof2[lc(x)] > 0) d = -1;
		else d = 1;
		if (dmin[lc(x)] + d <= dmin[x]) {
			dmin[x] = dmin[lc(x)] + d;
			pmin[x] = pmin[lc(x)];
			flg[x] = lc(x);
		}
	}
	if (rc(x) <= n) {
		if (xtof2[rc(x)] > 0) d = -1;
		else d = 1;
		if (dmin[rc(x)] + d <= dmin[x]) {
			dmin[x] = dmin[rc(x)] + d;
			pmin[x] = pmin[rc(x)];
			flg[x] = rc(x);
		}
	}
}

inline void build(int x) {
	if (lc(x) <= n) {
		build(lc(x));
	}
	if (rc(x) <= n) {
		build(rc(x));
	}
	
	pushup(x);
	
//	printf("%d: d-%d p-%d\n", x, dmin[x], pmin[x]);
}

int minv, minp;

inline void find(int x, int d) {
	if (d + dmin[x] < minv) {
		minv = d + dmin[x];
		minp = x;
	}
	if (fa(x)) {
		if (ftox2[x] > 0) d--;
		else d++;
		find(fa(x), d);
	}
}

inline void moveup(int x, int t) {
//	printf("up: %d\n", x);
	if (x == t) return;
	if (ftox2[x] > 0) {
		ftox2[x]--;
		ftox1[x]++;
	} else {
		xtof1[x]--;
		xtof2[x]++;
	}
	pushup(x);
	pushup(fa(x));
	moveup(fa(x), t);
}

inline void movedown(int x, int t) {
//	printf("down: %d %d\n", x, flg[x]);
	if (x == t) {
		c[t]--;
//		printf("c[%d] = %d\n", t, c[t]);
		pushup(x);
		return;
	}
	if (flg[x] == lc(x)) {
		if (xtof2[lc(x)] > 0) {
			xtof2[lc(x)]--;
			xtof1[lc(x)]++;
		} else {
			ftox1[lc(x)]--;
			ftox2[lc(x)]++;
		}
		movedown(lc(x), t);
		pushup(lc(x));
	} else {
		if (xtof2[rc(x)] > 0) {
			xtof2[rc(x)]--;
			xtof1[rc(x)]++;
		} else {
			ftox1[rc(x)]--;
			ftox2[rc(x)]++;
		}
		movedown(rc(x), t);
		pushup(rc(x));
	}
	pushup(x);
}

inline void movetop(int x) {
//	printf("top: %d\n", x);
	pushup(x);
	if (x <= 1) return;
	pushup(fa(x));
	movetop(fa(x));
}

int main() {
	scanf("%d %d", &n, &m);
	for (int i = 1; i <= n; i++) {
		scanf("%d", &c[i]);
		xtof1[i] = 1;
		xtof2[i] = 0;
		ftox1[i] = 1;
		ftox2[i] = 0;
	}
	build(1);
	int p, sum = 0;
	for (int i = 1; i <= m; i++) {
//		build(1);
		scanf("%d", &p);
		minv = INF, minp = -1;
		find(p, 0);
		sum += minv;
		int lca = minp;
		int t = pmin[lca];
//		printf("%d->%d->%d\n", p, lca, t);
		moveup(p, lca);
		movetop(lca);
		movedown(lca, t);
		movetop(lca);
		printf("%d ", sum);
	}
	return 0;
}
```
