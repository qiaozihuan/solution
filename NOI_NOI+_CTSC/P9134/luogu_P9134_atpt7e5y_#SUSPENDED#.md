(~~好题! 好题!~~)

**Solution**：

考虑如何暴搜，从最终状态只有唯一的 $n$ 倒序还原回去，相当于不断执行以下操作直到没有螺丝：

1. 执行以下操作 $k$ 次：

   找到当前含有最多螺丝的工件，将螺丝数减一。
 
2. 将当前含有最多螺丝的工件复制一份。

设 $f_k(n)$ 表示参数为 $(n,k)$ 的答案，查询 OEIS 可知 
$$f_k(1) = 1,f_k(n) = \lceil \frac{\sum _ {i = 1} ^ {n - 1} f_k(i)} {k - 1} \rceil (n > 1)$$

然后压位高精实现即可。

code：

```cpp
#include <bits/stdc++.h>

typedef long long ll;
const int N = 5e3 + 5;
const ll mod = 1e13;
int n, k;

template <class T>
inline T Max(T x, T y) {return x > y ? x : y;}

struct bigint
{
	ll g[N];
	int gn;
	
	inline bigint operator + (const bigint &a) const  
	{
		bigint b;
		b.gn = Max(gn, a.gn);
		for (int i = 1; i <= b.gn; i++)
			b.g[i] = g[i] + a.g[i];
		for (int i = 1; i <= b.gn; i++)
		{
			b.g[i + 1] += b.g[i] / mod;
			b.g[i] %= mod;
		}
		while (b.g[b.gn + 1])
			b.gn++;
		return b;
	}
	
	inline int module(const int &k)
	{
		g[0] = 0;
		for (int i = gn; i >= 1; i--)
		{
			g[i - 1] += (g[i] % k) * mod; 
			g[i] /= k;
		}
		while (!g[gn])
			gn--;
		return g[0] / mod;
	}
	
	inline void print()
	{
		printf("%lld", g[gn]);
		for (int i = gn - 1; i >= 1; i--)	
			printf("%013lld", g[i]); 
	}
}sum;

int main()
{
	scanf("%d%d", &n, &k);
	if (k == 1 && n != 1)
	{
		puts("Poor E.S.!");
		return 0;
	}
	k--;
	if (n == 1)
		puts("1");
	else 
	{
		sum.gn = 1;
		sum.g[1] = 1;
		for (int i = 2; i <= n; i++)
		{
			bigint now = sum;
			if (now.module(k) > 0)
			{
				now.g[1]++;
				int t = 1;
				while (now.g[t] == mod)
				{
					now.g[t] = 0; 
					now.g[++t]++;
				}
				while (now.g[now.gn + 1])
					now.gn++;
			}
			if (i == n)
				now.print();
			sum = sum + now;
		}
	}
}
```
