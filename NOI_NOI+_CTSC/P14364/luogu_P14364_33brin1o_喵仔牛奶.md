## Solution

考虑枚举每个人是否录用，求有多少排列满足。设 $a_i$ 表示 $i$ 有没有录用，$b_i$ 表示 $[1,i)$ 有几个人没有录用，那么限制即为：
- 若 $s_i=0$，则 $a_i=0$；
- 若 $s_i=1$ 且 $a_i=0$，则 $c_i\le b_i$；
- 若 $s_i=1$ 且 $a_i=1$，则 $c_i>b_i$；

这是一个有上限也有下限的排列计算，钦定若干下限不满足，则变为只有上限的问题。只有上限的问题显然是把每个点的上限求出来从小到大排列，然后答案即为 $\prod_{i=1}^n(p_i-i+1)$（其中 $p_i$ 是 $i$ 的上限）。

由于 $b_i$ 不降，从前往后自动排好了序。直接考虑 DP，设 $f_{i,j,k}$ 表示填了 $[1,i]$ 的 $a_i$，$b_i=j$，上限总共有 $k$ 个（包括上限和钦定不合法的下限）的贡献和。

刷表法转移，设 $d_i=\sum[c_j\le i]$，$f_{i-1,j,k}$ 的转移如下：
- 若 $s_i=0$：
  - 只能填 $a_i=0$，$f_{i,j+1,k}\gets f_{i-1,j,k}$；
- 若 $s_i=1$：
  - 填 $a_i=0$：贡献 $f_{i,j+1,k+1}\gets f_{i-1,j,k}\times(d_j-k)$；
  - 填 $a_i=1$ 且不钦定：贡献 $f_{i,j,k}\gets f_{i-1,j,k}$；
  - 填 $a_i=1$ 且钦定：贡献 $f_{i,j,k+1}\gets -f_{i-1,j,k}\times(d_j-k)$；

答案即为 $\sum_{i=0}^{n-m}\sum_{j=0}^{n}f_{n,i,j}(n-j)!$，乘阶乘是把没有上限的位置的上限当做 $n$ 算入贡献。

复杂度 $\mathcal O(n^3)$。

## Code

赛后重写的的代码。

```cpp
#include <bits/stdc++.h>
#define REP(i, l, r) for (int i = (l); i <= (r); ++ i)
#define DEP(i, r, l) for (int i = (r); i >= (l); -- i)
#define CUP(i, l, r) for (int i = (l); i < (r); ++ i)
#define CDW(i, r, l) for (int i = (r) - 1; i >= (l); -- i)
#define fi first
#define se second
#define pb emplace_back
#define mems(x, v) memset((x), (v), sizeof(x))
#define memc(x, y) memcpy((x), (y), sizeof(x))
#define SZ(x) (int)(x).size()
#define ALL(x) (x).begin(), (x).end()
#define ppc(x) __builtin_popcount(x)
using namespace std;
namespace math { ... } // 数数板子
namespace Milkcat {
	using namespace math::Z;
	typedef long long LL;
	typedef pair<LL, LL> pii;
	const int N = 505;
	int n, m, x, c[N]; char s[N]; MI rs, f[N][N], g[N][N];
	int main() {
		cin >> n >> m;
		REP(i, 1, n) cin >> s[i];
		REP(i, 1, n) cin >> x, c[x] ++;
		REP(i, 1, n) c[i] += c[i - 1];
		f[0][0] = 1, C.init(n); // C.init(n) 是数数板子中的预处理阶乘
		REP(i, 1, n) {
			REP(j, 0, i) REP(k, 0, i) {
				if (f[j][k] == 0) continue;
				if (s[i] == '1') {
					g[j + 1][k + 1] += f[j][k] * (c[j] - k);
					g[j][k] += f[j][k];
					g[j][k + 1] -= f[j][k] * (c[j] - k);
				} else {
					g[j + 1][k] += f[j][k];
				}
			}
			memc(f, g), mems(g, 0);
		}
		REP(i, 0, n - m) REP(j, 0, n)
			rs += f[i][j] * fac(n - j); // fac(n-j) 是 (n-j)!
		cout << rs << '\n';
		return 0;
	}
}
int main() {
	cin.tie(0)->sync_with_stdio(0);
	int T = 1;
	while (T --) Milkcat::main();
	return 0;
}
```
