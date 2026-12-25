第一次做 DP of DP。被人类智慧深深震撼到了。

首先我们来考虑一个问题：给你一个序列，让你求每种排列下的 LIS。常规方法肯定是直接暴力枚举所有情况然后一个一个算，但是这样的话时间复杂度直接大的飞起。因此我们可以考虑插入数字，也就是我一个一个插入数字，然后看看当前情况下的 LIS 是多少。

设 $dp_{i,j}$ 表示已经插入前 $i$ 个数字（这里从小到大枚举），前 $j$ 个数字的 LIS 是多少。枚举最后一个数字的位置在 $x$。转移如下：

$$dp_{i+1,j}=\begin{cases}dp_{i,j}&x>j\\dp_{i,j-1}+1&x=j\\\max\{dp_{i+1,x},dp_{i,j-1}\}&x<j\end{cases}$$

简单解释一下：如果我当前插入的这个数字所在位置超出了我的计算范围，那么就跟之前的一样；如果正好在右端点上，因为当前我插入的数字一定是最大的数字，所以只需要在其余 $j-1$ 个数字里面算出 LIS 再加一就行；如果在计算范围内，一种是考虑了当前插入的这个数字，即 $dp_{i+1,x}$，另一种就是直接忽略它，即 $dp_{i,j-1}$。

然而因为不确定性，所以对于任意的一对 $(i,j)$，$dp_{i,j}$ 有很多种转移方式，也就有很多种答案。不过我们这里先假设每次的 $x$ 都固定下来了，即选定了一种转移方案。

那么观察这个 DP，你如果写一份代码出来然后输出 $dp$ 的值就会发现：$i$ 相同的情况下 $dp_{i,j}$ 的差分数组是一个 01 数组。当然用数学归纳法也能证明出来。

因此我们可以设 $f_{i,s}$ 表示 $dp$ 数组第 $i$ 行的差分数组是 $s$ 这种状态时的方案数是多少。因为差分数组一定是一个 01 数组，所以我们可以直接二进制枚举。

那么我们考虑每次这个 01 数组是怎么被重新构造的。看图：

![](https://cdn.luogu.com.cn/upload/image_hosting/fy2tcs3j.png)

其中上面的方格代表 $i-1$ 行的 DP 数组，下面的方格代表 $i$ 行的 DP 数组。那么根据转移方程，我们可以知道转移过程就是红线连接的两边的方格。而中间空的方格就是 $x$ 的位置。

因此在 $x$ 之前的差分数组保持不变。然后考虑第 $x$ 位的转移：从转移方程来看，实际上就是把这一行前一个的 DP 值加了个 $1$，因此第 $x$ 位的差分的值变为 $1$。而对于后半部分：因为要取前缀最大值，所以对于第一个数字是 $1$ 的位置来说，它的值其实应该变成和前缀最大值一样的值，所以这个位置的差分数应该变成 $0$。其他保持不变。

题目中还说要把 $a$ 数组中的所有数升序排进序列。所以我们提前把 $a$ 排序（这里题目中说了保证升序所以不用排），然后修改一下 $f$ 的状态数为 $f_{i,j,s}$ 表示前 $i$ 个数字，已经放到 $a_j$ 且下一个放 $a_{j+1}$，差分数组为 $s$ 时的方案数。然后这个 $j$ 也很好转移，这里不多讲。

因为最后的 LIS 必须正好是 $k$，所以实际上就是 $\operatorname{popcount}(s)=k$ 时才计数。因为此时的 LIS 就是差分数组的前缀和，也就是 $1$ 的个数。

代码：

```cpp
#include<bits/stdc++.h>
#define int long long
#define code using
#define by namespace
#define plh std
code by plh;
namespace fastio
{
	inline int read()
	{
		int z=0,f=1;
		char c=getchar();
		if(c==EOF)
		{
			exit(0);
		}
		while(c<'0'||c>'9')
		{
			if(c==EOF)
			{
				exit(0);
			}
			if(c=='-')
			{
				f=-1;
			}
			c=getchar();
		}
		while(c>='0'&&c<='9')
		{
			z=z*10+c-'0';
			c=getchar();
		}
		return z*f;
	}
	inline void write(int x)
	{
		if(x<0)
		{
			putchar('-');
			x=-x;
		}
		static int top=0,stk[106];
		while(x)
		{
			stk[++top]=x%10;
			x/=10;
		}
		if(!top)
		{
			stk[++top]=0;
		}
		while(top)
		{
			putchar(char(stk[top--]+'0'));
		}
	}
	inline void write(string s)
	{
		for(auto i:s)
		{
			putchar(i);
		}
	}
}
using namespace fastio;
int n,k,pos[16],f[16][16][(1<<15)+6];
signed main()
{
	n=read(),k=read();
	for(int i=1;i<=k;i++)
	{
		pos[read()]=i;
	}
	f[1][0][1]=f[1][1][1]=1;
	for(int i=1;i<n;i++)
	{
		for(int j=0;j<i;j++)
		{
			for(int s=1;s<(1<<i);s++)
			{
				int val=f[i][j][s];
				if(!val)
				{
					continue;
				}
				for(int x=0;x<=i;x++)
				{
					if(pos[i+1]>1&&x<=j)
					{
						continue;
					}
					int l=s&((1<<x)-1)|(1<<x),r=s>>x;
					r^=(r&-r);
					f[i+1][pos[i+1]?x:(j+(x<=j?1:0))][l|(r<<x+1)]+=val;
				}
			}
		}
	}
	int ans=0;
	for(int i=0;i<n;i++)
	{
		for(int j=1;j<(1<<n);j++)
		{
			if(__builtin_popcount(j)==k)
			{
				ans+=f[n][i][j];
			}
		}
	}
	write(ans);
	return 0;
}
```
