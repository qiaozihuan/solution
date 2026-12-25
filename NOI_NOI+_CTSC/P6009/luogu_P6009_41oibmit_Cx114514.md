### 题目链接：[[USACO20JAN] Non-Decreasing Subsequences P](https://www.luogu.com.cn/problem/P6009)

首先，可以列出 dp 转移。设 $f_{i,j}$ 表示前 $i$ 位中以数字 $j$ 结尾的不下降子序列的数量。有转移：

$$f_{i,j}=\left\{\begin{matrix}
 f_{i-1,j}+\sum\limits_{k=0}^{a_i}f_{i-1,k} & j=a_i\\
 f_{i-1,j} & j\ne a_i
\end{matrix}\right.$$

我们可以把这个转移用矩阵表示，如 $k=5$，$a_i=4$ 时：

$$\begin{bmatrix}
 1 & 0 & 0 & 0 & 0 & 0\\
 0 & 1 & 0 & 0 & 0 & 0\\
 0 & 0 & 1 & 0 & 0 & 0\\
 0 & 0 & 0 & 1 & 0 & 0\\
 1 & 1 & 1 & 1 & 2 & 0\\
 0 & 0 & 0 & 0 & 0 & 1
\end{bmatrix}\begin{bmatrix}
 f_{i-1,0}\\
 f_{i-1,1}\\
 f_{i-1,2}\\
 f_{i-1,3}\\
 f_{i-1,4}\\
f_{i-1,5}
\end{bmatrix}=\begin{bmatrix}
 f_{i,0}\\
 f_{i,1}\\
 f_{i,2}\\
 f_{i,3}\\
 f_{i,4}\\
f_{i,5}
\end{bmatrix}$$

这样当每次查询 $\left[l,r\right]$ 中的答案时，只需要知道 $\left[l,r\right]$ 的矩阵积即可。

$\left[l,r\right]$ 的矩阵积可以通过 $\left[l,n\right]$ 的矩阵后缀积与 $\left[r+1,n\right]$ 的逆矩阵后缀积差分得到。

接下来考虑逆矩阵怎么求：

这个矩阵比较特殊，没有必要用高斯消元求，直接手推一下就能得到答案了。

对于第 $a_i+1$ 行，原矩阵中为 $1$ 的位置会变成 $-\frac{1}{2}$，原矩阵中为 $2$ 的位置会变成 $\frac{1}{2}$。矩阵其他位置不变。

如 $k=5$，$a_i=4$ 时，其逆矩阵是这样的：

$$\begin{bmatrix}
 1 & 0 & 0 & 0 & 0 & 0\\
 0 & 1 & 0 & 0 & 0 & 0\\
 0 & 0 & 1 & 0 & 0 & 0\\
 0 & 0 & 0 & 1 & 0 & 0\\
 -\frac{1}{2} &  -\frac{1}{2} &  -\frac{1}{2} &  -\frac{1}{2} &  \frac{1}{2} & 0\\
 0 & 0 & 0 & 0 & 0 & 1
\end{bmatrix}$$

设位置 $i$ 的原矩阵为 $A_{i}$，原矩阵后缀积为 $S_{i}$，逆矩阵后缀积为 $InvS_{i}$。

则有：

$$S_{i}=S_{i+1}\times A_i$$
$$InvS_{i}=A^{-1}_{i}\times InvS_{i+1}$$

设 $B$ 为一个除了第一行第一列为 $1$，其它元素均为 $0$ 的 $\left(k+1\right)\times 1$ 的矩阵，最终的答案矩阵即为：

$$InvS_{r+1}\times S_{l}\times B$$

预处理后缀积，时间复杂度 $O\left(nk^3\right)$，查询，时间复杂度 $O\left(qk^3\right)$。总时间复杂度 $O\left(\left(n+q\right)k^3\right)$，难以通过，考虑优化。

在预处理后缀积的时候，每次乘的原矩阵只有 $O\left(k\right)$ 个位置非 $0$，在做矩阵乘法的时候只需要对这些位置做即可，这样矩乘的复杂度可以被优化到 $O\left(k^2\right)$。

在查询的时候，我们每次要求出 $InvS_{r+1}\times S_{l}\times B$。因为 $B$ 是一个 $\left(k+1\right)\times 1$ 的矩阵，所以 $S_{l}\times B$ 的运算复杂度是 $O\left(k^2\right)$，且结果为一个 $\left(k+1\right)\times 1$ 的矩阵。接下来再将其与 $InvS_{r+1}$ 相乘，时间复杂度也是 $O\left(k^2\right)$。

这样我们就能做到 $O\left(\left(n+q\right)k^2\right)$ 的时间复杂度了。

代码：
```cpp
#include <bits/stdc++.h>
using namespace std;

int read()
{
	int f = 1;
	char c = getchar();
	while (!isdigit(c))
	{
	    if (c == '-') f = -1;
	    c = getchar();
    }
	int x = 0;
	while (isdigit(c))
	{
		x = x * 10 + c - '0';
		c = getchar();
	}
	return x * f;
}

int buf[15];

void write(int x)
{
	int p = 0;
	if (x < 0)
	{
	    putchar('-');
	    x = -x;
	}
	if (x == 0) putchar('0');
	else
	{
		while (x)
		{
			buf[++p] = x % 10;
			x /= 10;
		}
		for (int i = p; i >= 1; i--)
			putchar('0' + buf[i]);
	}
}

const int mod = 1e9 + 7;

int n, k, q, ans, b[50005];

struct Matrix
{
	int M[22][22];
	int h, w;
	Matrix friend operator * (const Matrix &A, const Matrix &B)
	{
		Matrix Ans;
		Ans.h = A.h;
		Ans.w = B.w;
		memset(Ans.M, 0, sizeof(Ans.M));
		for (int i = 1; i <= B.h; i++)
			for (int j = 1; j <= B.w; j++)
				if (B.M[i][j] != 0)
					for (int k = 1; k <= A.h; k++)
						Ans.M[k][j] = (Ans.M[k][j] + 1ll * A.M[k][i] * B.M[i][j]) % mod;
		return Ans;
	}
	Matrix friend operator + (const Matrix &A, const Matrix &B)
	{
		Matrix Ans;
		Ans.h = A.h;
		Ans.w = B.w;
		memset(Ans.M, 0, sizeof(Ans.M));
		for (int i = 1; i <= A.h; i++)
			for (int j = 1; j <= A.w; j++)
				if (A.M[i][j] != 0)
					for (int k = 1; k <= B.w; k++)
						Ans.M[i][k] = (Ans.M[i][k] + 1ll * A.M[i][j] * B.M[j][k]) % mod;
		return Ans;
	}
} I, qwq, res, a[50005], inva[50005];

int main()
{
	n = read(), k = read();
	for (int i = 1; i <= n; i++)
		b[i] = read();
	memset(qwq.M, 0, sizeof(qwq.M));
	qwq.M[1][1] = 1;
	qwq.h = k + 1;
	qwq.w = 1;
	memset(I.M, 0, sizeof(I.M));
	I.h = I.w = k + 1;
	for (int i = 1; i <= k + 1; i++)
		I.M[i][i] = 1;
	a[n + 1] = inva[n + 1] = I;
	for (int i = 1; i <= n; i++)
	{
		memset(a[i].M, 0, sizeof(a[i].M));
		memset(inva[i].M, 0, sizeof(inva[i].M));
		a[i].h = a[i].w = k + 1;
		inva[i].h = inva[i].w = k + 1;
		for (int j = 1; j <= k + 1; j++)
			a[i].M[j][j] = 1;
		for (int j = 1; j <= k + 1; j++)
			inva[i].M[j][j] = 1;
		for (int j = 1; j <= b[i]; j++)
			a[i].M[b[i] + 1][j] = 1;
		a[i].M[b[i] + 1][b[i] + 1] = 2;
		for (int j = 1; j <= b[i]; j++)
			inva[i].M[b[i] + 1][j] = 500000003;
		inva[i].M[b[i] + 1][b[i] + 1] = 500000004;
	}
	for (int i = n; i >= 1; i--)
	{
		a[i] = a[i + 1] * a[i];
		inva[i] = inva[i] + inva[i + 1];
	}
	q = read();
	while (q--)
	{
		ans = 0;
		int l, r;
		l = read(), r = read();
		res = inva[r + 1] * (a[l] * qwq);
		for (int i = 1; i <= k + 1; i++)
			ans = (ans + res.M[i][1]) % mod;
		write(ans);
		putchar('\n');
	}
	return 0;
}

```
