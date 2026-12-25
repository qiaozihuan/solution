这题放到数学月考我都不奇怪。

这道考察的知识点：凸包，勾股定理，三角函数。

左右下三侧的凸包贡献是平凡的，过于简易，故此不再讨论。

对于上部分的凸包，先考虑一种简单的情况，即最左最右的图形都是正方形或圆形，或者所有图形都为三角形的时候，此时，上凸包为一条直线，容易计算。不难发现，如果左右两边存在三角形，而中间又存在一个高于三角形的部分，那么这部分的凸包就会被顶起来，这是本题最难计算的部分。

分类讨论。

三角形与正方形的情况，如下图所示。

![](https://cdn.luogu.com.cn/upload/image_hosting/k8s0e72t.png)

考虑如何计算 $BC$。很明显，$AC$ 能直接用横坐标相减计算，而用三角函数计算可以得到 $AB=\frac{\sqrt{3}-1}{2}$。所以，可以用勾股定理计算出 $BC=\sqrt{AB^2+AC^2}$。

三角形与圆形的情况，如下图所示。

![](https://cdn.luogu.com.cn/upload/image_hosting/kp9dormt.png)

考虑如何计算 $CD+\overset{\frown}{AB}$。首先计算 $CD$。不难发现，与上述过程同理，$AB$，$AC$，的长度是容易计算的，而 $DB$ 由于是圆的半径所以长度为 $0.5$，所以说利用勾股定理可以得出 $CD=\sqrt{AB^2+AC^2-DB^2}$。

对于 $\overset{\frown}{AB}$，我们考虑计算 $\angle EBD$，再利用弧度计算出 $\overset{\frown}{AB}$ 的值。考虑利用余角，四边形对角互补等定理，可以计算出 $\angle EBD=\angle BCD+\angle BCA-90^\circ$，而这两个角可以利用反余弦函数计算得到，于是我们解决了这个问题。

```cpp
#include <bits/stdc++.h>
#define N 30
#define lb long double
#define pi 3.14159265358
using namespace std;
int n;
char s[N];
lb ans, len, x, len2, v, y;
int main()
{
	cin >> n >> s + 1, len = 1 - sqrtl(3) / 2, len2 = (sqrtl(3) - 1) / 2;
	lb l, r;
	if (s[1] == 'C') l = 0.5;
	else l = 0;
	if (s[n] == 'C') r = n - 0.5;
	else r = n;
	ans += r - l;
	bool f = 1;
	for (int i = 1; i <= n; i++) f &= (s[i] == 'T');
	if (f) ans += n + 1;
	else
	{
		if (s[1] == 'S') ans++, l = 0;
		else if (s[1] == 'C') ans += pi / 2, l = 0.5;
		else
		{
			int p = 1; ans++;
			while (s[p] == 'T') p++;
			if (s[p] == 'S') x = p - 1.5, ans += sqrtl(x * x + len * len), l = p - 1;
			else if (s[p] == 'C')
			{
				x = p - 1;
				v = sqrtl(x * x + len2 * len2 - 0.25), y = sqrtl(x * x + len2 * len2);
				ans += v + (acos(v / y) + acos(len2 / y) - pi / 2) / 2;
				l = p - 0.5;
			}
		}
		if (s[n] == 'S') ans++, r = n;
		else if (s[n] == 'C') ans += pi / 2, r = n - 0.5;
		else
		{
			int p = n; ans++;
			while (s[p] == 'T') p--;
			if (s[p] == 'S') x = n - p - 0.5, ans += sqrtl(x * x + len * len), r = p;
			else if (s[p] == 'C')
			{
				x = n - p;
				v = sqrtl(x * x + len2 * len2 - 0.25), y = sqrtl(x * x + len2 * len2);
				ans += v + (acos(v / y) + acos(len2 / y) - pi / 2) / 2;
				r = p - 0.5;
			}
		}
		ans += r - l;
	}
	printf("%.10Lf", ans);
	return 0;
}
```
