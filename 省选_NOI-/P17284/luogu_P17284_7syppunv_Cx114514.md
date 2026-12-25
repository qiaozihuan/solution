先考虑一下什么样的序列可以被生成。

不难发现，当一个位置被选择进行操作后，它的两边都是 $0$，由此可得：

1. 该序列元素和为 $n$。
2. 该序列中 $0$ 可以和任意数相邻。
3. 该序列中大于 $1$ 的数只能和 $0$ 相邻。
4. 该序列中 $1$ 可以和 $0$ 相邻。
5. 该序列中 $1$ 可以和 $1$ 相邻当且仅当这两个 $1$ 没有被操作过。

有了这些性质，我们就可以考虑 dp 了。

设 $f_{i,j,0/1/2}$ 表示在前 $i$ 个位置放的数总和为 $j$，第 $i$ 个数是 $0/1/>1$ 的答案。

可得：

$$f_{i,j,k}=\left\{\begin{matrix}
 f_{i-1,j,0}+f_{i-1,j,1}+f_{i-1,j,2} & k=0\\
 x_i\times \left(f_{i-1, j - 1, 0} + \left[i=j\right] \times f_{i-1,j-1,1}\right) & k=1\\
 \sum\limits_{l=2}^{j}x_i^{l}\times f_{i-1,j-l,0} & k=2
\end{matrix}\right.$$

最终答案即为 $\sum\limits_{i=0}^{2}f_{n,n,i}$。

这样直接转移时间复杂度为 $O\left(n^3\right)$ ，空间复杂度为 $O\left(n^2\right)$，显然无法通过本题。

复杂度瓶颈在这个式子上：

$$f_{i,j,2}=\sum\limits_{k=2}^{j}x_i^k\times f_{i-1,j-k,0}$$

令 $s_{i,j}=\sum\limits_{k=0}^{j}x_i^{n-k}\times f_{i-1,k,0}$。

有递推式：

$$s_{i,j}=s_{i,j-1}+x_i^{n-j}\times f_{i-1,j,0}$$

$s$ 可以 $O\left(n^2\right)$ 求出。

于是有：

$$f_{i,j,2}=x_i^{j-n}\times s_{i,j-2}$$

预处理一下 $x_i$ 的逆元，这样 $f$ 就可以 $O\left(n^2\right)$ 求出了。

空间可以用滚动数组优化掉一维。

时间复杂度为 $O\left(n^2\right)$，空间复杂度为 $O\left(n\right)$。

代码：
```cpp
#include <bits/stdc++.h>
#define int long long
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

int n, ans, x[8005], invx[8005], s[8005], p[8005], invp[8005], f[8005][5], g[8005][5];

int Qpow(int t, int p)
{
	int Ans = 1;
	while (p)
	{
		if (p & 1) Ans = Ans * t % mod;
		t = t * t % mod;
		p /= 2;
	}
	return Ans;
}

signed main()
{
	n = read();
	for (int i = 1; i <= n; i++)
		x[i] = read();
	for (int i = 1; i <= n; i++)
		invx[i] = Qpow(x[i], mod - 2);		
	g[0][0] = 1;
	for (int i = 1; i <= n; i++)
	{
		p[0] = 1;
		for (int j = 1; j <= n; j++)
			p[j] = p[j - 1] * x[i] % mod;
		invp[0] = 1;
		for (int j = 1; j <= n; j++)
			invp[j] = invp[j - 1] * invx[i] % mod;
		s[0] = g[0][0] * p[n] % mod;
		for (int j = 1; j <= n; j++)
			s[j] = (s[j - 1] + g[j][0] * p[n - j]) % mod;
		for (int j = 1; j <= n; j++)
			for (int k = 0; k <= 2; k++)
				f[j][k] = 0;
		for (int j = 0; j <= n; j++)
		{
			f[j][0] = (g[j][0] + g[j][1] + g[j][2]) % mod;
			if (j != 0) 
			{
				if (i == j) f[j][1] = (g[j - 1][0] + g[j - 1][1]) * x[i] % mod;
				else f[j][1] = g[j - 1][0] * x[i] % mod;
			}
			if (j >= 2)	f[j][2] = invp[n - j] * s[j - 2] % mod;
		}
		for (int j = 1; j <= n; j++)
			for (int k = 0; k <= 2; k++)
				g[j][k] = f[j][k];
	}
	ans = (f[n][0] + f[n][1] + f[n][2]) % mod;
	write(ans);
	putchar('\n');
	return 0;
}

```
