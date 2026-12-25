题意是要求模 $p$ 意义下 $n$ 的分拆数，即将 $n$ 分成若干个无序的数的和的方案数。

如果有 NTT 模数，我们就可以直接用分拆数的卷积做法 $O(n\log n)$ 来做。但是问题是这题没有 NTT 模数，所以 NTT 做法直接爆炸，我们要用**根号分治**。

令 $m = \sqrt{n}$。首先我们求只用不超过 $m$ 个数得到 $i$ 的方案数。

记 $f_{i,j}$ 表示用 $[1,i]$ 的数凑出 $j$ 的方案数，这就是简单的 dp，可以直接 $O(n\sqrt{n})$ 做。

$$f_{i,j} = f_{i,j-i}+f_{i-1,j}$$

注意到这些数只包括了 $[1,m)$ 的数，也就是超过 $m$ 的数都没用。

定义 $g_{i,j}$ 表示用 $i$ 个数凑出 $j$ 的方案数，但是这里要求用的数必须是大于 $m$ 的数。直接做就不好弄了，考虑要用到一个性质，就是用的数的个数不会超过 $m$ 个。

现在我们把问题变成将 $n$ 个球放入 $i$ 个盒子中，且每个盒子至少有 $m$ 个的方案数。这个问题可以用经典球盒模型的方法来做。如下。

定义 $g_{i,j}$ 表示用 $i$ 个不小于 $m$ 的数凑出 $j$ 的方案数。也就是，我们将 $j$ 个球放入 $i$ 个盒子中，且每个盒子至少有 $m$ 个球的方案数。

$$g_{i,j} = g_{i,j-i} + g_{i-1,j-m}$$

我们来解释一下。

- $g_{i,j-1}$ 表示把前面所有的盒子都再放入一个球，此时就是从 $j-i$ 变成了 $j$ 个球，盒子数不变。
- $g_{i-1,j-m}$ 表示新加入一个盒子，一开始就给他放了 $m$ 个球，那么就是从 $j-m$ 个球变成了 $j$ 个球，盒子数多 $1$。

因为 $i$ 的上界是 $m$，所以时间复杂度是 $O(n\sqrt{n})$。

现在考虑答案。一个分拆可以分成小于 $m$ 的部分和不小于 $m$ 的部分，于是就有

$$ans = \sum_{i=0}^n \sum_{j=0}^m f_{m-1,i}g_{j,n-i}$$

其中 $i$ 表示用小于 $m$ 的部分得到的和，$j$ 表示不小于 $m$ 的用了 $j$ 个。

最后时间复杂度就是 $O(n\sqrt{n})$。

```cpp
#include <bits/stdc++.h>
using namespace std;
#define ll long long
#define il inline
#define N 100005
il int rd(){
	int s = 0, w = 1;
	char ch = getchar();
	for (;ch < '0' || ch > '9'; ch = getchar()) if (ch == '-') w = -1;
	for (;ch >= '0' && ch <= '9'; ch = getchar()) s = ((s << 1) + (s << 3) + ch - '0');
	return s * w;
}
int n, P, m, f[N], g[505][N], ans;
signed main(){
	n = rd(), m = sqrt(n) + 1, P = rd(), f[0] = g[0][0] = 1;
	for (int i = 1; i < m; i++) for (int j = i; j <= n; j++) f[j] = (f[j] + f[j - i]) % P;
	for (int i = 1; i < m; i++) for (int j = i; j <= n; j++) g[i][j] = (g[i][j - i] + (j >= m ? g[i - 1][j - m] : 0)) % P;
	for (int i = 0; i <= n; i++) for (int j = 0; j < m; j++) ans = (ans + 1ll * f[i] * g[j][n - i] % P) % P;
	printf ("%d\n", ans);
	return 0;
}

```

并且，伟大的 EI 有对于分拆数的第 $3$ 中做法，时间复杂度是 $O(n\sqrt{n})$，空间复杂度 $O(n)$，实测比上述做法快了很多。更关键的是，它可以求出 $1$ 到 $n$ 所有的分拆数。以下内容为复读 [分拆数的第三种做法](https://blog.csdn.net/EI_Captain/article/details/104729572)。

我们考虑对 Ferrers 图做一条 $y=x$ 的直线，并假设它在 $h$ 的时候离开了这张图。那么我们就可以得到他的两侧都是 $\le h$ 的整数划分。因此我们可以得到分拆数的生成函数的另一种表达式。

$$\prod_{k=1} \frac{1}{1-x^k} = \sum_{h=0} x^{h^2}\Big ( \prod_{k=1}^h \frac{1}{1-x^k} \Big )^2$$

注意到 $h^2 \le n$，所以 $h$ 不超过 $\sqrt{n}$。

```cpp
#include <bits/stdc++.h>
using namespace std;
#define ll long long
#define il inline
#define N 100005
il int rd(){
	int s = 0, w = 1;
	char ch = getchar();
	for (;ch < '0' || ch > '9'; ch = getchar()) if (ch == '-') w = -1;
	for (;ch >= '0' && ch <= '9'; ch = getchar()) s = ((s << 1) + (s << 3) + ch - '0');
	return s * w;
}
int n, P, m, tmp[N], ans[N];
signed main(){
	n = rd(), m = sqrt(n) + 1, P = rd();
	ans[0] = tmp[0] = 1;
	for (int i = 1; i <= m; i++){
		for (int k = 0; k < 2; k++)
			for (int j = i; j <= n - i; j++) tmp[j] = (tmp[j] + tmp[j - i]) % P;
		for (int j = i * i; j <= n; j++) ans[j] = (ans[j] + tmp[j - i * i]) % P;
	}
	printf ("%d\n", ans[n]);
	return 0;
}

```
