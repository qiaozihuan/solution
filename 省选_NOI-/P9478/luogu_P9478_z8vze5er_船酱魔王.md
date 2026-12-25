# P9478 [NOI2023] 方格染色 题解

## 题意回顾

$ n $ 列 $ m $ 行的矩阵，初始全是空白的。$ q $ 次染色，每次染色可以染一条横线段的格子、一条竖线段的格子或一条斜率为 $ 1 $ 的斜线的格子。求染色后被染黑的格子数量。

$ 1 \le n,m \le 10^9 $，$ 1 \le q \le 10^5 $，斜线染色操作最多 $ 5 $ 次。

## 分析

我们先只考虑横线和竖线染色，显然不能暴力。

我们考虑有一条垂直于 $ x $ 轴的直线从 $ x=0 $ 的位置向 $ x $ 轴正方向行进，这条线在每时每刻黑格子总数显然就是答案。对于每次横线染色，我们的线显然会在横线起点时在一个位置上会被横线染色，在横线结束后的同一个位置上横线染色结束。因此我们只需要单点修改。

对于竖线染色，显然都会同时被直线扫描到。我们先把竖线上都染一遍，答案增加竖线长度，再减去重复染色的即竖线范围内已经染的，我们需要区间求和。

单点修改区间求和可以用树状数组和线段树解决，本题解的代码实现是树状数组。

注意处理横线染色间相交和竖线染色间相交的情况，横线相交可以维护一个普通数组考虑值染色总数是由一次变零次还是由零次变一次，竖线相交可以将所有事件排序后对于类型相同且范围相交的事件合并。

考虑斜线，看起来很难处理，但是注意题目条件：斜线染色最多 $ 5 $ 次。因此对于每次斜线染色都可以遍历一遍之前的所有染色，找到斜线和所有非斜线染色的交点，放进 ```set``` 去重即可。

斜线相交的处理方式类似于竖线相交。我们找交点使用直线找交点的方式，因此交点可能在线段外，因此要判断交点是否在线段上。

## AC 代码

```
#include <iostream>
#include <cstdio>
#include <algorithm>
#include <map>
#include <set>
using namespace std;
const int N = 1e5 + 5;
int qwq;
int n, m, q;

int yxj[3] = {1, 3, 2};
struct things {
	int tim;
	int pos1, pos2;//L, R
	int typ;//-1 - del, 1 - plus, 0 - query
} a[N * 2], b[6];
bool operator<(things p1, things p2) {
	if(p1.tim != p2.tim) {
		return p1.tim < p2.tim;
	}
	if(p1.typ == 0 && p2.typ == 0) {
		if(p1.pos1 != p2.pos1) {
			return p1.pos1 < p2.pos1;
		}
		return p1.pos2 < p2.pos2;
	}
	return yxj[p1.typ + 1] < yxj[p2.typ + 1];
}
things make(int t0, int p0, int p1, int t1) {
	things res;
	res.tim = t0;
	res.pos1 = p0;
	res.pos2 = p1;
	res.typ = t1;
	return res;
}
int ca = 0;
int cb = 0;
int tp[N * 2];
int ct = 0;
map<int, int> mp;

int c[N * 2];
int lowbit(int x) {
	return x & (-x);
}
void update(int x, int v) {
	for(int i = x; i <= ct; i += lowbit(i)) {
		c[i] += v;
	}
}
int query(int x) {
	int res = 0;
	for(int i = x; i >= 1; i -= lowbit(i)) {
		res += c[i];
	}
	return res;
}

int d[N * 2];

bool cmp(things x, things y) {
	if(x.tim != y.tim) {
		return x.tim < y.tim;
	} 
	if(x.pos1 != y.pos1) {
		return x.pos1 < y.pos1;
	}
	return x.pos2 < y.pos2;
}

struct Point {
	int x, y;
};
Point makep(int x0, int y6) {
	Point res;
	res.x = x0;
	res.y = y6;
	return res;
}
set<Point> se;
bool operator<(Point p1, Point p2) {
	if(p1.x != p2.x) {
		return p1.x < p2.x;
	}
	return p1.y < p2.y;
}

int t[N];
int x4[N];
int y4[N];
int x5[N];
int y5[N];

int main() {
	scanf("%d", &qwq);
	scanf("%d%d%d", &n, &m, &q);
	int op, x2, y2, x3, y3;
	long long ans = 0;
	for(int i = 1; i <= q; i++) {
		scanf("%d%d%d%d%d", &op, &x2, &y2, &x3, &y3);
		t[i] = op, x4[i] = x2, y4[i] = y2, x5[i] = x3, y5[i] = y3;
		if(op == 1) {
			a[++ca] = make(x2, y2, 0, 1);
			a[++ca] = make(x3 + 1, y2, 0, -1);
			tp[++ct] = y2;
		} else if(op == 2) {
			a[++ca] = make(x2, y2, y3, 0); 
			tp[++ct] = y2 - 1;
			tp[++ct] = y3;
		} else {
			b[++cb] = make(y2 - x2, x2, x3, 2);
		}
	}
	sort(tp + 1, tp + ct + 1);
	for(int i = 1; i <= ct; i++) {
		mp[tp[i]] = i;
	}
	sort(a + 1, a + ca + 1);
	int ca1 = ca;
	ca = 0;
	a[ca].typ = -114514;
	for(int i = 1; i <= ca1; i++) {
		if(a[i].typ == 0 && a[ca].typ == 0) {
			if(a[i].tim == a[ca].tim && a[i].pos1 <= a[ca].pos2) {
				a[ca].pos2 = max(a[ca].pos2, a[i].pos2);
				continue;
			}
		}
		ca++;
		a[ca] = a[i];
	}
	int lst = 0;
	for(int i = 1; i <= ca; i++) {
		ans += (long long)(a[i].tim - lst) * query(ct);
		lst = a[i].tim;
		if(a[i].typ != 0) {
			a[i].pos1 = mp[a[i].pos1];
			d[a[i].pos1] += a[i].typ;
			if(d[a[i].pos1] == 0 && a[i].typ == -1) {
				update(a[i].pos1, -1);
			}
			if(d[a[i].pos1] == 1 && a[i].typ == 1) {
				update(a[i].pos1, 1);
			}
		} else {
			ans += a[i].pos2 - a[i].pos1 + 1 - (query(mp[a[i].pos2]) - query(mp[a[i].pos1 - 1]));
		}
	}
	sort(b + 1, b + cb + 1, cmp);
	int cb1 = cb;
	cb = 0;
	b[0].tim = -1e9 - 5;
	for(int i = 1; i <= cb1; i++) {
		if(b[i].tim == b[cb].tim) {
			if(b[i].pos1 <= b[cb].pos2) {
				b[cb].pos2 = max(b[cb].pos2, b[i].pos2);
				continue;
			}
		}
		cb++;
		b[cb] = b[i];
	}
	for(int bi = 1; bi <= cb; bi++) {
		se.clear();
		for(int i = 1; i <= q; i++) {
			if(t[i] == 1) {
				if(y4[i] - x4[i] >= b[bi].tim && y5[i] - x5[i] <= b[bi].tim && b[bi].pos1 + b[bi].tim <= y4[i] && b[bi].pos2 + b[bi].tim >= y5[i]) {
					se.insert(makep(y4[i] - b[bi].tim, y4[i]));
				}
			} else if(t[i] == 2) {
				if(y4[i] - x4[i] <= b[bi].tim && y5[i] - x5[i] >= b[bi].tim && b[bi].pos1 <= x4[i] && b[bi].pos2 >= x5[i]) {
					se.insert(makep(x4[i], x4[i] + b[bi].tim));
				}
			}
		}
		ans += b[bi].pos2 - b[bi].pos1 + 1 - se.size();
	}
	printf("%lld\n", ans);
	return 0;
}
```

## 总结与评价

基础扫描线+容斥思想练习题，放在 NOI D1T1 较简单。
