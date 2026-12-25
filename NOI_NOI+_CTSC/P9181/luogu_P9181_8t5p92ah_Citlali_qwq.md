妙妙题。

## 题意

给定 $r_1\sim r_n$，且有 $\sum\limits_{i=1}^n x_i \le S$，求 $\max\{\sum\limits_{i=1}^n\ \dfrac{1}{2}\times x_i\sqrt{r_i^2-x_i^2}\}$。

## 做法

显然，为了结果最大，我们必须使得 $\sum\limits_{i=1}^n x_i = S$ 才能使结果取到最大值。

每个三角形在 $x_i=\dfrac{\sqrt 2}{2} r_i$ 时取到最优值。所以如果 $\sum \dfrac{\sqrt 2}{2} r_i \le S$ 时，答案就是 $\sum \dfrac{1}{4}r_i^2$。

否则，我们需要将某一些 $x_i$ 减小是的 $\sum x_i \le S$。

令第 $i$ 个三角形的 $2$ 倍面积 $f(x_i) = x_i\sqrt{r_i^2-x_i^2}$。显而易见的，在 $x_i=\dfrac{\sqrt{2}}{2}r_i$  时取得最大值，在 $x_i$ 单调递减时，$f(x_i)$ 也单调递减。

不妨对 $f(x_i)$ 求导。$f'(x_i)=x_i'\sqrt{r_i^2-x_i^2}+x_i\sqrt{r_i^2-x_i^2}'=\dfrac{r_i^2-2x_i^2}{\sqrt{r_i^2-x_i^2}}$。

![](https://cdn.luogu.com.cn/upload/image_hosting/7kkrjmq5.png)

这张图描绘了在 $r=4$ 时 $f(x)$ 与 $f'(x)$ 的图像。在 $x_i$ 递减时，$f'(x)$ 递增。

所以为了使得 $\sum f(x)$ 取得最大值，对于 $x_1\sim x_n$，$f'(x_i)$ 应该是相同的。不妨令这个值为 $k$。

带入 $f'(x_i)$，可以解得：

$$x_i^2=\dfrac{-k^2+4r_i^2-k\sqrt{k^2+8r_i^2}}{8}$$

我们可以二分 $k$，然后对于每一个 $k$，求出 $\sum x_i$ 是否小于 $S$ 即可。若 $x_i^2 < 0$，我们可以认为不计算这个三角形的面积。

## 代码

```cpp
/*****************************************
备注：
******************************************/
#include <iostream>
#include <sstream>
#include <string>
#include <vector>
#include <stack>
#include <queue>
#include <set>
#include <map>
#include <algorithm>
#include <cstdio>
#include <cstdlib>
#include <cstring>
#include <cctype>
#include <cmath>
#include <cassert>
#include <climits>
using namespace std;
typedef long long ll;
typedef unsigned long long ull;
#define int ll
const int MAXN = 2e6 + 10;
const int MR = 10 + 5;
const int INF = 0x3f3f3f3f;
const int MOD = 1e9 + 7;
const int _ = 0;
const long double eps = 1e-13;
const bool debug = false;
#define check(x)cout << #x << "   ===   " << x << endl;

inline int read()
{
    int s = 0, f = 1;
    char x = getchar();
    while(x < '0' || x > '9')
    {
        if(x == '-')f = -1;
        x = getchar();
    }
    while(x >= '0' && x <= '9')
    {
        s = s * 10 + x - '0';
        x = getchar();
    }
    return s * f;
}

void print(int x)
{
    printf("%d", &x);
}

int n, s, r[MAXN];
long double ck(long double k)
{
	long double res = 0;
	for(int i = 1; i <= n; i++)
	{
		long double now = (-k * k + 4ll * r[i] * r[i] - k * sqrt(k * k + 8ll * r[i] * r[i])) / 8;
		if(now < 0)continue;
		now = sqrt(now);
		res += now;
	}
	return (res);
}
long double calc(long double k)
{
	long double res = 0;
	for(int i = 1; i <= n; i++)
	{
		long double now = (-k * k + 4ll * r[i] * r[i] - k * sqrt(k * k + 8ll * r[i] * r[i])) / 8;
		if(now < 0)continue;
		now = sqrt(now);
		res += now * sqrt(1ll * r[i] * r[i] - now * now);
	}
	return res / 2;
}
signed main()
{
	// int start = clock();
	cin >> n >> s;
	long double sum = 0, sum1 = 0;;
	for(int i = 1; i <= n; i++)
	{
		cin >> r[i];
		sum += r[i];
		sum1 += r[i] * r[i];
	}
	sum *= (sqrt(2));sum /= 2.0;
	if(sum <= s)
	{
		printf("%.10Lf", sum1 / 4.0);
		exit(0);
	}
	long double l = 0, r = 1e8;
	while(r - l > eps)
	{
		long double mid = (l + r) / 2;
		if(ck(mid) <= s)r = mid;
		else l = mid;
	}
	printf("%.10Lf", calc(l));
	// printf("%.3lf", clock() - start);
    return ~~(0^_^0);
}
```

---

## 后记

还有一个很坑的点，必须要开 long double，还要将 eps 设置为 $10^{-13}$ 才能过，因为这题神奇 SPJ 卡了我将近 1 天。
