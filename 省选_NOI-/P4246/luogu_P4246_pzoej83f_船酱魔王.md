# P4246 [SHOI2008] 堵塞的交通 题解

## 题意回顾

$ 2 \times n $ 网格，$ 3n-2 $ 条网格边，请你模拟两种操作：

* 将一条网格边改变可用状态。

* 询问两个格点是否可达。

注意初始时所有边不可用。

$ 1 \le n \le 10^5 $，操作次数不超过 $ 10^5 $。

## 分析

动态图连通性问题不好做，考虑观察图的性质是一个比较细长的结构，考虑使用维护序列的数据结构。

线段树维护一个区间所有格子的部分点可达状态，不难想到维护四个角之间是否相互可达，因为单点修改所以只需要快速合并相邻区间即可。

因为如果由一个区间到达另一个区间必然经过两个区间交点，而区间内部可达性已经维护，所以可以对两个小区间涉及到的 $ 6 $ 个点（有 $ 2 $ 个是区间交点）用并查集跑出大区间的可达性。

注意修改时如果是竖线需要修改相邻两个格子，横线只需要修改一个格子。

对于合并时的初值，应该设置为左上右上连通，左下右下连通。

## AC 代码

```cpp
#include <iostream>
#include <cstdio>
#include <algorithm>
using namespace std;
const int N = 1e5 + 5;
int n;
struct node {
	int f[4][4];
	void out() {
		for(int i = 0; i < 4; i++) {
			for(int j = i + 1; j < 4; j++) {
				if(f[i][j] == 0) continue;
				cout << (char)('A' + i) << (char)('A' + j) << " ";
			}
		}
		cout << endl;
	}
} d[N * 4], zero, col;
int fa[18];
/*
0 2
1 3
*/
int gf(int x) {
	if(fa[x] == x) return x;
	return fa[x] = gf(fa[x]);
}
inline void merge(int x, int y) {
	x = gf(x), y = gf(y);
	if(x != y) fa[x] = y;
}
int id[N];
void colt(int s, int t, int p) {
	if(s == t) {
		id[s] = p;
		return;
	}
	int mid = (s + t) >> 1;
	colt(s, mid, p * 2);
	colt(mid + 1, t, p * 2 + 1);
}
node operator+(node p1, node p2) {
	int tmp[4] = {0, 1, 4, 5};
	for(int i = 0; i < 6; i++) fa[i] = i;
	for(int i = 0; i < 4; i++) {
		for(int j = i + 1; j < 4; j++) {
			if(p1.f[i][j] == 0) continue;
			merge(i, j);
		}
	}
	for(int i = 0; i < 4; i++) {
		for(int j = i + 1; j < 4; j++) {
			if(p2.f[i][j] == 0) continue;
			merge(i + 2, j + 2);
		}
	}
	for(int i = 0; i < 4; i++) {
		for(int j = 0; j < 4; j++) {
			if(gf(tmp[i]) != gf(tmp[j])) p1.f[i][j] = 0;
			else p1.f[i][j] = 1;
		}
	}
	return p1;
}
void update(int x, int s, int t, int p) {
	if(x == 0) return;
	if(s == t) {
		return;
	}
	int mid = (s + t) >> 1;
	if(x <= mid) update(x, s, mid, p * 2);
	else update(x, mid + 1, t, p * 2 + 1);
	d[p] = d[p * 2] + d[p * 2 + 1];
}
node query(int l, int r, int s, int t, int p) {
	if(l > r) return col;
	if(l <= s && t <= r) return d[p];
	int mid = (s + t) >> 1;
	node ans = col;
	if(l <= mid) ans = ans + query(l, r, s, mid, p * 2);
	if(mid < r) ans = ans + query(l, r, mid + 1, t, p * 2 + 1);
	d[p] = d[p * 2] + d[p * 2 + 1];
	return ans;
}
int main() {
	col.f[0][2] = col.f[1][3] = 1;
	scanf("%d", &n);
	string op;
	int x2, y2, x3, y3;
	colt(1, n, 1);
	int ix = 0;
	while(true) {
		cin >> op;
		if(op == "Exit") break;
		scanf("%d%d%d%d", &x2, &y2, &x3, &y3);
		if(op == "Close" || op == "Open") {
			int tp = (op == "Close") ? 0 : 1;
			if(y2 == y3) {
				d[id[y2 - 1]].f[2][3] = tp;
				d[id[y2]].f[0][1] = tp;
				update(y2, 1, n, 1);
				update(y2 - 1, 1, n, 1);
			} else if(x2 == x3) {
				int ii = min(y2, y3);
				if(x2 == 1) d[id[ii]].f[0][2] = tp;
				else d[id[ii]].f[1][3] = tp;
				update(ii, 1, n, 1);
			}
		} else if(op == "Ask") {
			if(y2 > y3) swap(x2, x3), swap(y2, y3);
			node t1 = query(1, y2 - 1, 1, n, 1);
			node t2 = query(y2, y3 - 1, 1, n, 1);
			node t3 = query(y3, n, 1, n, 1);
			for(int i = 0; i < 8; i++) fa[i] = i;
			for(int i = 0; i < 4; i++) {
				for(int j = 0; j < 4; j++) {
					if(t1.f[i][j]) merge(i, j);
					if(t2.f[i][j]) merge(i + 2, j + 2);
					if(t3.f[i][j]) merge(i + 4, j + 4);
				}
			}
			int p1 = (x2 == 1) ? 2 : 3;
			int p2 = (x3 == 1) ? 4 : 5;
			if(gf(p1) == gf(p2)) printf("Y\n");
			else printf("N\n");
		} else {
			printf("dthkxy AK IOI\n");
		}
	}
	return 0;
}

```
