这是一道好题。注意到出题人出这题时仅有六年级，不得不说出题人非常厉害。

## Solution

类似 P9140 的思路（实际上这题先于 P9140），先全部取 $m^2$，然后将若干个 $m^2$ 替换为别的平方数。设 $g_i$ 表示假定选择的 $m^2$ 不会替换完的情况下，额外得到 $i$ 的和需要的最小个数，转移是转圈。

根据那题的结论，$n>m^4$ 时答案为 $\lfloor\frac{n}{m^2}\rfloor+g_{n\bmod m^2}$，否则跑一个 DP 求解。复杂度 $\mathcal O(m^5+q)$。

关键的观察：根据拉格朗日四平方和定理，任何可能得到的和都可以通过不超过 $4$ 个数得到。

那么设 $f_{i,j}$（其中 $j\in[0,4]$）表示选择 $j$ 个数替换得到 $i$ 的和，最少选取几个 $m$。注意转移的时候如果 $j$ 不变则 $i$ 必定减小，因此转移的图是 DAG，可以直接递推。复杂度 $\mathcal O(m^3+q)$。

:::success[参考代码]
```cpp
#include <bits/stdc++.h>
#define REP(i, l, r) for (int i = (l); i <= (r); ++ i)
#define DEP(i, r, l) for (int i = (r); i >= (l); -- i)
#define mems(x, v) memset((x), (v), sizeof(x))
using namespace std;
typedef long long LL;
const int N = 1e6 + 5;
LL t, n, q, m, x, y, z, f[4][N];
void ckmn(LL &x, LL y) { (x > y) && (x = y); }
int main() {
	cin >> t;
	while (t --) {
		cin >> n >> q, m = n * n;
		mems(f, 0x3f), f[0][0] = 0;
		REP(i, 0, 3) REP(x, 0, n) DEP(j, m - 1, 0) {
			int k = j + x * x;
			if (k >= m) ckmn(f[i][k - m], f[i][j] + 1);
			else if (i < 3) ckmn(f[i + 1][k], f[i][j]);
		}
		REP(t, 1, q) {
			cin >> x, y = x / m, z = 0;
			while (z < 4 && f[z][x - y * m] > y) z ++;
			cout << y + z << '\n';
		}
	}
	return 0;
}
```
:::
