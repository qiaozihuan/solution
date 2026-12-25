首先最远点对一定在凸包上不提，[求凸包](https://www.luogu.com.cn/problem/P2742)不提，以下的 $n$ 为凸包顶点数。

可以发现的是这个点对一定是凸包顶点，证明也是简单的：因为若有一点在边上，我们必然能够将其往边的一端移动使长度增加。那么我们得到一个初步的思路即枚举凸包上的点对求距离最值，这样做是 $\mathcal O(n ^ 2)$ 的，很显然会被出题人卡掉，需要优化。

实际上枚举点对想做的事是对于一个点 $i$ 找到使得 $\text{dis}(i, j)$ 最大的点 $j$，那么我们是否能够优化这个找点 $j$ 的过程呢？

先引入一个概念：对踵点对。它的定义为如果存在两条平行线分别经过凸多边形的两个顶点，且这两条平行线都支撑凸多边形（即凸多边形完全位于每条线的一侧），则这两个顶点称为一对对踵点。

然后我们感性想想会发现题目中最远点对似乎很符合对踵点对的样子！考虑证明（似乎有点废话）：

:::info[证明]

若 $A$、$B$ 为凸包上的最远点对，过 $A$ 和 $B$ 分别作垂直于线段 $AB$ 的直线 $l_A$ 和 $l_B$。

如果凸多边形中某个点越过 $l_A$（即位于 $l_A$ 远离 $B$ 的一侧），那么它到 $B$ 的距离将大于 $A$ 到 $B$ 的距离，矛盾。同理没有点越过 $l_B$，因此 $l_A$ 和 $l_B$ 为支撑线且它们平行，故点对 $(A, B)$ 是对踵点对。

可以参照下图（很丑见谅）：

![](https://cdn.luogu.com.cn/upload/image_hosting/nion9ylg.png)

:::

由上面的证明我们也可以知道对踵点对数量是 $\mathcal O(n)$ 的，所以只要我们能高效枚举对踵点对就能找到最远点对。

想象有两条平行线夹住凸包，它们分别与凸包相切（如上图的 $l_A$ 和 $l_B$）。同步旋转这两条平行线，切点会沿多边形滑动。当两条线旋转一周后，它们接触过的所有成对切点集合即为对踵点对集。

考虑一条平行线与凸包边平行的情况，这显然可以涵盖所有的对踵点对，故而我们可以枚举凸包的每条边并找到距离它最远的顶点，即可覆盖所有对踵点对。

由于边已经固定，点到直线距离可以看做三点所形成三角形的面积，而它可以通过叉积计算，也即对于边 $P_i$，$P_{i + 1}$ 和不与其共线的点 $P_k$，三角形面积的两倍等于叉积绝对值 $|\overrightarrow{P_iP_{i + 1}} \times \overrightarrow{P_iP_k}|$，而当我们将点逆时针排序时凸包的其他顶点均位于 $\overrightarrow{P_iP_{i + 1}}$ 左侧，故叉积非负可以直接判断大小。

此时，问题变成了如何快速找到对于一条边使得叉积最大的顶点。

观察可以发现当边 $P_iP_{i + 1}$ 沿凸包逆时针移动时（即 $i$ 增加时），其对应的最远点 $P_j$ 也在沿逆时针方向移动，所以我们考虑证明其决策的单调性。

![](https://cdn.luogu.com.cn/upload/image_hosting/1zfou6di.png)

:::info[证明]

我们记凸包的每条边（这里进行了定向） $\overrightarrow{P_iP_{i + 1}}$ 与 $x$ 轴正方向的夹角（方向角，即从 $x$ 轴正方向开始逆时针旋转到边的方向向量 $\vec{d} = (x_{i + 1} - x_i, y_{i + 1} - y_i)$ 经过的连续累积角度，允许超过 $2\pi$）为 $\theta_i$，从第一条边开始每次下一条边的方向角相对于前一条边增加一个正的左转角度，最终绕一圈后总增加 $2\pi$，因为顶点逆时针排列，所以 $\theta_1 < \theta_2 < \dots < \theta_n < \theta_1 + 2\pi$，即方向角严格递增。

因为过 $P_j$ 且平行于边 $P_iP_{i + 1}$ 的支撑线，所以此支撑线的法线方向为 $\theta_i + \frac \pi 2$ 且该法线方向上的支撑点即为点 $P_j$。

而我们又知道方向角严格递增，所以法线随 $i$ 的增加而逆时针旋转，此时支撑点也随之逆时针旋转，故而 $j$ 单调递增。

:::

所以，我们只需要动态维护指针 $j$ 并不断增加寻找叉积峰值即可。由于 $j$ 单调前进，故复杂度 $\mathcal O(n)$，结合求凸包的 $\mathcal O(n \log n)$，总复杂度足以通过此题。

:::success[code]

```cpp
#include <bits/stdc++.h>
#define int long long
using namespace std;
const int N = 500010;
struct node{int id, x, y;node() {}
	node(int x, int y) : x(x), y(y){}
	node operator + (node A){return node(x + A.x, y + A.y);}
	node operator - (node A){return node(x - A.x, y - A.y);}
	bool operator == (node A){return x == A.x && y == A.y;}
	bool operator < (node A){
		return x < A.x || x == A.x && y < A.y;}
}a[N], b[N];
int T, n, v = 1, now;pair<int, int> ans;
int cross(node A, node B){return A.x * B.y - A.y * B.x;}//叉积
int spow(int x, int y){return x * x + y * y;}//比较距离平方
int dis(node A, node B){return spow(A.x - B.x, A.y - B.y);}
void solve(){//求凸包
	sort(a + 1, a + n + 1), n = unique(a + 1, a + n + 1) - a - 1;
	for (int i = 1; i <= n; b[v ++] = a[i ++])
		while (v > 2 && cross(b[v - 1] - b[v - 2], a[i] - b[v - 1]) <= 0)v --;
	for (int i = n - 1, j = v; i; b[v ++] = a[i --])
		while (v > j && cross(b[v - 1] - b[v - 2], a[i] - b[v - 1]) <= 0)v --;
	v -= (n > 1);//减去重复的第一个点
}signed main(){scanf("%lld", &T);
	while (T --){scanf("%lld", &n), v = 1;
		for (int i = 1; i <= n; i ++)scanf("%lld %lld", &a[i].x, &a[i].y), a[i].id = i;
		solve(), n = v - 1, v = 2, now = -1;
		if (n <= 2){if (n < 2)printf("0 1\n");//特判重点
			else printf("%lld %lld \n", b[1].id - 1, b[2].id - 1);continue;}
		for (int i = 1, j; i <= n; i ++){
            j = i % n + 1;
			while (cross(b[j] - b[i], b[v] - b[i]) <
			cross(b[j] - b[i], b[v % n + 1] - b[i]))v = v % n + 1;//寻找最大叉积
			int d1 = dis(b[i], b[v]), d2 = dis(b[j], b[v]);
			if (d1 > now)now = d1, ans = {b[v].id - 1, b[i].id - 1};
			if (d2 > now)now = d2, ans = {b[v].id - 1, b[j].id - 1};
		}printf("%lld %lld\n", ans.first, ans.second);
	}return 0;
}
```

:::

~~代码轻微压行致歉。~~

可能在乱写，如果巨佬发现有误敬请指出，谢谢！
