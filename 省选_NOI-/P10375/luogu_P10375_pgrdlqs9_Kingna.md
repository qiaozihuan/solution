考虑一个可删除区间包含另一个小的可删除区间，那么只保留最大的。而且一个区间如果可删除，一定满足 `a....ab....b....z.....z` 的形式。

考虑一个数加入但是无效的情况：`a.....ab`，此时如果加入 $c$，想要可删除，则必须加入 $a$ 或 $b$，则意味着 $c$ 被覆盖了。此时情况可以概括为：原序列不能被删除，然后加入了一个不能使原序列被删除的字符。

则可以定义 dp 为 $f_{i,j,k}$ 表示前 $i$ 个字符，可以加入 $j$ 个字符使得序列可以完全删除，$k=0/1$ 表示当前是否能够删除。

则转移有：

* $f_{i+1,j,1}=f_{i,j,1}\times j$
* $f_{i+1,j+1,0}=f_{i,j,1}\times (m-j)$
* $f_{i+1,j,1}=f_{i,j,0}\times j$
* $f_{i+1,j,0}=f_{i,j,0}\times (m-j)$。此情况就是加入但无效果。

```cpp
#include <bits/stdc++.h>
using namespace std;

#define PII pair<int, int>
#define _for(i, a, b) for (int i = (a); i <= (b); i++)
#define _pfor(i, a, b) for (int i = (a); i >= (b); i--)
#define int long long

const int N = 3005, mod = 1e9 + 7;
int n, m, f[N][N][2], res;

signed main() {
	cin >> n >> m;
	f[0][0][1] = 1;
	_for(i, 0, n - 1) {
		_for(j, 0, i) {
			f[i + 1][j][1] = (f[i + 1][j][1] + f[i][j][1] * j % mod) % mod;
			f[i + 1][j + 1][0] = (f[i + 1][j + 1][0] + f[i][j][1] * (m - j) % mod) % mod;
			f[i + 1][j][1] = (f[i + 1][j][1] + f[i][j][0] * j % mod) % mod;
			f[i + 1][j][0] = (f[i + 1][j][0] + f[i][j][0] * (m - j) % mod) % mod;
		}
	}
	_for(i, 0, n) res = (res + f[n][i][1]) % mod;
	cout << res << endl; 
}
```
