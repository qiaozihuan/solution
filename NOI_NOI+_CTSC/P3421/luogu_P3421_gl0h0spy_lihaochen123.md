> 很好玩的题！
>
> 虽然难度实际上不高，[建议降绿，思路一眼，代码不难](https://www.luogu.com.cn/ticket/RFYT213614)。

---

首先第一眼这个很对啊，因为你看同一个二维平面中的二维向量张成的线性空间最多也必然是这个二维平面，而二维平面只能有两个基向量。

不过话说回来，这只是一个大概的感受。至于这题具体怎么做。

显然我们要用增量法，维护两个基向量 $(x_1,y_1),(x_2,y_2)$（用矩阵 $M=\begin{bmatrix}x_1&x_2\\y_1&y_2\end{bmatrix}$ 表示），考虑新增一个向量 $(x_3,y_3)$ 后如何合并它们。

首先我们发现单是这个一般的矩阵不太好做。我们考虑能不能简化一下？

通过手玩几组小数据，我们能够发现下面一些规律（我们不考虑 $\lvert M\rvert = 0$ 即存在冗余向量的情况）：

- $y=k$ 的每一行要么不存在点，要么存在的点的 $x$ 坐标是等差数列，且所有存在点的等差数列的公差相同。
- 我们可以在每个存在点的 $y=k$ 上取一个代表点，则所有行的代表点可以取到一条直线上，且均匀分布。

换句话说，我们可以构造一个 $\begin{bmatrix}x_3&x_4\\y_3&0\end{bmatrix}$ 和 $M$ 等价。那么这个怎么构造？

首先，$x_4$ 显然是在所有 $M$ 所代表的点中，在 $y=0$ 上的 $x$ 坐标为正数的 $x$ 最小的点。也就是原点正右方第一个点。

然后，$(x_3,y_3)$ 可以是有点的 $y=k$ 中 $k>0$ 的 $k$ 的最小值上的任意一个点。

:::info[严格证明]

首先对于新矩阵中的向量，显然放在原矩阵中也是合法的。

然后对于原矩阵中的向量，设它是 $(x,y)$，则必然有 $y_3\mid y$。那么，我们将其减去 $\dfrac{y}{y3}\begin{bmatrix}x_3\\y_3\end{bmatrix}$ 使其 $y$ 坐标为 $0$，它的 $x$ 坐标也必然是 $x_4$ 的倍数（不然违背 $x_4$ 的定义）。证毕。$\square$

:::

那么我们考虑如何求这个新矩阵。我们考虑 $x_4$ 的求法是简单的，我们只需要求出一个 $ay_1+by_2=0$ 的解中使 $ax_1+bx_2>0$ 的 $ax_1+bx_2$ 的最小值即可。

至于这个怎么求也非常简单，我们直接算一下 $ay_1+by_2=0$ 的通解形式即可。

那么我们求出了 $x_4$ 之后求 $\begin{bmatrix}x_3\\y_3\end{bmatrix}$ 就很简单了，我们直接求 $y$ 在正数范围内的最小值即可。exgcd。

那么我们考虑知道了矩阵 $M$（右下角为 $0$）后怎么和另一个向量 $v_2=\begin{bmatrix}x_3\\y_3\end{bmatrix}$ 合并。我们设 $M$ 第一列是 $v_0$，第二列是 $v_1$。注意到我们可以拿 $v_0$ 和 $v_2$ 化简一次得到 $\begin{bmatrix}u_0&u_1\end{bmatrix}$，然后只需要和 $y$ 为 $0$ 的 $v_1$ 合并即可。

这是简单的，因为每行是独立的，我们求 $\gcd$ 即可。

最终时间复杂度 $O(n\log V)$，做完了。数据范围这么小和意味。

写代码注意细节，包括 $\gcd$ 的符号，共线时的合并，除零和符号位问题。

:::info[rec&code]

[rec](https://www.luogu.com.cn/record/289695227)。

```cpp
#include <cmath>
#include <cstdio>
#include <numeric>
#include <cassert>
#include <algorithm>

using namespace std;

long long exgcd(long long a, long long b, long long &x, long long &y)
{
	if(b == 0)
	{
		x = 1;
		y = 0;
		return a;
	}
	long long res = exgcd(b, a % b, x, y);
	long long t = x;
	x = y;
	y = t - a/b * y;
	return res;
}

class matrix2
{
public:
	long long a, b, c, d;
	matrix2 c423()
	{
		if(c < 0)
		{
			a *= -1;
			c *= -1;
		}
		if(d < 0)
		{
			b *= -1;
			d *= -1;
		}
		if(a * d == b * c)
		{
			if(b == 0 && d == 0) return *this;
			long long fg = (((b < 0) ^ (d < 0)) ? -1 : 1);
			return { a || b ? gcd(a, b) : 0, 0, c || d ? fg * gcd(c, d) : 0, 0 };
		}
		matrix2 res {};
		long long cd = gcd(c, d), pc = c / cd, pd = d / cd;
		long long sol1 = b * pc - a * pd, sol2 = a * pd - b * pc;
		assert(sol1 + sol2 == 0);
		res.b = max(sol1, sol2);
		long long x, y;
		res.c = exgcd(c, d, x, y);
		res.a = x * a + y * b;
		if(res.b) res.a = (res.a % res.b + res.b) % res.b;
		return res;
	}
};

int main()
{
	int n;
	scanf("%d", &n);
	matrix2 res {};
	for(int i=1;i<=n;i++)
	{
		long long x, y;
		scanf("%lld%lld", &x, &y);
		matrix2 mp{res.a, x, res.c, y};
		mp = mp.c423();
		res = {mp.a, (mp.b || res.b) ? gcd(mp.b, res.b) : 0, mp.c, 0};
		if(res.b) res.a = (res.a % res.b + res.b) % res.b;
	}
	printf("%lld %lld\n%lld %lld\n", res.a, res.c, res.b, res.d);
	return 0;
}
```

:::
