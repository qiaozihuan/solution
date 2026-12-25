对于拆分了 $d$ 次之后每个人手中的宝石数构成的数列 $\{b_n\}$，考虑计算其出现概率。列出式子，

$$P(b)=\dbinom{d}{b_1-1,b_2-1,\dots,b_n-1}\dfrac{\prod_{i=1}^n(b_i-1)!}{\prod_{i=n-d+1}^ni}$$

把 $\dbinom{d}{b_1-1,b_2-1,\dots,b_n-1}$ 展开得到 $\dfrac{d!}{\prod_{i=1}^n(b_i-1)!}$，发现与 $b_i$ 相关的项都消掉了，于是得到结论：具体的分法对于答案没有影响，我们只关心拆分了多少次。

只研究新增的 $d$ 块宝石，不妨设 $b_i$ 单调递减，画出 $i-b_i$ 图，下图中竖着表示 $b_i$，横着表示 $i$。

```
....
.....
.......
.......
........
```

考虑对人递推，发现难以转移，考虑换一个方向递推，也就是上图中从下往上递推，因为这样实际上我们不关心具体递推到了第几层，并且从下往上看 `.` 的数量也是单调的。设 $f_{i,j}$ 表示当前最顶上一层 `.` 的数量为 $i$，总数为 $j$ 的方案数，转移的时候只需要枚举下一层的数量即可，即

$$f_{i,j}=\sum_{k\geq i}f_{k,j-i}\binom{k}{i}$$

$\binom{k}{i}$ 的系数计算的是选出这 $i$ 个点所对应的数的方案数。有了这个我们就可以列出 $g_{i,j}$ 表示最顶层数量为 $i$，总数为 $j$ 的价值和，有转移

$$g_{i,j}=\sum_{k\leq i}(g_{k,j-k}+\min(r,i)f_{j-k})\binom{k}{i}$$

答案就是 $\dfrac{\sum_{i=1}^ng_{i,d}}{\sum_{i=1}^nf_{i,d}}$，时间复杂度 $O(n^2d)$。

实现的时候用刷表写的，这样可以不用倒序枚举。

```cpp
#include <bits/stdc++.h>
using namespace std;
int n, d, r;
long double f[505][505], g[505][505], C[505][505], fz, fm, ans;
signed main()
{
	scanf("%d%d%d", &n, &d, &r);
	C[0][0] = f[n][0] = 1;
	for (int i = 1; i <= n; i++)
	{
		C[i][0] = 1;
		for (int j = 1; j <= i; j++) C[i][j] = C[i - 1][j - 1] + C[i - 1][j];
	}
	for (int i = 0; i < d; i++) 
		for (int j = 1; j <= n; j++)
  	 	for (int k = 1; k <= j; k++)
			 if (i + k <= d) f[k][i + k] += f[j][i] * C[j][k], g[k][i + k] += (g[j][i] + f[j][i] * min(r, k)) * C[j][k];	
	for (int i = 1; i <= n; i++) fz += g[i][d], fm += f[i][d];
	printf("%.10Lf", 1.0 * (fz / fm + r));
	return 0;
} 
```
