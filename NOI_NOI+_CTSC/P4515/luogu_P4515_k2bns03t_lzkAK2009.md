观察到黑色部分非常复杂，无法直接求面积，但等腰直角三角形的交都是等腰直角三角形，面积好求，所以考虑容斥。

首先需要考虑如何求**若干三角形交的面积**。前文提到，所有等腰直角三角形的交都是等腰直角三角形，只需解决两个三角形的交。

可以观察到，新三角形顶点的横坐标就是原来两个三角形中横坐标的最大值，纵坐标就是两个纵坐标中最大的，斜边的截距就是两条斜边中截距最小的。把斜边的解析式求出后，就可得到新的 $R = \min (x + y + r) - \max (x) - \max (y)$

如果 $R \le 0$，则说明不存在交，把新三角形的 $R$ 设为 $0$ 即可。

接下来，考虑容斥，我们发现如果题目求的是所有被覆盖的面积，也就是奇偶都有贡献，容斥系数就是 $(-1) ^ {|S|}$（$S$ 指我们选的三角形集合），但本题中，面积被奇数个三角形包围时有贡献，被偶数个三角形包围时无贡献，就需要我们来凑容斥系数。

设集合大小为 $t$，容斥系数为 $g(t)$。即
$$ \sum _ {i = 1} ^ t {t \choose i} g(i) = [2 \nmid t] $$
因为0个三角形的面积交没有意义，所以 $i$ 从 $1$ 开始。

为了得到组合数，我们将右边表示为 $-1$ 的幂的形式，再用二项式定理展开。即
$$ \begin{aligned} [2 \nmid t] &= \frac {(-1) ^ {t - 1} + 1} {2} \\ &= \frac {(-2 + 1) ^ t - 1} {-2} \\ &= \frac {\sum _ {i = 0} ^ t {t \choose i} (-2) ^ i - 1} {-2} \\ &= \frac {\sum _ {i = 1} ^ t {t \choose i} (-2) ^ i}{-2} \\ &= \sum _ {i = 1} ^ t {t \choose i} (-2) ^ {i - 1} \end{aligned}$$
故容斥系数 $g (t) = (-2) ^ {t - 1}$。

从 $1$ 枚举到 $2 ^ n - 1$ 容斥即可。需要注意浮点数左移无意义，先把三角形的面积当作 $r ^ 2$ 计算，最后再除以 $2$。

代码：
```cpp
#include <bits/stdc++.h>

using namespace std;

int n;

long long ans;

struct trian {
	int x, y, r;
}t[11];

trian interse (trian i, trian j) {
	int a = max (i.x, j.x), b = max (i.y, j.y), c = min (i.r + i.x + i.y, j.r + j.x + j.y);
	int r = c - a - b;
	if (r <= 0)
		r = 0;
	return (trian) {a, b, r};
}

int main () {
	scanf ("%d", &n);
	for (int i = 1; i <= n; i++)
		scanf ("%d%d%d", &t[i].x, &t[i].y, &t[i].r);
	for (int i = (1 << n) - 1; i; i--) {
		int l = 0;
		trian s;
		for (int j = 0; j < n; j++)
			if (i >> j & 1) {
				if (!l)
					s = t[j + 1];
				else s = interse (s, t[j + 1]);
				l++;
			}
		l--;
		long long a = s.r * s.r;
		a <<= l;
		if (l & 1)
			a = -a;
		ans += a;
	}
	printf ("%lld", ans >> 1);
	if (ans & 1)
		printf (".5");
	else printf (".0");
	return 0;
}
``````
