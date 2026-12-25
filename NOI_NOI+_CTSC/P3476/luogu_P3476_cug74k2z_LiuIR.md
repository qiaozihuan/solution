### 题目大意

[题目传送门](https://www.luogu.com.cn/problem/P3476)

给定平面上的 $n$ 个点，求这些点能组成的所有三角形的面积之和。答案保留一位小数。

### 题目分析

首先，可以根据向量的叉积求出任意三角形的面积。

若直接暴力枚举三个点计算，时间复杂度为 $O(n^3)$，无法通过此题，于是考虑优化。

若只枚举两个点 $A,B$，那么在按极角排序之后可以使用前缀和优化，如下
$$
\begin{aligned}
\sum S&=\sum(B.x-A.x)\times(C.y-A.y)-(B.y-A.y)\times(C.x-A.x)\\
&=\sum(B.x-A.x)\times(C.y-A.y)-\sum(B.y-A.y)\times(C.x-A.x)\\
&=(B.x-A.x)\times\sum(C.y-A.y)-(B.y-A.y)\times\sum(C.x-A.x)\\
\end{aligned}
$$
但叉积是有符号的，而正负符号的临界点在与直线 $AB$ 夹角小于 $\pi$ 的夹角最大的点。所以可以用双指针找到这个点，并分成两部分统计答案。

时间复杂度 $O(n^2\log_2n)$，可以通过本题。

### 细节处理

注意 `atan2` 的符号问题。

### 代码

```c++
#include <cmath>
#include <cstdio>
#include <algorithm>
#define ld long double

const int N = 3005;
const ld PI = acos(-1.0);
const ld EXP = 1e-8;

struct Point{
	ld x, y, theta;//x，y为点的坐标，theta为极角
}a[N], b[N];

int n, tot;
ld ans, sumx[N], sumy[N];

bool operator < (Point, Point);
ld Atan(int, int);
int Cmp(ld, ld);

signed main()
{
	scanf("%d", &n);
	for (int i = 1; i <= n; i++)
		scanf("%Lf%Lf", &a[i].x, &a[i].y);
	for (int i = 1; i <= n; i++)
	{
		tot = 0;
		for (int j = i + 1; j <= n; j++)if (i != j)
		{
			b[++tot] = Point{a[j].x - a[i].x, a[j].y - a[i].y};
			b[tot].theta = Atan(b[tot].x, b[tot].y);
		}
		std::sort(b + 1, b + tot + 1);//极角排序
		sumx[1] = b[1].x;
		sumy[1] = b[1].y;
		for (int j = 2, k = 1; j <= tot; j++)
		{
			sumx[j] = sumx[j - 1] + b[j].x;
			sumy[j] = sumy[j - 1] + b[j].y;//处理前缀和
			while(b[j].theta - b[k].theta > PI)
				k++;//双指针
			ld val = b[j].x * sumy[k - 1] - b[j].y * sumx[k - 1];
			val += (sumx[j - 1] - sumx[k - 1]) * b[j].y - (sumy[j - 1] - sumy[k - 1]) * b[j].x;
			ans += val / 2;//计算答案
		}
	}
	printf("%.1Lf", ans);
	return 0;
}

bool operator < (Point x, Point y){return Cmp(x.theta, y.theta) < 0;}
ld Atan(int x, int y)//计算极角
{
	ld tmp = atan2(y, x);
	return tmp < 0 ? tmp + 2 * PI : tmp;
}
int Cmp(ld x, ld y){return fabs(x - y) < EXP ? 0 : x < y ? -1 : 1;}
```
