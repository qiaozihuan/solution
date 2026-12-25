首先套路化的将期望转为方案总和，然后将原数组排序，再设 $f_{i,a,b}$ 表示前 $i$ 个数中有 $a$ 个 $A_i$ 和 $B$ 个 $B_i$ 还未匹配的总和，容易写出转移方程：

当前这个数 $\in A$：

$$f_{i,a+1,b}\gets f_{i,a,b}$$

$$f_{i,a,b-1}\gets bf_{i,a,b}$$

同理写出 $B$ 的情况：

$$f_{i,a,b+1}\gets f_{i,a,b}$$

$$f_{i,a-1,b}\gets af_{i,a,b}$$

到此为止都是 trivial 的，然而酱紫直接 dp 是 $\mathcal{O}\left(n^3\right)$ 的，然后你会发现到两个结构有高度的相似性，不妨建一个以 $\left(a,b\right)$ 为横纵坐标的坐标系。

![](https://cdn.luogu.com.cn/upload/image_hosting/mfzw1f8a.png)

我们惊喜的发现，处理后的 $\left(a,b\right)$ 都在同一条 $y=x+b$ 上，也就是说记 $c_A$ 为到目前为止 $A_i$ 的数量，同理 $c_B$，有 $a-b=c_A-c_B$，于是枚举 $\left(a,b\right)$ 部分就被优化至 $\mathcal{O}\left(n\right)$。

综上，dp 就被优化到了 $\mathcal{O}\left(n^2\right)$。

~~~cpp
#include <bits/stdc++.h>

using namespace std;

inline int read()
{
	int res = 0, ch = getchar();
	for (; !isdigit(ch); ch = getchar())
		;
	for (; isdigit(ch); ch = getchar())
		res = (res << 3) + (res << 1) + (ch & 15);
	return res;
}

typedef long long i64;

const int P = 998244353;

inline int add(int x, int y)
{
	return x + y >= P ? x + y - P : x + y;
}

inline int mul(int x, int y)
{
	return (i64)x * y % P;
}


template<class ...Args>
inline int mul(int x, Args... args)
{
	return mul(x, mul(args...));
}

const int N = 5e3 + 5;

int n, A[N], B[N], f[N], g[N], inv[N];

int main()
{
	n = read();
	for (int i = 1; i <= n; ++i)
		A[i] = read();
	for (int i = 1; i <= n; ++i)
		B[i] = read();
	sort(B + 1, B + n + 1, greater<int>());
	f[0] = 1;
	for (int i = 1, j = 1, k = 0; i <= n || j <= n; ) // 记 k=ca-cb
	{
		memset(g, 0, sizeof(g));
		if (i <= n && (j > n || A[i] > B[j]))
		{
			for (int a = 0; a <= n; ++a)
			{
				int b = a - k;
				if (b < 0 || b > n)
					continue;
				g[a + 1] = add(g[a + 1], f[a]);
				if (b)
					g[a] = add(g[a], mul(f[a], A[i], b));
			}
			++i, ++k;
		}
		else
		{
			for (int a = 0; a <= n; ++a)
			{
				int b = a - k;
				if (b < 0 || b > n)
					continue;
				g[a] = add(g[a], f[a]);
				if (a)
					g[a - 1] = add(g[a - 1], mul(f[a], B[j], a));
			}
			++j, --k;
		}
		memcpy(f, g, sizeof(g));
	}
	inv[1] = 1;
	int ans = f[0];
	for (int i = 2; i <= n; ++i)
	{
		inv[i] = mul(P - P / i, inv[P % i]);
		ans = mul(ans, inv[i]);
	}
	printf("%d\n", ans);
	return 0;
}
~~~
