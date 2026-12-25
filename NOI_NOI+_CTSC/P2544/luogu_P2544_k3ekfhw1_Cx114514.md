### 题目链接：[[AHOI2004] 数字迷阵](https://www.luogu.com.cn/problem/P2544)

如果我们知道了某一行的第一个数字，那么这一行其它的数字均可以通过矩阵快速幂加速递推求出。

寻找第一列的规律，发现它们的差值序列是：$3,2,3,3,2,3,2,3\cdots$。

把前 $1$、$2$、$3$、$5$、$8$ 项拿出来：

$3$

$3,2$

$3,2,3$

$3,2,3,3,2$

$3,2,3,3,2,3,2,3$

可以发现，第 $i$ 行相当于 第 $i-1$ 和 $i-2$ 行拼起来。

令 $pre_i$ 表示上述列表中第 $i$ 行的和。

易得：$pre_i=pre_{i-1}+pre_{i-2}$。

$fib_{44}\approx  10^9$

因此我们只需要记录斐波那契数列的前 $44$ 项。

因为 $x-1$ 是 $x$ 的前缀，所以 $1\sim x-1$ 均为 $x$ 的前缀。

算法流程如下：

1. 令要求的行数为 $k$，将 $k$ 减 $1$，初始 $sum=1$。
2. 找到最大的 $fib_i\le k$，将 $k$ 减 $fib_i$，$sum$ 加 $pre_i$。
3. 重复步骤 $2$ 直至 $k=0$。

这样得到的 $sum$ 即为所求行的第一列的数，剩下的矩阵快速幂就可以了。

代码：

```cpp
#include <bits/stdc++.h>
#define int long long
using namespace std;

int n, m, mod, sum, f[55], g[55];

struct Matrix
{
	int M[5][5];
	Matrix friend operator * (const Matrix &A, const Matrix &B)
	{
		Matrix Ans;
		memset(Ans.M, 0, sizeof(Ans.M));
		for (int i = 1; i <= 2; i++)
			for (int j = 1; j <= 2; j++)
				for (int k = 1; k <= 2; k++)
					Ans.M[i][j] = (Ans.M[i][j] + A.M[i][k] * B.M[k][j]) % mod;
		return Ans;
	}
} A, B;

Matrix Qpow(Matrix t, int p)
{
	Matrix Ans;
	memset(Ans.M, 0, sizeof(Ans.M));
	Ans.M[1][1] = 1;
	Ans.M[2][2] = 1;
	while (p)
	{
		if (p & 1) Ans = Ans * t;
		t = t * t;
		p /= 2;
	}
	return Ans;
}

signed main()
{
	cin >> n >> m >> mod;
	f[1] = 1;
	f[2] = 2;
	g[1] = 3;
	g[2] = 5;
	for (int i = 3; i <= 50; i++)
	{
		f[i] = f[i - 1] + f[i - 2];
		g[i] = (g[i - 1] + g[i - 2]) % mod;
	}
	n--;
	int N = n;
	sum = 1;
	while (N)
	{
		int pos = upper_bound(f + 1, f + 50, N) - f - 1;
		N -= f[pos];
		sum = (sum + g[pos]) % mod;
	}
	if (m == 1) 
	{
		cout << sum << endl;
		exit(0);
	}
	memset(A.M, 0, sizeof(A.M));
	memset(B.M, 0, sizeof(B.M));
	A.M[1][1] = A.M[1][2] = A.M[2][1] = 1;
	B.M[1][1] = sum * 2 - n;
	B.M[2][1] = sum;
	B = Qpow(A, m - 2) * B;
	cout << B.M[1][1] % mod << endl;
	return 0;
}
```
