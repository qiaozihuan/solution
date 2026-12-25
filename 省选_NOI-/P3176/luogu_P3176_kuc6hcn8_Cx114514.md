### 题目链接：[[HAOI2015] 数字串拆分](https://www.luogu.com.cn/problem/P3176)

挺有意思的一个题。

首先，这个 $f$ 不难求（动态规划基础题），有转移：

$$f_i = \sum\limits_{j=1}^{m}f_{i-j}$$

  但是，用普通的方法求 $f_n$ 速度非常的慢，时间复杂度是 $O\left(n\right)$ 的。不难发现，$f_i$ 的转移只取决于 $f_i$ 的前 $m$ 项，那么我们可以搞一个 $m\times m$ 的矩阵维护一下转移，加速一下递推即可。

例如，当 $m=5$ 时：

$$\begin{bmatrix}
 1 & 1 & 1 & 1 & 1\\
  1& 0 & 0 & 0 & 0\\
 0 & 1 & 0 & 0 & 0\\
 0 & 0 & 1 & 0 & 0\\
  0& 0 & 0 & 1 & 0
\end{bmatrix}\times\begin{bmatrix}
 f_{i-1}\\
 f_{i-2}\\
 f_{i-3}\\
 f_{i-4}\\
  f_{i-5}
\end{bmatrix}=\begin{bmatrix}
 f_{i}\\
 f_{i-1}\\
 f_{i-2}\\
 f_{i-3}\\
  f_{i-4}
\end{bmatrix}$$

这样我们就可以通过一次矩阵乘法将 $f$ 先后转移一个。

使用矩阵快速幂，可以做到 $O\left(m^3\log n\right)$ 求 $f_n$。

接下来我们来看 $g$。

我们先引入一个 $S_{i}$ 表示 $s_0$ 的前 $i$ 位通过拆分形成的数字和的可重集合（例如 $13$ 可以拆分为 $13$ 和 $1+3$，所以集合内为 $13$ 和 $4$）。

那么，我们便可以表示 $g$：

$$g_{i} = \sum\limits_{j=0}^{i-1}\sum\limits_{x\in S_j}f\left(x+\overline{s_{j+1}s_{j+2}\cdots s_i} \right)$$

我们单独看 $\sum\limits_{x\in S_j}f\left(x+\overline{s_{j+1}s_{j+2}\cdots s_i} \right)$ 这一项，可以发现，这一操作实质上是把所有 $f_{x}$ 都向后推了 $\overline{s_{j+1}s_{j+2}\cdots s_i}$ 位。

以 $m=5$ 举例，我们设 $F_{i} = \begin{bmatrix}
 f_{i}\\
 f_{i-1}\\
 f_{i-2}\\
 f_{i-3}\\
  f_{i-4}
\end{bmatrix}$，则有：
$$\sum\limits_{x\in S_j}F_{x+\overline{s_{j+1}s_{j+2}\cdots s_i} }=\sum\limits_{x\in S_j}\begin{bmatrix}
 1 & 1 & 1 & 1 & 1\\
  1& 0 & 0 & 0 & 0\\
 0 & 1 & 0 & 0 & 0\\
 0 & 0 & 1 & 0 & 0\\
  0& 0 & 0 & 1 & 0
\end{bmatrix}^{\overline{s_{j+1}s_{j+2}\cdots s_i}}\times F_{x} = \begin{bmatrix}
 1 & 1 & 1 & 1 & 1\\
  1& 0 & 0 & 0 & 0\\
 0 & 1 & 0 & 0 & 0\\
 0 & 0 & 1 & 0 & 0\\
  0& 0 & 0 & 1 & 0
\end{bmatrix}^{\overline{s_{j+1}s_{j+2}\cdots s_i}}\times\sum\limits_{x\in S_j}F_x$$

因为 $ F_x=\begin{bmatrix}
 1 & 1 & 1 & 1 & 1\\
  1& 0 & 0 & 0 & 0\\
 0 & 1 & 0 & 0 & 0\\
 0 & 0 & 1 & 0 & 0\\
  0& 0 & 0 & 1 & 0
\end{bmatrix}^{x}\times \begin{bmatrix}
 f_{0}\\
 0\\
 0\\
 0\\
  0
\end{bmatrix}$，

所以我们在转移的时候可以把 $\begin{bmatrix}
 f_{0}\\
 0\\
 0\\
 0\\
  0
\end{bmatrix}$ 省略掉，在最后再把它乘上就行了。

设 $G_i$ 表示 $g_i$ 的转移矩阵，有：

$$G_i=\sum\limits_{j=0}^{i-1} \begin{bmatrix}
 1 & 1 & 1 & 1 & 1\\
  1& 0 & 0 & 0 & 0\\
 0 & 1 & 0 & 0 & 0\\
 0 & 0 & 1 & 0 & 0\\
  0& 0 & 0 & 1 & 0
\end{bmatrix}^{\overline{s_{j+1}s_{j+2}\cdots s_i}}\times G_j$$

最终答案矩阵就是 $G_n\times\begin{bmatrix}
 f_{0}\\
 0\\
 0\\
 0\\
  0
\end{bmatrix} = G_n\times \begin{bmatrix}
 1\\
 0\\
 0\\
 0\\
  0
\end{bmatrix}$，因此最终答案就是 $G_{n,1,1}$。

但是有个细节是：如果在转移时直接求快速幂，时间复杂度是 $O\left(n^3m^3\right)$，无法通过。我们可以预处理指数为 $10$ 的幂次的矩阵，并在转移的时候倒着枚举，便可以一位一位地对矩阵进行乘法。时间复杂度便可优化到 $O\left(n^2m^3\right)$。

代码：
```cpp
#include <bits/stdc++.h>
#define int long long
using namespace std;

const int mod = 998244353;

int n, m;

string s;

struct Matrix
{
	int M[6][6];
	Matrix friend operator * (const Matrix A, const Matrix B)
	{
		Matrix Ans;
		memset(Ans.M, 0, sizeof(Ans.M));
		for (int i = 1; i <= m; i++)
			for (int j = 1; j <= m; j++)
				for (int k = 1; k <= m; k++)
					Ans.M[i][j] = (Ans.M[i][j] + A.M[i][k] * B.M[k][j]) % mod;
		return Ans;
	}
	Matrix friend operator + (const Matrix A, const Matrix B)
	{
		Matrix Ans;
		memset(Ans.M, 0, sizeof(Ans.M));
		for (int i = 1; i <= m; i++)
			for (int j = 1; j <= m; j++)
				Ans.M[i][j] = (A.M[i][j] + B.M[i][j]) % mod;
		return Ans;
	}
} _10[505], G[505];

Matrix Qpow(Matrix T, int p)
{
	Matrix Ans;
	memset(Ans.M, 0, sizeof(Ans.M));
	for (int i = 1; i <= m; i++)
		Ans.M[i][i] = 1;
	while (p)
	{
		if (p & 1) Ans = Ans * T;
		T = T * T;
		p /= 2;
	}
	return Ans;
}

signed main()
{
	cin >> s;
	n = s.size();
	cin >> m;
	s = " " + s;
	memset(_10[0].M, 0, sizeof(_10[0].M));
	for (int i = 1; i <= m; i++)
		_10[0].M[1][i] = 1;
	for (int j = 2; j <= m; j++)
		_10[0].M[j][j - 1] = 1;
	for (int i = 1; i < n; i++)
		_10[i]= Qpow(_10[i - 1], 10);
	memset(G[0].M, 0, sizeof(G[0].M));
	for (int i = 1; i <= m; i++)
		G[0].M[i][i] = 1;
	for (int i = 1; i <= n; i++)
	{
		memset(G[i].M, 0, sizeof (G[i].M));
		Matrix cur;
		memset(cur.M, 0, sizeof(cur.M));
		for (int j = 1; j <= m; j++)
			cur.M[j][j] = 1;
		for (int j = i - 1; j >= 0; j--)
		{
			cur = cur * Qpow(_10[i - j - 1], s[j + 1] - '0');
			G[i] = G[i] + (G[j] * cur);
		}
	}
	cout << G[n].M[1][1] << endl;
	return 0;
}

```
