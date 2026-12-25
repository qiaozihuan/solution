题意简述：

> 在平面上选取一个点，要求所有与它曼哈顿距离 $\leq k$ 的点的点权和最大。输出这个最大点权和。

其实这道题并不困难，只是需要用到一个关键技巧：**曼哈顿距离转切比雪夫距离**。

也就是把形如 $|x_1-x_2|+|y_1-y_2|\leq k$ 的关系转化为 $|x_1-x_2|\leq k_2, |y_1-y_2|\leq k_2$ 的一个小 Trick。直接做这个变换：$x\leftarrow x+y, y\leftarrow x-y, k_2\leftarrow 2k$ 即可。

简单的手玩一下这个变换就知道是对的。或者其实还有一种直接把坐标系旋转 $45$ 度的做法，但是由于要处理根号并不方便。

到现在，我们把问题转化为了：

> 在平面上选取一个点，要求所有与它切比雪夫距离 $\leq 2k$ 的点的点权和最大。输出这个最大点权和。

那么就很好做了。可以仿照[窗口的星星](https://www.luogu.com.cn/problem/P1502)。（不是，就加一个这个技巧就可以蓝升紫？）

具体做法讲一下吧。就是将问题对偶，把每一个点看做权为 $x$，宽高都是 $2k$ 的矩形，求覆盖单点的矩形权值和的最大值。然后发现就是扫描线板子了。代码如下，应该不难理解：

```cpp
#include <bits/stdc++.h>
#define rc(x) (x << 1 | 1)
#define lc(x) (x << 1)
#define int long long 
#define endl '\n'
using namespace std;

const int N = 1e5 + 5;
int n, k, ty[N << 2], cy, ans = 0;
struct Line { int y_1, y_2, x, v; } l[N << 1];
bool cmp(Line a, Line b) {
	if(a.x != b.x) return a.x < b.x;
	return a.v < b.v;
}

struct SegmentTree {
	struct Node { int mx, tag; } t[N << 3];
	void pushup(int l, int r, int x) {
		if(l == r) t[x].mx = t[x].tag;
		else t[x].mx = max(t[lc(x)].mx, t[rc(x)].mx) + t[x].tag;
	}
	void update(int l, int r, int x, int ul, int ur, int v) {
		if(ul <= l && r <= ur) {
			t[x].tag += v;
			pushup(l, r, x);
			return;
		}
		if(l > ur || ul > r) return;
		update(l, l + r >> 1, lc(x), ul, ur, v);
		update((l + r >> 1) + 1, r, rc(x), ul, ur, v);
		pushup(l, r, x);
	}
} T;

void lsh() {
	for(int i = 1; i <= (n << 1); i ++ ) {
		ty[(i << 1) - 1] = l[i].y_1;
		ty[i << 1] = l[i].y_2;
	}
	sort(ty + 1, ty + (n << 2) + 1);
	cy = unique(ty + 1, ty + (n << 2) + 1) - ty - 1;
	for(int i = 1; i <= (n << 1); i ++ ) {
		l[i].y_1 = lower_bound(ty + 1, ty + cy + 1, l[i].y_1) - ty;
		l[i].y_2 = lower_bound(ty + 1, ty + cy + 1, l[i].y_2) - ty; 
	}
}

void scan() {
	for(int i = 1; i <= (n << 1); i ++ ) {
		T.update(1, cy, 1, l[i].y_1, l[i].y_2, l[i].v);
		ans = max(ans, T.t[1].mx);
	}
}

signed main() {
	ios :: sync_with_stdio(0);
	cin.tie(0), cout.tie(0);
	cin >> n >> k;
	for(int i = 1; i <= n; i ++ ) {
		int g, x, y; cin >> g >> x >> y;
		int x_1 = x + y, y_1 = x - y, x_2 = x_1 + 2 * k + 1, y_2 = y_1 + 2 * k + 1;
		l[(i << 1) - 1] = Line{y_1, y_2, x_1, g};
		l[i << 1] = Line{y_1, y_2, x_2, -g};
	}
	lsh();
	sort(l + 1, l + (n << 1) + 1, cmp);
	scan();
	cout << ans << endl;
	return 0; 
}
```

注意一下细节：

- 我的扫描线维护的是闭区间，而这道题的矩形没有边框所以是开区间，因此要将矩形的大小加一。
- 对于一些 $x$ 相等的线，排序的时候要把负权放在前面，因为这一个 $x$ 坐标是被同时减去和加上的，所以在扫描线的时候要先减后加，否则可能会把答案算大。
