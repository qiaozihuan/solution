## Luogu P5664 Emiya 家今天的饭 [Link](https://www.luogu.com.cn/problem/P5664)

### 简要题意：

给定 $n\le10^2,m\le2\times10^3$ 和 $n\times m$ 的矩阵，横行纵列分别表示不同的烹饪方法和主要食材，矩阵上每个数表示会做的不同主菜。对于不同的做菜方案有以下限制：

- 每个方案至少有一道菜；
- 每个烹饪方法互不相同；
- 每个菜品数量为 $k$ 的方案每种主要食材不超过 $\lfloor\frac k2\rfloor$ 个。

求方案数，对 $998244353$ 取模。

### 思路：

先理解题意，菜品数 $k$ 应该不超过 $n$ 且不小于 $2$。对于每个格子的菜，选择了那么同一行的其它菜就不能选了，所以转移时同一行的菜属于同一个过程，根据加法原理可以加起来作为一个整体记为 $sum_i$。发现第三个限制很棘手，菜的数量要分开考虑，每一列的状态也要分开考虑，这样的时间和空间是难以接受的。考虑容斥，拿所有的方案数减去不合法的方案数。

满足限制一二的所有方案：对于每一行的菜品，包括不取一共有 $sum_i+1$ 种情况，根据乘法原理有 $\prod_{i=1}^n(sum_i+1)-1$，其中减去的 $1$ 的是每一行都不取的情况（第一条限制）。

不合法方案：由于要违反第三限制，我们需要某些列选择的菜品数大于 $\lfloor\frac k2\rfloor$。然而这样的列如果存在那么有且仅会只有这一列，因为其它列的菜品数之和小于 $\lfloor\frac k2\rfloor$。不妨枚举单独的一列 $t$ 选择的菜品数为 $k'$。为了转移的方便，我们考虑前 $i$ 行其他列选 $j$ 个。那么我考虑对于 $f_{i,j,k'}$ 的转移方程：首先，对于在 $i$ 行中选一种菜，如果选第 $t$ 列，产生的方案数为 $f_{i-1,j,k'-1}\times a_{i,t}$，接着，对于不选 $t$ 列的情况，产生的方案数为 $f_{i-1,j-1,k'}\times(sum_i-a_{i,t})$，最后，如果不在第 $i$ 行选菜，继承先前的方案数 $f_{i-1,j,k'}$。即有转移方程：

$$
f_{i,j,k'}=f_{i-1,j,k'-1}\times a_{i,t}+f_{i-1,j-1,k'}\times(sum_i-a_{i,t})+f_{i-1,j,k'}
$$

实现时要枚举 $t,i,j,k'$，最后在总方案数中把 $k'>j$ 的 $f_{i,j,k'}$ 减掉就是合法的方案数。

复杂度达到 $O(mn^3)$。这对于大部分测试点来说足够，但是无法通过全部数据。

### 优化：

考虑到 $j,k'$ 是我们为了找到不合法方案数的指标，实际上只与它们的相对大小有关，而与其具体的值无关。不妨令 $j'=k'-j$，再将值域整体向右平移 $n$ 处理掉负指标。一一对应上文的三种情况，产生方案数分别有 $f_{i-1,j'-1}\times a_{i,t}$、$f_{i-1,j'+1}\times(sum_i-a_{i,t})$、$f_{i-1,j'}$。即有新的转移方程：

$$
f_{i,j'}=f_{i-1,j'-1}\times a_{i,t}+f_{i-1,j'+1}\times(sum_i-a_{i,t})+f_{i-1,j'}
$$

现在实现时只需要枚举 $t,i,j'$ 三个指标，总方案数减去 $1\le j'\le n$ 的 $f_{i,j'+n}$ 即为答案。复杂度 $O(mn^2)$。可以通过所有数据。

### AC 代码：

```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll; 

const int maxn = 1e2 + 10, maxm = 2e3 + 10, mo = 998244353;
int n, m, a[maxn][maxm];
ll s = 1, sum[maxn], f[maxn][maxn << 1];

int main() {
	ios :: sync_with_stdio(false); cin.tie(0); cout.tie(0);
	cin >> n >> m;
	for(int i = 1; i <= n; i++) {
		for(int j = 1; j <= m; j++) {
			cin >> a[i][j]; 
			(sum[i] += a[i][j]) %= mo;
		}
		s = 1ll * s * (sum[i] + 1) % mo;
	}
	(s += mo - 1) %= mo;
	
	for(int t = 1; t <= m; t++) {
		f[0][n] = 1;
		for(int i = 1; i <= n; i++) {
			for(int j = n - i; j <= n + i; j++) {
				f[i][j] = f[i - 1][j];
				(f[i][j] += 1ll * f[i - 1][j - 1] * a[i][t] % mo) %= mo;
				(f[i][j] += 1ll * f[i - 1][j + 1] * (sum[i] - a[i][t]) % mo) %= mo;
			}
		}
		
		for(int j = 1; j <= n; j++) {
			(s += mo - f[n][j + n]) %= mo;
		}
		memset(f, 0, sizeof f);
	}
	
	cout << s;
}
