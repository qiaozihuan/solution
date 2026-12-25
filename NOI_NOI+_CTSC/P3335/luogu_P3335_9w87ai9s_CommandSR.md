## 题意

[link](https://www.luogu.com.cn/problem/P3335)

## 题解

手玩一下，注意到最后的局面一定形如下图这样的一个类似长城的，一个高一个低的，由 $2k+1$ 个矩形组成的形状。

```
   C
A  C   EE
A  CDDDEE    GG
A  CDDDEE    GG
ABBCDDDEEFFFFGG
ABBCDDDEEFFFFGG
```

考虑对这一堆矩形进行 dp，设 $f_{i,j,p,h}$ 表示考虑到 $(i,j)$，第 $p$ 个矩形，当前高度为 $h$ 的最大价值。

设 $g_{i,j,p,h,0/1}$ 表示考虑到 $(i,j)$，第 $p$ 个矩形，当前高度大于或小于 $h$ 的最大价值，其中最后一维为 $0$ 为大于，为 $1$ 为小于。

考虑转移，即分讨要不要新开一个矩形，不新开就从 $f$ 中转移，新开就从 $g$ 中转移。有状态转移方程：

```cpp
f[i][j][p][h] = max(f[i][j-1][p][h], g[i][j-1][p-1][h][p&1]) + s[i][j] - s[i-h][j];
g[i][j][p][h][1] = max(g[i][j][p][h-1][1], f[i][j][p][h-1]);
g[i][j][p][h][0] = max(g[i][j][p][h+1][0], f[i][j][p][h+1]);
```

其中 $p$ 对 $1$ 按位与表示奇数位前面一个要低，偶数位前面一个要高。

$sum_{i,j}$ 表示第 $j$ 列的前 $i$ 个数分数总和，统计一段纵列和就是前缀和相减。

$g$ 数组的转移思想就是前缀或后缀最大值，注意边界。

初始状态 $g_{i,j,0,h}=0$，即没有矩形的时候分数为 $0$，别的要设为 $-\infty$。

然后发现 MLE，注意到转移方程好像跟 $i$ 没关系，可以去掉。

最终答案在任意位置的 $f_{i,j,2k+1,h}$ 中。

## Code

```cpp
#include <bits/stdc++.h>
#define db double
#define ll long long
#define pc putchar
#define gc getchar
#define sz(x) ((int)x.size())
#define F(i, a, b) for (int i = (a); i <= (b); ++i)
#define D(i, a, b) for (int i = (a); i >= (b); --i)
#define TM cerr<<fabs(&Med-&Mbe)/1048576.0<<"MB "<<1.0*clock()/CLOCKS_PER_SEC*1000<<"ms\n"
using namespace std;
inline ll rd() {
	ll x = 0; bool f = 1; char ch = gc();
	while (ch < '0' || ch > '9') { if (ch == '-') f = 0; ch = gc(); }
	while (ch >= '0' && ch <= '9') x = (x << 1) + (x << 3) + (ch ^ 48), ch = gc();
	return (f ? x : (-x));
}
inline void wr(ll x) {
	if (x < 0) pc('-'), x = -x;
	if (x > 9) wr(x / 10); pc(x % 10 + '0');
}
const int N = 105, inf = 0x3f3f3f3f;
int n, m, K, ans = -inf;
int a[N][N], s[N][N], f[N][N][N], g[N][N][N][2];
int main() {
	n = rd(), m = rd(), K = rd(), K = K * 2 + 1;
	F(i, 1, n) F(j, 1, m) a[i][j] = rd(), s[i][j] = s[i-1][j] + a[i][j];
	F(p, 1, K) F(h, 1, n) f[0][p][h] = -inf, g[0][p][h][0] = g[0][p][h][1] = -inf;
	F(i, 1, n) F(j, 1, m) {
		F(p, 1, K) {
			F(h, 1, i) f[j][p][h] = max(f[j-1][p][h], g[j-1][p-1][h][p&1]) + s[i][j] - s[i-h][j];
			g[j][p][1][1] = -inf; F(h, 2, i) g[j][p][h][1] = max(g[j][p][h-1][1], f[j][p][h-1]);
			g[j][p][i][0] = -inf; D(h, i-1, 1) g[j][p][h][0] = max(g[j][p][h+1][0], f[j][p][h+1]);
		}
		F(h, 1, i) ans = max(ans, f[j][K][h]);
	}
	wr(ans), pc('\n');
	return 0;
}
```
