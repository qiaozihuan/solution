环的旋转不好考虑，先拆成平面来看（当然下面默认左右两边对于填数要求这个约束条件是联通的）。

我们手玩一下性质，可以发现只能出现 $1,2,3$ 这三种数，且对于相邻的若干**整行**，排列方式有且仅有以下五种情况（建议自己推一推）：

- 情况一（循环节为 $1$）

```cpp
..........
2222222222
..........
```
- 情况二（循环节为 $1$）
```cpp
..........
3333333333
3333333333
..........
```
- 情况三（循环节为 $3$）
```cpp
.........
122122122
122122122
.........
```
- 情况四（循环节为 $6$）
```cpp
.........
211222222
222211211
.........
```
- 情况五（循环节为 $4$）
```cpp
........
21222122
21212121
22212221
........
```
并且，一定是情况二与情况一或三或四或五交替排列。

于是有一个 DP：我们对行 DP，设 $f_{i,j,0/1}$ 为考虑到第 $i$ 行，总循环节为 $j$，第 $i$ 行是否是情况二。这个循环节下面用的到。转移是简单的，讨论所有情况并枚举可能的前置状态即可。建议自己推一下。注意对于每一种情况，都有它的循环节种放置方式，因为上面的情况其实是可以转的。

:::info[比如情况三的三种放置方式]

```cpp
.........
122122122
122122122
......... 
```
```cpp
.........
221221221
221221221
.........
```
```cpp
.........
212212212
212212212
.........
```
:::

:::info[如果你还是不会推 DP 式]
- 情况一：

$$
f_{i,j,0} \leftarrow f_{i - 1,j,1}
$$
- 情况二：

$$
f_{i,j,1} \leftarrow f_{i - 2,j,0}
$$
- 情况三：

$$
f_{i,j,0} \leftarrow \sum_{ \operatorname{lcm}(k, 3) = j} 3 \times f_{i-2,k,1}
$$
- 情况四：

$$
f_{i,j,0} \leftarrow \sum_{ \operatorname{lcm}(k, 6) = j} 6 \times f_{i-2,k,1}
$$
- 情况五：

$$
f_{i,j,0} \leftarrow \sum_{ \operatorname{lcm}(k, 4) = j} 4 \times f_{i-3,k,1}
$$
:::

现在变成了环，考虑运用 Burnside 定理进行去重。枚举所有置换，对于置换 $g_i$ 表示转 $i$ 圈，我们发现当总循环节为 $i$ 的因数时的状态都是不动点，对这样的不动点计数即可。最后除以置换总数 $C$ 即可得到答案。

具体可以看看代码。

:::success[CODE]
```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int maxn = 105, mod = 1e+9 + 7;
int T, n, m;
int f[maxn][13][2], a[6], b[6] = {1, 2, 3, 4, 6, 12};
inline int lcm(int x, int y) {
	return x * y / __gcd(x, y);
}
inline int qpow(int x, int y) {
	int res = 1;
	while (y) {
		if (y & 1) res = res * x % mod;
		x = x * x % mod;
		y >>= 1;
	}
	return res;
}
inline void GOGOGO(int _) {
	cin >> n >> m;
	memset(f, 0, sizeof(f));
	f[0][1][0] = f[0][1][1] = 1;
	int N = 0;
	for (int i = 0; i < 6; i++) {
		if (m % b[i] == 0) a[N++] = b[i];
	}
	for (int i = 1; i <= n; i++) {
		for (int x = 0; x < N; x++) {
			int j = a[x];
			f[i][j][0] += f[i - 1][j][1];
			if (i >= 2) {
				f[i][j][1] += f[i - 2][j][0];
				for (int y = 0; y <= x; y++) {
					int k = a[y];
					if (lcm(k, 6) == j) f[i][j][0] += 6 * f[i - 2][k][1] % mod;
					if (lcm(k, 3) == j) f[i][j][0] += 3 * f[i - 2][k][1] % mod;
					if (i >= 3 && lcm(k, 4) == j) f[i][j][0] += 4 * f[i - 3][k][1] % mod;
				}
			}
			f[i][j][0] %= mod;
			f[i][j][1] %= mod;
		}
	}
	int ans = 0;
	for (int i = 0; i < m; i++) {
		for (int x = 0; x < N; x++) {
			int j = a[x];
			if (i % j == 0) ans = (ans + f[n][j][0] + f[n][j][1]) % mod;
		}
	}
	cout << "Case #" << _ << ": " << ans * qpow(m, mod - 2) % mod << '\n';
}
signed main() {
	ios::sync_with_stdio(0);
	cin.tie(0);
	cout.tie(0);
	cin >> T;
	for (int _ = 1; _ <= T; _++) GOGOGO(_);
	return 0;
}
```

:::

欢迎找错，欢迎 hack。
