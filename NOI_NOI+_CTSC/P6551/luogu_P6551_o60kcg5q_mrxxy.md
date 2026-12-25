其实还好的计数。

首先对题目转化。求两个不交的黑色矩形，可以看做先选一个黑色矩形，在剩下的图形中选一个黑色矩形的方案数。这一步的时间复杂度是 $O(n^4)$ 。

先不纠结于暴力的时间复杂度，来看这个做法的可行性。求去除了一个矩形的图形中还剩多少矩形，可以用容斥求解。如下图：

![dp](https://cdn.luogu.com.cn/upload/image_hosting/j8oaj7yl.png)

在黑色的大矩形中去除了一个黑色矩形，标记为红色。则剩下的个数可以记为上下左右四个矩形中所包含的黑色矩形和，同时减去重复计算的四个角的矩形。这一步为 $O(1)$ 。所以问题转化为求解一个矩形内包含的黑色矩形和。

同样运用二位差分，问题可以转化为求矩形 $(1, 1)$ 到 $(i, j)$ 的黑色矩形个数。同理，问题又可以转化为求解以 $(i, j)$ 为右上角的黑色矩形数。这个可以用单调栈维护，时间复杂度为预处理的 $O(n^2)$ 。

至此，时间复杂度瓶颈仅为枚举矩形的 $O(n^4)$ 。考虑优化。

可以发现，位置类似的矩形所造成的贡献类似。可以将容斥中所涉及到的 $8$ 个矩形单独提出考虑。可以分为两类：边矩形和角矩形。

边矩形的贡献源于枚举黑色矩形的边，枚举边，同时求出以这个边为上/下/左/右边的黑色矩形数量，时间复杂度 $O(n^2)$ 。

角矩形的贡献源于枚举黑色矩形的角，枚举角即可，时间复杂度 $O(n^2)$ 。

所以，总时间 $O(n^2)$ 完成。

```cpp
#include <bits/stdc++.h>

using namespace std;

const int N = 1000 + 5, Mod = 10000 + 7;

long long n, g[5][N][N], a[5][N][N], h[5][N];
char s[N][N], b[N][N];
stack<long long> op, ed;

long long ksm(long long x, long long y)
{
	long long temp = 1;
	while(y)
	{
		if(y & 1) temp = 1ll * temp * x % Mod;
		x = 1ll * x * x % Mod;
		y >>= 1;
	}
	return temp;
}

int main()
{
//	freopen("table.in", "r", stdin);
//	freopen("table.out", "w", stdout);

	scanf("%lld", &n);

	for(long long i = 1; i <= n; ++i) scanf("%s", s[i] + 1);
	
	long long ans = 0;
	for(long long T = 0; T < 4; ++T)
	{
		long long sum = 0;
		
		for(long long i = 1; i <= n; ++i)
		{
			sum = 0;
			for(long long j = 1; j <= n; ++j)
			{
				if(s[i][j] == 'B') h[T][j] = 0;
				else h[T][j]++;
				
				while(op.size() && h[T][op.top()] > h[T][j])
				{
					sum -= h[T][op.top()] * (op.top() - ed.top() + 1) % Mod, op.pop(), ed.pop();
					if(sum < 0) sum += Mod;	
				}
				if(op.size()) sum += h[T][j] * (j - op.top()) % Mod, ed.push(op.top() + 1), op.push(j);
				else sum += h[T][j] * j % Mod, ed.push(1), op.push(j);
				
				if(sum >= Mod) sum -= Mod;
				
				g[T][i][j] = sum;
				if(s[i][j] == 'C') g[T][i][j]--;
			}
			while(op.size()) op.pop(), ed.pop();
		}
	
		for(long long i = 1; i <= n; ++i)
		{
			for(long long j = 1; j <= n; ++j)
			{
				a[T][i][j] = (a[T][i - 1][j] + a[T][i][j - 1] - a[T][i - 1][j - 1] + g[T][i][j] + Mod) % Mod;
			}
		}
		
		for(long long i = 1; i <= n; ++i)
		{
			for(long long j = 1; j <= n; ++j) b[n - j + 1][i] = s[i][j];
		}
		for(long long i = 1; i <= n; ++i)
		{
			for(long long j = 1; j <= n; ++j) s[i][j] = b[i][j];
		}
	}
	
	for(long long T = 0; T < 4; ++T)
	{
		for(long long i = 1; i <= n; ++i)
		{
			long long temp = 0;
			for(long long j = 1; j <= n; ++j)
			{
				ans -= g[T][i][j] * a[(T + 2) % 4][n - i][n - j] % Mod;
				if(ans < 0) ans += Mod;
				temp += g[T][i][j];
                if(temp >= Mod) temp -= Mod;
			}
			ans += a[(T + 2) % 4][n - i][n] * temp % Mod;
			if(ans >= Mod) ans -= Mod;
		}
	}

	long long z = ans * ksm(2, Mod - 2) % Mod;
	printf("%lld\n", z);

	return 0;
}
```
