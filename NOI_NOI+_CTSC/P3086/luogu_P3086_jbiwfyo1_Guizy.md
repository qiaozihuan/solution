这种类型的计数题，就应该想到是拆成简单状态来 dp。这里我们考虑拆成正反两个门字形（如图）和中间的一个横线来 dp。分成上下两部分来做（设 $f_{i, j, k}$ 表示第 $k$ 行，区间为 $[i, j]$ 的一个门字形全都完好的情况下，这个门形的最大高度，可以从 $f_{i, j, k - 1}$ 转过来）。如下图表示 $f_{3, 7, 6} = 3$。

![](https://cdn.luogu.com.cn/upload/image_hosting/ow7ix1rx.png)

然后设 $s_{i, j, k}$ 表示第 $k$ 行，区间为 $[i, j]$ 的一个门字形（半包围围住的）的最大面积。根据 $f$ 是好算的，如上图表示 $s_{3, 7, 6} = 6$。

我们考虑下面的门字形。算法是类似的。假设我们现在算到 $g_{i, j, k}$，然后我们要求上方满足条件的门字形的面积最大值，即算所有 $f_{x, y, k}$ 满足 $i\le x\le y\le j$ 的最大值。算这个的复杂度比较高，所以我们可以预处理。具体就是跑两次，一次向左扩张，一次向右。枚举顺序要注意，已经写在注释里了。

然后发现这样 MLE。然后 $s, f$ 可以合并成一个数组，$g$ 的话滚动，边处理边记录答案，好像用 short 也可以。

还要注意除了两个门字形的，还有中间的横线限制。判断横线合法的话要预处理 $r_{i, j}$ 表示 $(i, j)$ 右边有多少个连续的空格，然后判断就比较 $j - i + 1$ 和 $r_{k, i}$ 的大小即可（假设现在在处理第 $k$ 行的 $[i,j]$ 这个区间）。

```cpp
#include <bits/stdc++.h>
#define r(x) for (int i = 1; i <= x; i++)
#define rep(i, a, b) for (int i = a; i <= b; i++)
#define reb(i, a, b) for (int i = a; i >= b; i--)
using namespace std;

const int N = 305;
int n, f[N][N][N], g[N][N][3], r[N][N];
long long ans = -1;
char ch[N][N];

signed main()
{
	cin.tie(0)->sync_with_stdio(0);
	cin >> n;
	r(n) rep(j, 1, n) cin >> ch[i][j];
	r(n) reb(j, n, 1)
	{
		if (ch[i][j] == '*') r[i][j] = 0;
		else r[i][j] = r[i][j + 1] + 1;
	}
	memset(f, -1, sizeof f); 
	r(n) rep(j, i + 2, n) rep(k, 1, n)
	{
		f[i][j][k] = -1;
		if (ch[k][i] == '*' || ch[k][j] == '*') continue;
		else if (k != 1 && f[i][j][k - 1] != -1) 
			f[i][j][k] = f[i][j][k - 1] + 1;
		else if (r[k][i] >= j - i + 1) f[i][j][k] = 0;	
	}
	r(n) rep(j, i + 2, n) rep(k, 1, n)
	{
		if (f[i][j][k] <= 1) f[i][j][k] = 0;
		else f[i][j][k] = (j - i - 1) * (f[i][j][k] - 1);
	}
	reb(i, n, 1) rep(j, i + 2, n) rep(k, 1, n) 
        // i 要倒着枚举，因为 f_{i, j, k} 依赖 f_{i + 1, j, k}.
		f[i][j][k] = max(f[i + 1][j][k], f[i][j][k]);
	reb(i, n, 1) rep(j, i + 2, n) rep(k, 1, n)
		f[i][j][k] = max(f[i][j - 1][k], f[i][j][k]);
	r(n) rep(j, i + 2, n)
	{
		memset(g[i][j], -1, sizeof g[i][j]);
		reb(k, n, 1)
		{
			g[i][j][k & 1] = -1; // 滚动数组优化节省内存
			if (ch[k][i] == '*' || ch[k][j] == '*') continue;
			else if (k != n && g[i][j][(k + 1) & 1] != -1)
				g[i][j][k & 1] = g[i][j][(k + 1) & 1] + 1;
			else if (r[k][i] >= j - i + 1) g[i][j][k & 1] = 0;
			int s = 0;
			if (g[i][j][k & 1] > 1) s = (j - i - 1) * (g[i][j][k & 1] - 1);
			if (r[k][i] < j - i + 1) continue;
			if (s * f[i][j][k] != 0) ans = max(ans, 1ll * s * f[i][j][k]);
            // 因为无法取到就是 -1，而 0 不合法，所以如果是 0 的话不能算.
		}
	}
	cout << ans << "\n";
	return 0;
}
```
