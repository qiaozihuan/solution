矩阵树定理板子。

本题的答案即为总生成树权值乘积之和，除以生成树数量。这是由于，每一种生成树的概率是均等的。

::::info[为什么？]
考虑在边集中选出 $n-1$ 条边，那么总共有 $\binom{m}{n-1}$ 种选法。这些选法的概率显然是相等的，于是各种合法情况的出现概率也是相等的。
::::

假如你不会矩阵树定理，这里是一些讲解。

::::info[矩阵树定理]
> 给定一个无向图 $G$，求其生成树个数。

矩阵树定理如下：构造这个图的基尔霍夫矩阵，其前 $n-1$ 行，$n-1$ 列行列式即为生成树个数。证明较为复杂，如果想要了解请自行前往[【模板】矩阵树定理](https://www.luogu.com.cn/problem/P6178)题解区学习。

:::info[基尔霍夫矩阵是什么？]
假设这个图的邻接矩阵为 $A$，度数矩阵为 $D$，那么这个图的基尔霍夫矩阵 $K=D-A$。

比如这个图：有三条边，分别为 $(1,2),(1,3),(2,3)$，那么其邻接矩阵：

$$A=\begin{bmatrix}0 & 1 & 1 \\ 1 & 0 & 1 \\ 1 & 1 & 0\end{bmatrix}$$

其度数矩阵：

$$D=\begin{bmatrix}2 & 0 & 0 \\ 0 & 2 & 0 \\ 0 & 0 & 2\end{bmatrix}$$

则基尔霍夫矩阵为下面的矩阵：

$$K=D-A=\begin{bmatrix}2 & -1 & -1 \\ -1 & 2 & -1 \\ -1 & -1 & 2\end{bmatrix}$$

也就是说我们需要求解 $\begin{bmatrix}2 & -1 \\ -1 & 2\end{bmatrix}$ 的行列式。
:::

:::info[行列式怎么求？]
一个矩阵的行列式定义如下：

$$\det(A)=\sum_{p}(-1)^{\tau(p)}\prod A_{i,p_i}$$

其中 $\det$ 为行列式函数，$p$ 表示 $1\sim n$ 的一个排列，$\tau(p)$ 表示 $p$ 的逆序对个数。

直接做是 $O(n\times n!)$ 的，复杂度太高。但是，行列式有一些巧妙的性质，可以让我们简化问题，加速计算。

- 交换行列式的两行或者两列，行列式变号。
  - 证明如下：注意到交换两行必定会导致排列的逆序对奇偶性变化，所以前面的 $(-1)^{\tau(p)}$ 对于算出来的值就变号了。交换两列的话，就相当于两个排列算的数是相反的，也会变号。
  - 或者说，这些性质都可以用行列式的定义式去硬拆来证明。
- 把行列式的某一行乘以 $k$，行列式的值乘以 $k$。
  - 在后面的 $\prod A_{i,p_i}$ 中，肯定有且仅有一个这一行的数，所以后面的所有值都会正好乘以 $k$，也就是行列式整体乘以 $k$。
- 如果行列式有两行的值相同，行列式为 $0$。
  - 假如我们交换这两行，那么行列式的值会变号，但是行列式没有改变所以值不变，那么就只能是 $0$。
- $$\begin{bmatrix}a_{1,1}+b_1&a_{1,2}+b_2&\ldots&a_{1,n}+b_n \\ a_{2,1}&a_{2,2}&\ldots&a_{2,n} \\ \vdots&\vdots&\ddots&\vdots\\a_{n,1}&a_{n,2}&\ldots&a_{n,n}\end{bmatrix}=\begin{bmatrix}a_{1,1}&a_{1,2}&\ldots&a_{1,n} \\ a_{2,1}&a_{2,2}&\ldots&a_{2,n} \\ \vdots&\vdots&\ddots&\vdots\\a_{n,1}&a_{n,2}&\ldots&a_{n,n}\end{bmatrix} + \begin{bmatrix}b_1&b_2&\ldots&b_n \\ a_{2,1}&a_{2,2}&\ldots&a_{2,n} \\ \vdots&\vdots&\ddots&\vdots\\a_{n,1}&a_{n,2}&\ldots&a_{n,n}\end{bmatrix}$$
  - 这里的 $b$ 数组是可以加到任意一行的。证明就是这一行的数字在后面的 $\prod A_{i,p_i}$ 中，用乘法分配律展开，然后拆成两个和式就可以发现算的是后面两个矩阵的行列式之和。
- 把矩阵的一行加上另一行的某个倍数，行列式不变。
  - 首先，假设是 $m$ 行加上 $k$ 行的 $x$ 倍，那么这一行就是 $a_{m,i}+xa_{k,i}$。根据上面的性质，我们可以做出如下变换。
  - 首先拆成 $a_{m,i}$ 和 $xa_{k,i}$。前面的一部分矩阵，算出来的行列式就是原矩阵的行列式。后面的一部分，我们首先将这一行除以 $x$，那么第 $m$ 行和 $k$ 行就是相同的，所以值为 $0$。最后把 $x$ 乘回来值还是 $0$。所以值就是 $0$ 了。
- 一个上三角矩阵，其行列式为主对角线的乘积。
  - 假如是左上三角矩阵，就会发现只有 $n,n-1,\ldots,1$ 这个排列有贡献，贡献就是主对角线的乘积。右上三角就是只有 $1,2,\ldots,n$ 这个排列有贡献，贡献也是主对角线的乘积。

哎等等，这些性质长得想什么？高斯消元啊！所以我们就可以愉快的使用高斯消元来求解这个矩阵的行列式了。

注意到这里某一行做除法的时候，我们使用辗转相减法实现，而不是求逆元。求逆元当然也可以做。由于使用高斯消元，时间复杂度是 $O(n^3)$ 的，可以通过。
:::

接着，我们拓展一下这个定理。对于边带权的情况（假设权为 $w$），我们可以理解为这里一共有 $w$ 条边，那么对于这一个形态的生成树可以使用乘法原理来统计。因此，如果边带权，矩阵树定理求的就是所有生成树边权的乘积之和，正好符合我们要求的东西！
::::

于是这道题就愉快的做完了。

::::success[code]
```cpp
#include <bits/stdc++.h>
#define int long long
#define endl '\n'
using namespace std;

const int N = 300 + 5;
const int M = 1000 + 5;
int n, m, mod, a[N][N], b[N][N];

int qpow(int a, int b = mod - 2) {
	int res = 1;
	for(; b > 0; b >>= 1, a = (a * a) % mod)
		if(b & 1) res = (res * a) % mod;
	return res;
}

int det(int a[][N], int mod) {
	int w = 1, res = 1;
	for(int i = 1; i <= n; i ++ ) {
		for(int j = i + 1; j <= n; j ++ ) {
			while(a[i][i]) {
				int d = a[j][i] / a[i][i];
				for(int k = i; k <= n; k ++ ) a[j][k] = (a[j][k] - d * a[i][k] % mod + mod) % mod;
				swap(a[j], a[i]);
				w = -w;
			}
			swap(a[j], a[i]);
			w = -w;
		}
	}
	for(int i = 1; i <= n; i ++ ) res = res * a[i][i] % mod;
	return (res * w + mod) % mod;
}

signed main() {
	ios :: sync_with_stdio(0);
	cin.tie(0); cout.tie(0);
	cin >> n >> m; mod = 998244353;
	for(int i = 1; i <= m; i ++ ) {
		int u, v, w;
		cin >> u >> v >> w;
		a[u][u] = (a[u][u] + w) % mod;
		a[v][v] = (a[v][v] + w) % mod;
		a[u][v] = (a[u][v] - w + mod) % mod;
		a[v][u] = (a[v][u] - w + mod) % mod;
		b[u][u] = (b[u][u] + 1) % mod;
		b[v][v] = (b[v][v] + 1) % mod;
		b[u][v] = (b[u][v] - 1 + mod) % mod;
		b[v][u] = (b[v][u] - 1 + mod) % mod;
	}
	n -- ;
	cout << det(a, mod) * qpow(det(b, mod)) % mod << endl;
	return 0;
}
```
::::
