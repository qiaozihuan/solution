原来模板题过了四个月还没封啊，~~那不写就是对模板题的不尊重。~~

### 前置芝士

- [如何求二维凸包](https://www.luogu.com.cn/problem/P2742)。
- ~~向量、叉积~~ 呸，你都会二维凸包了，怎么不会这玩意儿。
- 凸包直径：直径最小的圆，使其能包住整个凸包，该圆的直径即凸包直径。

### 题意

求 $n$ 个点的平面最远点对，输出这两个点的下标。$n\le 5\times 10^5$。

### 思路

结论：一定有一组最远点对**在凸包上**。

也就是**最远点对距离等于凸包直径**。

:::info[草率的证明]
如果选了两个点里有一个点在凸包内部，那么作一条延长线交于凸包上，这条线一定会更长。

所以最远点对距离小于等于凸包直径。

关于凸包直径一定是凸包上两点所组成的线段，读者不妨拿出神来之笔，在图上随意地画两条不共线、不相交的线段。可以发现，这两条线段上各取一点，当这两点是线段端点时一定能使两点距离最小。

所以凸包直径就是凸包上最远点对距离。从上面可以看出选一个凸包内的点一定不优，故**最远点对距离等于凸包直径**。

:::

所以 [P1452](https://www.luogu.com.cn/problem/P1452) 和这题可以说几乎一模一样。

直接枚举凸包上的点还是 $O(n^2)$，~~一个更优秀的暴力。~~
  
但根据斜率优化（虽然我并没有学会，太菜了）的经验，这时按逆时针顺序枚举凸包上的每一条**边**，设离这条边垂直距离最远的凸包上的点为 $p$，那么 **$p$ 也会逆时针转动**。

这个画画图就可以理解了，~~其实是因为我语文功底太烂不会用文字表述我的证明。~~

然后把 $p$ 和这条边的两个端点试一下是不是答案。

关于为什么除 $p$ 以外的点不需要更新，因为我们要求的是凸包的直径，可以理解为有一对平行线里边夹着凸包，凸包转一圈后平行线之间的距离的最大值。我们知道只有两点距离可能是凸包直径，那就是离这条边最远的点可能会更新答案。

关于这个 $p$ 整一个双指针即可。求这个 $p$ 时可以看这个点和下一个点与那条边的距离，如果更远就接着跳下去。与边的距离可以理解为是 $p$ 与那条边组成的三角形的高，显然三角形面积更大高越大。面积可以叉积求。

时间复杂度 $O(n \log n)$，瓶颈在于排序。

:::success[Code]
```cpp
#include <bits/stdc++.h>
using namespace std;
typedef long long ll;
typedef pair <ll, ll> pdd;

const int N = 5e5 + 10; 

struct Info {
	pdd x;	// 坐标 
	int pos;	// 下标 
	bool operator < (const Info &A) const {
		return x < A.x;
	}
} p[N], q[N];

int n;
pdd h[N];	// 凸包点坐标 
int st[N], top = 0;		// 求凸包的栈 
bool used[N];	// 在不在凸包上

ll det(pdd x, pdd y) {	//	叉积 
	return x.first * y.second - x.second * y.first;
}
ll calc(pdd x, pdd y, pdd z) {	// 点 x, y, z 的三角形面积 * 2 
	pdd a = {y.first - x.first, y.second - x.second};
	pdd b = {z.first - x.first, z.second - x.second};
	return det(a, b);
}
ll dist(pdd x, pdd y) {		// d^2
	return (x.first - y.first) * (x.first - y.first) + (x.second - y.second) * (x.second - y.second);
}

pair <int, int> solve() {
	assert(n > 1);
	for (int i = 1 ; i <= n ; i++) q[i] = p[i];
	// 这是为了 solve 后原数组不会改变，可以不这么写
	sort(q + 1, q + n + 1);
	top = 1;
	st[1] = 1;
	for (int i = 1 ; i <= n ; i++) used[i] = false;
	for (int i = 2 ; i <= n ; i++) {
		while (top >= 2 && calc(q[st[top - 1]].x, q[st[top]].x, q[i].x) <= 0)
			used[st[top--]] = 0;
		used[i] = 1;
		st[++top] = i;
	}
	int tmp = top;
	for (int i = n ; i ; i--) if (!used[i]) {
		while (top > tmp && calc(q[st[top - 1]].x, q[st[top]].x, q[i].x) <= 0)
			used[st[top--]] = 0;
		used[i] = 1;
		st[++top] = i;
	} 
	for (int i = 1 ; i <= top ; i++) h[i] = q[st[i]].x;
	// 上面都是求凸包
	if (top == 3) return {q[st[1]].pos, q[st[2]].pos};	// 特判 
	int j = 2, l = 0, r = 0;	// 注意 j = 2，当然如果下面写 <= 那 j = 1 也行
	for (int i = 1 ; i < top ; i++) {
		while (calc(h[i], h[i + 1], h[j]) <= calc(h[i], h[i + 1], h[j + 1]))
			// 这里取不取等无所谓 
			j = j % (top - 1) + 1;
		ll d1 = dist(h[i], h[j]), d2 = dist(h[i + 1], h[j]);
		if (!l || d1 > dist(q[l].x, q[r].x)) l = st[i], r = st[j];
		if (!l || d2 > dist(q[l].x, q[r].x)) l = st[i + 1], r = st[j];
	}
	return {q[l].pos, q[r].pos};
}

int main() {
	int T;
	scanf("%d", &T);
	for ( ; T-- ; ) {
		scanf("%d", &n);
		for (int i = 1 ; i <= n ; i++)
			scanf("%lld%lld", &p[i].x.first, &p[i].x.second), p[i].pos = i;
		auto ans = solve();
		printf("%d %d\n", ans.first - 1, ans.second - 1);
	}
	return 0;
}
```
:::
