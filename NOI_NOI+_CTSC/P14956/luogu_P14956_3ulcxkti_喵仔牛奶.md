这不是我们 CF1093F 吗？

## Solution

> 要刻画极长同色连续段长度 $<k$，施容斥，钦定若干连续段，然后贡献的系数为这些连续段长度的容斥系数的乘积。
>
> 考虑怎么求容斥系数。设容斥系数的生成函数为 $F(x)$，则：
> $$\frac{1}{1-F(x)}=\frac{1-x^k}{1-x}\Longrightarrow F(x)=\frac{x-x^k}{1-x^k}$$
>
> 因此若 $n\bmod k=1$，系数为 $1$；若 $n\bmod k=0$，系数为 $-1$；否则系数为 $0$。
:::epigraph[[题解：P14599 CF1093F 加强版](https://www.luogu.com.cn/article/fol9whay)]
:::

对于这个题，直接容斥，将每种颜色划分为若干连续段，然后组合起来的方案数是多重集排列。

设 $f_{i,j}$ 表示将 $j$ 个字符分 $i$ 段的系数乘积和，显然有：
$$f_{i,j}=f_{i-1,j-1}+f_{i,j-k}-f_{i-1,j-k}$$

接下来多重集排列跑一个背包即可。设 $m=\sum a_i$，复杂度 $\mathcal O(m^2)$。

## Code

```cpp
#include <bits/stdc++.h>
#define REP(i, l, r) for (int i = (l); i <= (r); ++ i)
#define DEP(i, r, l) for (int i = (r); i >= (l); -- i)
#define CUP(i, l, r) for (int i = (l); i < (r); ++ i)
#define fi first
#define se second
#define pb emplace_back
#define mems(x, v) memset((x), (v), sizeof(x))
#define memc(x, y) memcpy((x), (y), sizeof(x))
#define SZ(x) (int)(x).size()
#define ALL(x) (x).begin(), (x).end()
#define ppc(x) __builtin_popcount(x)
using namespace std;
namespace math { ... }
namespace Milkcat {
	using namespace math::Z;
	typedef long long LL;
	typedef pair<LL, LL> pii;
	const int N = 5005;
	int n, m, k, a[N]; MI rs, f[N][N], g[N][N];
	int main() {
		cin >> n >> k;
		REP(i, 1, n) cin >> a[i], m += a[i];
		f[0][0] = g[0][0] = 1, C.init(m);
		REP(i, 1, m) REP(j, 1, m) {
			f[i][j] = f[i - 1][j - 1];
			if (j >= k) f[i][j] += f[i][j - k] - f[i - 1][j - k];
		}
		REP(i, 1, n) REP(x, 1, a[i]) REP(j, x, m)
			g[i][j] += g[i - 1][j - x] * ifc(x) * f[x][a[i]];
		REP(i, 1, m) rs += g[n][i] * fac(i);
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
