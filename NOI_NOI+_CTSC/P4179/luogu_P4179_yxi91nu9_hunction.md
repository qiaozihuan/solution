大体思路：Hilbert 曲线非常难以理解，于是想到把整个地洞划分为方格图，然后计算每个空心格子中被水淹没的面积。

设 $n$ 阶 Hilbert 曲线的边长为 $l_n$，则 $l_n = l_{n - 1} + 1$。所以 $n$ 阶 Hilbert 曲线的边长为 $2^n - 1$，可以轻松地用数组存储整张图。

#### Step1 求出空心格子

现在已知 $1$ 阶 Hilbert 曲线中的空心格位置（只有一个格子且为空心）

对于 $n \ge 2$，要从 $n - 1$ 阶 Hilbert 曲线推出 $n$ 阶 Hilbert 曲线。根据题面中 Hilbert 曲线的递归定义，直接把 $n-1$ 阶图像平移即可得到下面两个 $n -1$ 阶图像。然后左上角和右上角的图像可以通过旋转 + 平移生成。注意左上角和右上角的图像里，空心和实心的状态是相反的。还要把第 $l_{n - 1} + 1$ 行和第 $l_{n - 1} + 1$ 列的前 $l_{n - 1}$ 个设为空心的。

#### Step2 求出每格被水淹没的高度

设 $h_{x, y}$ 表示格 $(x, y)$ 中最低点到水位线的距离，则 $h_{x - 1, y} = h - \cos \alpha, h_{x + 1, y} = h + \cos \alpha, h_{x, y - 1} = h + \sin \alpha, h_{x, y + 1} = h - \sin \alpha$（推导过程不赘述，因为不难）。从第一行的所有格子都开始搜一遍（$h_{起始格} = \cos \alpha$），可以推出所有其他格子的 $h$。

值得注意的一点是，如果 $h > \sin \alpha + \cos \alpha$，就和 $\sin \alpha + \cos \alpha$ 取 $\min$；而只要 $h \le 0$ 了，后面都应该不算了，不然就会导致刚好卡在一个障碍物的角上又流不下去的情况会被算成流下去。

#### Step3 求出每个被水淹没的面积

设 $x = \min(\sin \alpha, \cos \alpha), y = \max(\sin \alpha, \cos \alpha)$，分三种情况讨论：

1. $h \le x$：面积为 $h ^ 2 \over 2 x y$。
2. $h > x \wedge h \le y$：面积为 $\frac{h ^ 2}{2 x y} - (\frac{h}{2xy} - 1)\frac{h - x}{2y}$。
3. $h > y$：面积为 $\frac{h ^ 2}{2 x y} - (\frac{h}{2xy} - 1)\frac{h - x}{2y}- (\frac{h}{2xy} - 1)\frac{h - y}{2x}$。

然后就做完了。但是除法应该放到最后做，不然会 WA 一个点。

代码：
```cpp
#include <bits/stdc++.h>
using lf = double;
const lf eps = 1e-7;
const int N = 15, L = (1 << 12) + 5;
int n, l = 1; lf alpha, ans, sn, cs;
bool emp[L][L], tmp[L][L], vis[L][L];
lf Calc(lf h) {
	lf x = std::min(sn, cs), y = std::max(sn, cs);
	if (alpha < eps) return 1;
	lf s0 = h * h / 2 / x / y, s1 = (h / x - 1) * (h - x) / y / 2, s2 = (h / y - 1) * (h - y) / x / 2;
	if (h < x + eps) return s0;
	if (h < y + eps) return s0 - s1;
	return s0 - s1 - s2;
}
void Dfs(int x, int y, lf h) {
	if (h < eps || x < 1 || x > l || y < 1 || y > l || !emp[x][y] || vis[x][y]) return;
	vis[x][y] = true, ans += Calc(h = std::max(std::min(h, sn + cs), 0.0));
	Dfs(x, y - 1, h + sn), Dfs(x, y + 1, h - sn), Dfs(x - 1, y, h - cs), Dfs(x + 1, y, h + cs);
}
int main() {
	scanf("%d%lf", &n, &alpha), emp[1][1] = 1, alpha = alpha / 180 * acos(-1), sn = sin(alpha), cs = cos(alpha);
	for (int k = 2; k <= n; k++, l = l * 2 + 1) {
		for (int i = 1; i <= l; i++) for (int j = 1; j <= l; j++) {
			tmp[l + 1 - j][i] = tmp[j][2 * l + 2 - i] = !emp[i][j];
			tmp[i + l + 1][j] = tmp[i + l + 1][j + l + 1] = emp[i][j];
		}
		for (int i = 1; i <= l * 2 + 1; i++) tmp[l + 1][i] = 1;
		for (int i = 1; i <= l + 1; i++) tmp[i][l + 1] = 1;
		memcpy(emp, tmp, sizeof emp);
	}
	for (int i = 1; i <= l; i++) Dfs(1, i, cs);
	printf("%lf\n", ans);
	return 0;
}
