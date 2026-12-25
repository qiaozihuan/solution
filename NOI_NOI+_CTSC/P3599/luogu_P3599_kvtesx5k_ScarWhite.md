# [题目传送门](https://www.luogu.com.cn/problem/P3599)

# 解题思路

由于题目给出了两种构造要求，所以我们可以分情况考虑。

## Task1

由于题目要求我们构造出来的数组的前 $n$ 个前缀和在模 $n$ 的意义下互不相同，所以我们构造出的数组的前缀一定是一个在模 $n$ 的意义下为 $1, -1, 2, -2, ...$ 的数组。不难算出，我们可以构造出一个形如 $n, 1, n - 2, 3, ...$ 的数组。

我们可以发现，我们所构造出来的数组的长度一定为偶数，所以当 $n$ 为奇数时无解。但有一个特例值 $1$，这时只要特判就行了。这一部分完美解决。

## Task2

这个部分有一点难，我们先看什么时候无解。

对于一个合数而言，一定存在两个比 $n$ 小的正整数 $p, q$, 其中 $p \ne q$，使得 $p \times q \equiv 0 \pmod n$。那么当 $p$ 和 $q$ 都出现过时，这个数列的前缀积在模 $n$ 的意义下会一直为 $0$，故当 $n$ 为合数时无解。可是有一个特例值 $4$ 有解，因为 $4 = 2 \times 2$，不存在满足条件的 $p, q$，所以 $4$ 有解。我们只需要特判一下就行了。

当 $n$ 为质数或 $4$ 时，我们可以构造出一个形如 $1, \frac{2}{1}, \frac{3}{2}, ..., \frac{n - 1}{n - 2}, n$ 的数组。因为只有这样构造数组，它的前缀积在模 $n$ 意义下才会互不相同。

在模 $n$ 意义下把分数变成整数，我们自然能想到用乘法逆元来做。这一部分完美解决。

记得特判 $n = 1$ 的情况。

# AC code

```cpp
#include <iostream>
#include <cmath>
using namespace std;

const int N = 1e5 + 10;

int d[N], t, n, x;

bool check(int n)
{
	if (n <= 5)
	{
		return false;
	}
	int len = sqrt(n);
	for (int i = 2; i <= len; i++)
	{
		if (n % i == 0)
		{
			return true;
		}
	}
	return false;
}

// 快速幂求乘法逆元
long long pw(long long n, long long m, long long mod)
{
	long long ans = 1;
	while (m > 0)
	{
		if (m & 1)
		{
			ans *= n;
			ans %= mod;
		}
		n *= n;
		n %= mod;
		m >>= 1;
	}
	return ans;
}

int main()
{
	scanf("%d%d", &n, &t);
	while (t--)
	{
		scanf("%d", &x);
		if (n & 1)
		{
            // 特判
			if (x == 1)
			{
				printf("2 1\n");
				continue;
			}
			else if (x & 1)
			{
				printf("0\n");
				continue;
			}
			printf("2");
			for (int i = 0; i < x; i++)
			{
				printf(" %d", ((i & 1)? i : x - i));
			}
			printf("\n");
		}
		else
		{
            // 特判
			if (x == 1)
			{
				printf("2 1\n");
				continue;
			}
			else if (x == 2)
			{
				printf("2 1 2\n");
				continue;
			}
			else if (x == 4)
			{
				printf("2 1 3 2 4\n");
				continue;
			}
			if (check(x))
			{
				printf("0\n");
				continue;
			}
			printf("2 1 ");
			for (int i = 2; i < x; i++)
			{
				printf("%lld ", i * pw(i - 1, x - 2, x) % x);
			}
			printf("%d\n", x);
		}
	}
	return 0;
}
```
