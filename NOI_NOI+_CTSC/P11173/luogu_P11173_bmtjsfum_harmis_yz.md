## 分析

如果 $A_{i,j}\ne 0$，那么 $i$ 向 $j$ 连一条有向边。则当 $(A^x)_{i,j}\ne 0$ 时，一定存在一条 $i$ 到 $j$ 经过 $x-1$ 条边的路径。

那么 $f(A)$ 应该是最小的正整数 $x$，使得对于任意 $(i,j)$，都不存在一条 $i$ 到 $j$ 经过 $x-1$ 条边的路径。

显然 $f(A)\ne 0$ 首先需要满足图是 DAG。那么问题变成，对于一个 DAG，记 $m$ 为其边数，$k$ 为其最长链长度（边数）。求所有 DAG 的 $(a-1)^{m}(k+1)$ 的和。

DAG 是加 $0$ 入度点的过程。定义状态函数 $f_{i,j,k}$ 表示当前最长链长度为 $i$，有 $j$ 个 $0$ 入度点（同时也是最长链起点），剩下 $k$ 个点不在图上的价值和。

考虑新加进来 $x$ 个点：$f_{i,x,k-x}\gets f_{i-1,j,k}\binom{k}{x}(a^{n-k}-a^{n-k-j})^x$。

也就是：$f_{i,x,k}=\binom{x+k}{x}\sum\limits_{j=1}^{n}(a^{n-k-x-j})^xf_{i-1,j,x+k}(a^j-1)^x$。答案为 $\sum (i+1)f_{i,j,0}$。

把 $(i+1)$ 拆到转移里，相当于在这 $(i+1)$ 个时刻里选一个时刻然后求和。那么只需要定义 $f_{i,j}$ 表示当前有 $j$ 个 $0$ 入读点，剩下 $k$ 个点的价值和，再定义 $g_{i,j}$ 为已经选定时刻的价值和。 转移为：
$$
f_{x,k}=\binom{x+k}{x}\sum\limits_{j=1}^{n}(a^{n-k-x-j})^xf_{j,x+k}(a^j-1)^x\\
g_{x,k}=f_{x,k}+\binom{x+k}{x}\sum\limits_{j=1}^{n}(a^{n-k-x-j})^xg_{j,x+k}(a^j-1)^x
$$
答案为 $\sum g_{i,0}$。时间复杂度 $O(n^3)$。

## 代码

```cpp
const int N = 605, mod = 202407031;
int n, a;
int _[N * N], __[N][N];
int C[N][N];
int f[N][N], g[N][N];

il void solve(){ 
	n = rd, a = (ull)(rd % mod);
	_[0] = 1;
	UU(i, 1, N * N) _[i] = _[i - 1] * a % mod;
	UU(i, 1, N) __[i][0] = 1;
	UU(i, 1, N) UU(j, 1, N) __[i][j] = __[i][j - 1] * (_[i] - 1 + mod) % mod;
	UU(i, 0, N){
		C[i][0] = 1;
		U(j, 1, i) C[i][j] = (C[i - 1][j] + C[i - 1][j - 1]) % mod;
	}
	D(k, n, 0){
		U(x, 1, n - k){
			if(x + k == n) f[x][k] = (f[x][k] + 1 * C[x + k][x]) % mod;
			else{
				U(j, 1, n - k - x) f[x][k] = (f[x][k] + C[x + k][x] * f[j][x + k] % mod * __[j][x] % mod * _[x * (n - k - x - j)] % mod) % mod;
			}
		}
		U(x, 1, n - k){
			g[x][k] = f[x][k];
			U(j, 1, n - k - x) g[x][k] = (g[x][k] + C[x + k][x] * g[j][x + k] % mod * __[j][x] % mod * _[x * (n - k - x - j)] % mod) % mod;
		}
	}
	int res = 0;
	U(x, 1, n) res = (res + g[x][0]) % mod;
	cout << res << "\n";
	return ;
}
```
