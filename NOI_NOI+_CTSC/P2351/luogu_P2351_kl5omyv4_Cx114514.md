### 题目链接：[[SDOI2012] 吊灯](https://www.luogu.com.cn/problem/P2351)
神秘结论题。

首先，以 $1$ 为根，考虑 $ans=k$ 的情况：DFS 遍历整棵树，用类似于拓扑排序的方式，如果一个树的子树中未删部分大小为 $k$，则这一部分可以染成相同的颜色，再把这一部分删去。

这样一共会删去 $\frac{n}{k}$ 次，且每一次删去的子树 $u$ 均满足 $k\mid sz_u$。

仔细想想，会发现一个神奇的事情，一个图中满足子树大小 $k\mid sz_u$ 的结点 $u$ 不会超过 $\frac{n}{k}$ 个：在原有基础上，想再多一个结点 $u$ 满足 $k\mid sz_u$，则必须要再多 $k$ 个结点，而整棵树只有 $n$ 个结点。

这个时候，就不难推出，一个树能划分成 $k$ 个颜色相同的连续块的充要条件是恰好有 $\frac{n}{k}$ 个结点 $u$ 满足 $k\mid sz_u$。

这题对于时间要求较紧，这里要注意代码实现的细节：

题目保证父节点编号小于子节点，则不需要真的把图建出来跑 DFS，只需要线性递推即可求出 $sz$ 的值。

在统计 $g_i=\sum\limits_{k}cnt_{ik}$ 时，需要使用狄利克雷后缀和优化。

时间复杂度 $O\left(Pn\log\log n\right)$，其中 $P$ 是大小为 $10$ 的常数。

代码如下：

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

const int mod = 19940105;

int n, tot, vis[1200005], p[1200005], f[1200005], sz[1200005], cnt[1200005];

int main()
{
	n = read();
	if (n == 1)
	{
		for (int i = 1; i <= 10; i++)
		{
			printf("Case #%d:\n", i);
			write(1);
			putchar('\n');
		}
		exit(0);	
	}
	scanf("%d", &f[2]);
	for (int i = 3; i <= n; i++)
		scanf(",%d", &f[i]);
	for (int i = 2; i <= n; i++)
	{
		if (!vis[i]) p[++tot] = i;
		for (int j = 1; j <= tot && i * p[j] <= n; j++)
		{
			vis[i * p[j]] = 1;
			if (i % p[j] == 0) break;
		}
	}
	for (int ppp = 1; ppp <= 10; ppp++)
	{
		for (int i = 1; i <= n; i++)
			cnt[i] = 0;
		for (int i = 1; i <= n; i++)
			sz[i] = 1;
		for (int i = n; i >= 1; i--)
			sz[f[i]] += sz[i];
		for (int i = 1; i <= n; i++)
			cnt[sz[i]]++;
		for (int i = 1; i <= tot; i++)
			for (int j = n / p[i]; j >= 1; j--)
				cnt[j] += cnt[j * p[i]];
		printf("Case #%d:\n", ppp);
		for (int i = 1; i <= n; i++)
		{
			if (n % i) continue;
			if (cnt[i] >= n / i) 
			{
				write(i);
				putchar('\n');
			}
		}
		for (int i = 2; i <= n; i++)
			f[i] = (f[i] + 19940105) % (i - 1) + 1;
	}
	return 0;
}
```
