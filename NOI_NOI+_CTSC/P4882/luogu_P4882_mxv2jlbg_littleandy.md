[P4882 lty loves 96！](https://www.luogu.com.cn/problem/P4882)

求出 $n$ 位数的，$6$ 和 $9$ 总个数至少为 $m$ 的，并且满足额外条件的数的个数。

因为数据范围极小，考虑使用数位 DP。

我们设 $f_{i,j,a,b,lim}$ 表示目前考虑到第 $i$ 位，$6$ 和 $9$ 的总个数恰好为 $j$，并且倒数第一位是 $a$，倒数第二位是 $b$，并且是否已经满足额外条件的方案数。转移细节见代码。

但是这个题竟然没有取模，并且如果 $n=50$，$m=0$ 的话答案很接近 $10^{50}$，所以要写高精度。

然而直接存 $50\times50\times10\times10\times2\times50$ 个 ``int`` 类型变量会被卡空间。又注意到值域显然是 $0$ 到 $9$，所以将 ``int`` 换成 ``char`` 即可通过。

我没有使用记忆化搜索。

```cpp
#include <bits/stdc++.h>
using namespace std;
const int N = 55;
struct big {
	char a[N], n; // a < 10 n <= 50 可以用 char 存节省 4 倍空间
	big() {memset(a, 0, sizeof a), n = 0;}
	big operator + (const big &num) const {
		big res;
		int cry = 0;
		res.n = max(n, num.n);
		for (int i = 1; i <= res.n; i++) {
			int t = cry + a[i] + num.a[i];
			res.a[i] = t % 10, cry = t / 10;
		}
		if (cry) res.a[++res.n] = cry;
		return res;
	}
} f[N][N][10][10][2];
char skibidi[10][10][10];
inline int _69(int x) {return x == 6 || x == 9;}
inline bool check(int a, int b, int c) { // 额外条件
	if (~skibidi[a][b][c]) return skibidi[a][b][c];
	if (_69(a + b + c)) return skibidi[a][b][c] = 1;
	if (c && _69((a * a + b * b) % c)) return skibidi[a][b][c] = 1;
	return skibidi[a][b][c] = 0;
}
int main() {
	int n, m;
	scanf("%d%d", &n, &m);
	f[0][0][0][0][0].n = 1;
	f[0][0][0][0][0].a[1] = 1; // 初始化 f[0][0][0][0][0] = 1
	memset(skibidi, -1, sizeof skibidi);
	for (int i = 1; i <= n; i++)
		for (int j = 0; j <= n; j++)
			for (int l1 = 0; l1 < 10; l1++)
				for (int l2 = 0; l2 < 10; l2++)
					for (int l3 = 0; l3 < 10; l3++) {
						if (!j && _69(l1)) continue;
						if (check(l1, l2, l3) && i >= 3) // 注意位数至少得是 3 才有可能合法
							f[i][j][l1][l2][1] = f[i][j][l1][l2][1] + f[i - 1][j - _69(l1)][l2][l3][0],
							f[i][j][l1][l2][1] = f[i][j][l1][l2][1] + f[i - 1][j - _69(l1)][l2][l3][1];
						else
							f[i][j][l1][l2][1] = f[i][j][l1][l2][1] + f[i - 1][j - _69(l1)][l2][l3][1],
							f[i][j][l1][l2][0] = f[i][j][l1][l2][0] + f[i - 1][j - _69(l1)][l2][l3][0];
					}
	big ans;
	for (int i = m; i <= n; i++)
		for (int l1 = 1; l1 < 10; l1++) // 不要造成前导 0
			for (int l2 = 0; l2 < 10; l2++)
				ans = ans + f[n][i][l1][l2][1];
	for (int i = ans.n; i; i--)
		putchar(ans.a[i] + '0');
	if (!ans.n) putchar('0'); // 如果是空也要输出，不然会 90 分
	return 0;
}
```
