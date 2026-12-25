> 手玩一下，发现不合法的情况大致长的像是选择的点构成了环（回路）。且行与行、列与列之间互不影响。

建左边 $n$ 个点代表行、右边 $m$ 个点代表列的 **有向二分图**，每次 $(x,y,R)$ 就将 $x$ 连向 $y$，每次 $(y,x,C)$ 就将 $y$ 连向 $x$。

此时图的合法条件是**每个点出度为 $1$** 且 **无环**。同时，根据已有判定条件，易得 $k$ 最大为 $n+m-1$，此时图是一棵**内向树**。

现在问题变成了内向树计数，考虑用 Matrix-Tree 定理计算。暴力做是 $O(nm(n+m)^3)$ 的。观察此时构建的矩阵，发现其具有良好的性质：
* 右上角有一个 $n\times m$ 的 $1$ 矩阵
* 左下角有一个 $m\times n$ 的 $1$ 矩阵
* 其余全 $0$

此时任选一个根节点，得到的值都是 $n^{m-1}m^{n-1}$。乘上根节点个数，最终答案就是
$$
(n+m)n^{m-1}m^{n-1}
$$

```cpp
#include <bits/stdc++.h>
#define FL(i, a, b) for (int i = (a); i <= (b); ++i)
#define FR(i, a, b) for (int i = (a); i >= (b); --i)
using namespace std;
typedef long long ll;
const int N = 310;
const int MOD = 998244353;
int n, m, pw[N][N];
int main() {
	FL(i, 1, N - 1) {
		pw[i][0] = 1;
		FL(j, 1, N - 1) {
			pw[i][j] = (ll)pw[i][j - 1] * i % MOD;
		}
	}
	scanf("%d %d", &n, &m);
	FL(i, 1, n) {
		FL(j, 1, m) {
			int ans = ll(i + j) * pw[i][j - 1] % MOD * pw[j][i - 1] % MOD;
			printf("%d%c", ans, " \n"[j == m]);
		}
	}
	return 0;
}
```
