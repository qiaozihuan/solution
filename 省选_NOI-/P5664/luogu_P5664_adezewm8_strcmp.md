这题其实放到今天已经是典题了。

首先每种主要食材最多出现 $\lfloor \frac{k}{2} \rfloor$ 次，这很难不让人想到我们去钦定一道菜它是出现超过 $\lfloor \frac{k}{2} \rfloor$ 次的，然后用总方案减去这个不合法的方案。

一旦我们钦定了一道菜出现超过 $\lfloor \frac{k}{2} \rfloor$ 次（也就是出现了不少于 $\lceil \frac{k}{2} \rceil$ 次），那么剩下的菜自然要出现小于等于 $\lfloor \frac{k}{2} \rfloor$ 次。

于是有一个 naive 的 dp 就是枚举 $x$，设一个 $f_{i,\,j,\,k}$ 代表前 $i$ 行 $x$ 出现了 $j$ 次且其它菜出现了 $k$ 次的方案数。

这是显然可以转移的，但是没做完，因为我们的复杂度是 $\Theta(n^3m)$，过不了。

发现有很多状态可以合并起来，于是考虑差值 dp，设 $f_{i,\,j}$ 代表前 $i$ 行 $x$ 出现次数减去其它菜出现次数等于 $j$ 的方案数。

于是有：

$$
f_{i,\,j} \leftarrow f_{i - 1,\,j} + f_{i - 1,\,j - 1} \times a_{i,\,x} + f_{i - 1,\,j + 1} \times (s_i - a_{i,\,x})
$$

其中 $s_i = \sum\limits_{j = 1}^{m} a_{i,\,j}$。

时间复杂度 $\Theta(n^2m)$，可以通过。

```cpp
#include<bits/stdc++.h>
#define X first
#define Y second
#define pb push_back
#define rep(i, a, b) for (int i = a; i <= b; i++)
using namespace std;
typedef long long int ll;
using pii = pair<int, int>;
using iter = multiset<ll>::iterator;
constexpr int maxn = 4e5 + 10, mod = 998244353;
int n, m; ll a[105][2005], s[105], g[105][305], f[105][305], sum = 0, ans = 1;
int main() {
	scanf("%d%d", &n, &m); f[0][0] = 1;
	for (int i = 1; i <= n; i++) {
		for (int j = 1; j <= m; j++) scanf("%lld", &a[i][j]), s[i] = (s[i] + a[i][j]) % mod;
		ans = ans * (s[i] + 1) % mod;
	}
	ans = (ans + mod - 1) % mod;
	//cout << ans << "\n";
	for (int i = 1; i <= m; i++) {
		memset(f, 0, sizeof(f)); f[0][105] = 1;
		for (int j = 1; j <= n; j++) {
			for (int k = -102; k <= 102; k++) {
				f[j][k + 105] = (f[j - 1][k + 105] + f[j - 1][k + 104] * a[j][i] % mod + f[j - 1][k + 106] * (s[j] - a[j][i] + mod) % mod) % mod;
			}
		}
		for (int k = 106; k <= 206; k++) ans = (ans - f[n][k] + mod) % mod;
	}
	printf("%lld\n", ans);
    return 0;
}
```
