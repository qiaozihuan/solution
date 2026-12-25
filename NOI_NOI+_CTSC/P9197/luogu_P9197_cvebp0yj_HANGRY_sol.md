先考虑一下 $O(n^2\sum\limits a_i)$ 的做法：

我们为了处理掉绝对值号，直接将 $A_i$ 从小到大排序。

如果我们不进行连续段合并，就是说只考虑往两端加的情况，显然是一个钩子状的。

图：

![](https://cdn.luogu.com.cn/upload/image_hosting/diz5oy8p.png)

然后我们对于这样的段来说，其答案显然为 $left + right - 2 \times mid$。

（$left$ 指最左端值，$right$ 指最右段值，$mid$ 指中间段最小的那个数）。

然后如果两个钩子合并的话，图：

![](https://cdn.luogu.com.cn/upload/image_hosting/grejzofz.png)

我们就发现中间那个最高的变成左右两个的左端或右端。

那总答案的 $\Delta$ 为 $2 \times new - left_{right} - right_{left}$。

我们发现只要不是最左端或最右端，那么都会经历一个这样的过程，因此在我们 DP 的时候，只将区间最左和区间最右的特殊考虑。

具体的，设 $dp_{i , j , k , d}$ 表示前 $i$ 个，$j$ 段，答案为 $k$，拥有 $d$ 个端点（$1$ 或 $n$）。

那如果是合并段：

$$dp_{i , j , k , d} = dp_{i - 1 , j + 1 , k - 2 \times a_i , d} \times j$$

至于为什么从 $k-2 \times a_i$ 转移来，就是为了上图中可能的减法（我们不知道那俩数是啥）准备的，非极端点不加入转移。

若是新加段且不为端点：

$$dp_{i , j , k , d} = dp_{i - 1 , j - 1 , k + 2 \times a_i , d} \times j$$

$a_i$ 将是 $a_i$ 所在钩子的最小值（上面不是算出 $-2mid$ 吗）。

若是新加段并是端点：

$$dp_{i , j , k , d} = dp_{i - 1 , j - 1 , k + a_i , d - 1} \times(2 - d + 1)$$

端点只有左右两种情况了吧，为什么从 $k + a_i$ 转移来是因为其与某个 $left$ 或 $right$ 重合，需特殊处理。

若是并在某段两边，且不为端点：

$$dp_{i , j , k , d} = dp_{i - 1 , j , k , d} \times (2j - d)$$

若是并在某段两边，且为端点：

$$dp_{i , j , k , d} = dp_{i - 1 , j , k + a_i , d - 1} \times (2 - d + 1)$$

然后我们发现这个 DP 第三维是要处理到 $\sum a_i$ 的，因为既有加又有减。

所以时间复杂度是 $O(n^2 \sum a_i)$ 的，寄了。

然后考虑一下优化哈，有这么个东西叫提前处理答案。

对于一个差分 $a_{i + 1} - a_i$ 他的贡献。

我们发现对于 $a_i - a_j (i > j)$ 来说，我们知道这个：

$$a_i - a_j  = \sum_{k = j + 1}^{i}a_k - a_{k - 1}$$

那么只有左右 $i < k \le j$ 时 $a_k - a_{k - 1}$ 才被计算。

那么就是说在当 $a_{i + 1}$ 加入时：

现在共有 $j$ 个段吧，那么这 $j$ 个段里每个数都是小于 $a_{i + 1}$ 的。

那么加入 $a_{i + 1}$ 以后，很多数并在了 $j$ 个段的左右两端。

假设段 $k$ 在左端未处理 $a_{i + 1}$ 前数为 $x$ , 第一个在处理完 $a_{i + 1}$ 后数为 $y$。

显然 $y > a_{i + 1} > x$。 

那么 $y - x$ 的值就有 $a_{i + 1} - a_i$ 的一份贡献。

再往后，新并在 $y$ 左的值就不满足条件了。同理，$k$ 右端第一个新并上的值一样，所有端包括 $a_{i + 1}$ 所处的端也一样。

那么我们就发现共有 $2\times j$ 个位置是符合条件的，是能被贡献上的。当然还要考虑左右极端点，设已有个数为 $d$, 所以本差分贡献为 $(2\times j - d) \times (a_{i + 1} - a_i)$（$j$ 是处理前的段的数量）。

然后就可以得到式子了。DP 设计不变，只要将所有的 $k$ 加减什么数全部改成 $k_2 =(2\times j - d) \times (a_{i + 1} - a_i)$ 就可以了。

如果目前的 $k_2$ 超过 $L$ 直接不算弃了就行，时间复杂度 $O(n^2L)$。

```cpp
#include <bits/stdc++.h>
using namespace std ; 
typedef long long ll ; 
const int N = 101 ; 
const int M = 1010 ; 
const int mod = 1e9 + 7 ; 

int n , m , a[N] ; 
int dp[N][N][M][3] ; 

signed main() {
	ios :: sync_with_stdio(0) , cin.tie(0) , cout.tie(0) ; 
	cin >> n >> m ; 

	if (n == 1) { // 特判 n = 1
		cout << 1 ; return 0 ; 
	}

	for (int i = 1 ; i <= n ; ++ i) cin >> a[i] ; 

	stable_sort(a + 1 , a + n + 1) ; 
	dp[0][0][0][0] = 1 ; 

	for (int i = 0 ; i < n ; ++ i) {
		for (int j = 0 ; j <= i ; ++ j) {
			for (int k = 0 ; k <= m ; ++ k) {
				for (int d = 0 ; d <= 2 ; ++ d) {
					ll k2 = 1ll * (2 * j - d) * (a[i + 1] - a[i]) + 1ll * k ; 
					if (k2 > m || k2 < 0) continue ; 
					if (!dp[i][j][k][d]) continue ; 

					if (j >= 2) dp[i + 1][j - 1][k2][d] = (1ll * dp[i + 1][j - 1][k2][d] + 1ll * dp[i][j][k][d] * (j - 1)) % mod ; // 合并两个区间
					if (j >= 1) dp[i + 1][j][k2][d] = (1ll * dp[i + 1][j][k2][d] + 1ll * dp[i][j][k][d] * (2 * j - d)) % mod ; // 并在一个区间左右且不为端点
					dp[i + 1][j + 1][k2][d] = (1ll * dp[i + 1][j + 1][k2][d] + 1ll * dp[i][j][k][d] * (j + 1 - d)) % mod ; // 重开一个且不为端点
					
					if (d < 2 && j >= 1) dp[i + 1][j][k2][d + 1] = (1ll * dp[i + 1][j][k2][d + 1] + 1ll * dp[i][j][k][d] * (2 - d)) % mod ; //  并在一个区间左右且为端点
					if (d < 2) dp[i + 1][j + 1][k2][d + 1] = (1ll * dp[i + 1][j + 1][k2][d + 1] + 1ll * dp[i][j][k][d] * (2 - d)) % mod ; // 重开一个且为端点
				}
			}
		}
	}

	ll ans = 0 ; 

	for (int i = 0 ; i <= m ; ++ i) {
		ans = (ans + 1ll * dp[n][1][i][2]) % mod ; 
	}

	cout << ans ; 
}
```
