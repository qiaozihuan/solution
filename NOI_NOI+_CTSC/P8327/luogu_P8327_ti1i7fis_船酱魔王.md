# P8327 [COCI2021-2022#5] Radio 题解

## 题意回顾

维护一个集合 $ S $，支持两种操作：

* 向 $ S $ 插入或删除一个数 $ x $。

* 给定 $ l,r $，查询是否存在 $ x \ne y $，使得 $ x,y \in [l,r] $，$ x,y \in S $ 且 $ \gcd(x,y) \ne 1 $。

集合中所有数不超过 $ 10^6 $，操作次数不超过 $ 2 \times 10^5 $。

## 分析

互质问题线段树不好维护，因为值域不大我们转化成判断质因子是否相同的问题，则考虑把质因子分解出来后依次塞到一个大序列里，这样我们的数据结构只需要支持单点启用或禁用，区间判断启用点是否存在数值相同两种操作。

考虑一个套路，维护每个启用点的下一个等值启用点的位置，再查询区间最小值即可知道是否有区间内出现区间内其他元素的下一个等值启用点，就是存在相同的数的充要条件。

而下一个等值点的操作可以用 `set` 的 `lower_bound` 查找功能实现，注意不仅要维护被修改数的下一个等值点，还要更新上一个等值点的下一个点。

有点卡常，注意用筛法求出质因子。注意不要把值域 $ n $ 和因子序列长度 $ m $ 搞混，$ m $ 大概在 $ 1.4 \times 10^7 $ 量级。

## AC 代码

```cpp
#include <iostream>
#include <cstdio>
#include <algorithm>
#include <vector>
#include <set>
#define iter set<int>::iterator
using namespace std;
const int N = 1e6 + 5;
const int M = 14000005;
int n, q;
int m = 1.4e7;
vector<int> g[N];
set<int> pos[N];
int sgn[N];
int sta[N];
int d[M * 4];
int st[N];
void update(int x, int v, int s, int t, int p) {
	if(s == t) {
		d[p] = v;
		return;
	}
	int mid = (s + t) >> 1;
	if(x <= mid) update(x, v, s, mid, p * 2);
	else update(x, v, mid + 1, t, p * 2 + 1);
	d[p] = min(d[p * 2], d[p * 2 + 1]);
}
int query(int l, int r, int s, int t, int p) {
	if(l <= s && t <= r) return d[p];
	int mid = (s + t) >> 1;
	int mi = m;
	if(l <= mid) mi = min(mi, query(l, r, s, mid, p * 2));
	if(mid < r) mi = min(mi, query(l, r, mid + 1, t, p * 2 + 1));
	return mi;
}
void open(int x, int v) {
	iter it = pos[v].lower_bound(x);
	if(it != pos[v].end()) update(x, *it, 1, m, 1);
	if(it != pos[v].begin()) {
		it--;
		update(*it, x, 1, m, 1);
	}
	pos[v].insert(x);
}
void close(int x, int v) {
	pos[v].erase(x);
	iter it = pos[v].lower_bound(x);
	int tmp = m;
	if(it != pos[v].end()) tmp = *it;
	if(it != pos[v].begin()) {
		it--;
		update(*it, tmp, 1, m, 1);
	}
	update(x, m, 1, m, 1);
}
int main() {
	scanf("%d%d", &n, &q);
	char op;
	int l, r, x;
	for(int i = 1; i <= m * 4; i++) d[i] = m + 1;
	for(int j = 2; j <= n; j++) {
		if(sgn[j]) continue;
		for(int i = j; i <= n; i += j) {
			sgn[i] = 1;
			g[i].push_back(j);
		}
	}
	for(int i = 1; i <= n; i++) {
		st[i] = st[i - 1] + g[i].size();
	}
	for(int i = n; i >= 1; i--) {
		st[i + 1] = st[i] + 1;
	}
	st[1] = 1;
	for(int i = 1; i <= q; i++) {
		scanf(" %c", &op);
		if(op == 'S') {
			scanf("%d", &x);
			if(sta[x] == 1) {
				sta[x] = 0;
				for(int j = 0; j < g[x].size(); j++) {
					close(st[x] + j, g[x][j]);
				}
			} else {
				sta[x] = 1;
				for(int j = 0; j < g[x].size(); j++) {
					open(st[x] + j, g[x][j]);
				}
			}
		} else {
			scanf("%d%d", &l, &r);
			int ans = query(st[l], st[r + 1] - 1, 1, m, 1);
			if(ans <= st[r + 1] - 1) printf("DA\n");
			else printf("NE\n");
		}
	}
	return 0;
}
```
