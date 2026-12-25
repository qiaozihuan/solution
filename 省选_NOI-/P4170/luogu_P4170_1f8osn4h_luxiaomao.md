## [P4170](https://www.luogu.com.cn/problem/P4170) 区间 DP

## Problem

题意不难理解，给出长度为 $n$ 的序列，每次可以将任意一段区间覆盖上一种颜色，求将全空的序列转化为目标序列的最小步数。

## Solution

$n \le 50$，不难想到区间 DP。

首先我们想想可以把涂色过程归类为几种策略：

1. 先涂一个大区间，然后一个小区间包含在大区间内。

   ```
   AAABBBBAAA
   ```

2. 涂两个并列且没有交集的区间。（如果有交集会互相覆盖，又相当于没有交集了，所以不用考虑）

   ```
   AAAABBBB
   ```

那么用这两个策略，我们针对一个区间 $[l,r]$ 进行讨论：

- 如果 $l=r$，显然有初始化 $f_{l,r} = 1$。

- 如果 $s_l=s_r$，那么这个区间有可能使用策略一，那么有 $f_{l,r} = \min\{f_{l+1,r},f_{l,r-1}\}$。我们想象把第一步的大区间向外延伸一格即可，即可得到当前状态且不用新增步数。

- 无论 $s_l$ 和 $s_r$ 是否相等，都有可能使用策略二。我们用区间 DP 的常规操作，枚举一下断点即可。有 $f_{l,r} = \min\{f_{l,r},f_{l,i}+f_{i+1,r}\}(l \le i < r)$。

时间复杂度 $O(n^3)$，空间复杂度 $O(n^2)$。

## Code

```cpp
#include<bits/stdc++.h>
#define N 55
using namespace std;

int n;
char s[N];
int f[N][N];

int main()
{
	scanf("%s",s+1),n = strlen(s+1);
	memset(f,0x3f3f,sizeof f);
	for(int i = 1;i <= n;i++) 
	{
		f[i][i] = 1;
	}
	for(int k = 2;k <= n;k++)
	{
		for(int l = 1;l+k-1 <= n;l++)
		{
			int r = l+k-1;
			if(s[l] == s[r])f[l][r] = min(f[l+1][r],f[l][r-1]);
			for(int i = l;i < r;i++)
				f[l][r] = min(f[l][r],f[l][i]+f[i+1][r]);
		}
	}
	printf("%d\n",f[1][n]);
	return 0;
}
```
