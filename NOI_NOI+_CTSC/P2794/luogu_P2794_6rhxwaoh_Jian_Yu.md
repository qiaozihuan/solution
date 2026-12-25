我不会写 K-D Tree，所以有了这篇题解。

首先我们会发现：

$$
|a_i-a_j+b_j-b_i|+|a_i-a_j|=|(a_i-b_i)-(a_j-b_j)|+|a_i-a_j|
$$

因此把每个人当做平面上位于 $(a_i-b_i,a_i)$ 的点，题目就变成在平面上了动态插入点和查询距离一个点曼哈顿距离最小的点。

而我们将坐标系旋转 $45$ 度，曼哈顿距离就可以被转化为切比雪夫距离，不会的可以先去做做[这题](https://www.luogu.com.cn/problem/AT_code_festival_2017_quala_d)。

而距离点 $(x,y)$ 切比雪夫距离 $\le k$ 的点就是位于以 $(x-k,y-k)$ 与 $(x+k,y+k)$ 为顶点的矩形中的所有点。

因此我们可以二分套二维线段树来解决这道题，时间复杂度 $O(n\log^3n)$，~~略微卡常~~。

如果你卡不过去：

- 数据中的数都不大于 $5 \times 10^4$，但是题面中没有说（

- 可以尝试用一个 `set` 来维护 $x$ 在节点的对应区间上中的点所有 $y$ 值，这样可以避免树套树的巨大常数和动态开点的开销。

- 由于线段树上接近根部的点几乎每次都会被插入，而这些点几乎不会在查询的时候被用到，而且对点数多的 `set` 进行插入操作的常数很大，所以可以在遇到与根节点距离小于一定值的点时跳过关于他们的操作，直接往他们的儿子递归。

- 如果当前节点上没有数，直接返回。

- 坐标映射完之后一个维度上的值域会比另一个维度上的值域大，我们可以选择值域小的维度作为下标来维护。

- 在线段树上查询时如果一个点的两个儿子都需要递归查询，可以优先查询内部节点更多的儿子，这样有更大的概率直接返回（~~虽然感觉不是很有用的样子~~

- 大部分的询问答案都很小，所以我们可以在二分前判定几个比较小的值，如果已经判定失败了就直接把二分的右端点设为他们。（或者在对数轴上二分？

- 发现插入的次数相对于查询的次数比较少，所以可以把 `set` 换成 `vector` 来规避 `set` 的大常数，然后插入的时候就暴力插入。

加上以上的优化~~和一些神秘调参和一些运气加持~~，我们就以 $O(n\log^3n)$ 的优秀时间复杂度通过了这题！

记得点赞 QwQ

```
#include <algorithm>
#include <iostream>
#include <string.h>
#include <random>
#include <set>
using namespace std;
const int N = 5e4;

mt19937 rnd(random_device{}());

struct node {
	int l, r;
	vector<int> dots;
} tr[8*N];

#define self tr[rt]
#define ls (rt<<1)
#define rs (rt<<1|1)

void build(int l, int r, int rt=1) {
	self.l = l, self.r = r; int m = (l + r) >> 1;
	if(l < r) build(l, m, ls), build(m + 1, r, rs);
}

const int T = 8000;

void modify(int x, int y, int rt=1) {
	if(rt > T)
		self.dots.insert(lower_bound(self.dots.begin(), self.dots.end(), y), y);
	if(self.l < self.r) {
		if(x <= tr[ls].r) modify(x, y, ls);
		if(tr[rs].l <= x) modify(x, y, rs);
	}
}

int query(int x, int y, int l, int r, int rt=1) {
	if(self.l > y or x > self.r) return 0;
	if(rt > T && self.dots.empty()) return 0;
	if(rt > T && x <= self.l and self.r <= y) {
		auto p = lower_bound(self.dots.begin(), self.dots.end(), l);
		return p != self.dots.end() && *p <= r;
	}
	if(tr[ls].dots.size() > tr[rs].dots.size())
		return query(x, y, l, r, ls) | query(x, y, l, r, rs);
	else return query(x, y, l, r, rs) | query(x, y, l, r, ls);
}

int n, m;
int o, x, y;

inline int check(int x, int y, int p) {
	return query(x - p, x + p, y - p, y + p);
}

inline int get(int x, int y) {
	int l = -1, r = 8000;
	if(check(x, y, 10)) r = 10;
	else if(check(x, y, 100)) r = 100;
	else if(check(x, y, 500)) r = 500;
	while(r - l > 1) {
		int mid = (l + r) >> 1;
		if(check(x, y, mid))
			r = mid;
		else l = mid;
	}
	return r;
}

int main() {
	ios::sync_with_stdio(0), cin.tie(0), cout.tie(0);
	build(-N, N), cin >> n >> m;
	for(int i = 1; i <= n; ++i)
		cin >> x >> y, modify(y, 2 * x - y);
	for(; m--; ) {
		cin >> o >> x >> y;
		if(o == 1) modify(y, 2 * x - y);
		else cout << get(y, 2 * x - y) << "\n";
	}
}
```
