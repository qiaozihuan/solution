### 题意
给定一个颜色序列，每次可以选择一个区间涂上任意颜色（会覆盖），求最少多少次可得此颜色序列。
## 思路
我们可以对先后两次涂色所在的段进行分讨：  

- 对于两个不交的段，最好的方法便是直接涂上。
- 对于两个包含的段，一定是先涂长的再涂短的，因为如果先涂短的再涂长的，那么短的就被覆盖上了，浪费了一次涂色。
- 对于两次相交的段，我们可以转化为两个不交的段（如下图，数字为次数，颜色为涂的颜色）。  
![](https://cdn.luogu.com.cn/upload/image_hosting/bfta6kul.png)

所以我们发现：对于两个**最优**的涂色段，**要么包含要么不交**！并且包含的情况**无后效性**！

设 $dp_{l,r}$ 表区间 $[l,r]$ 至少涂多少次。

- 当 $l=r$ 时，有 $dp_{l,r}=1$。
- 当 $l<r$ 时，若 $col_l = col_r$ 则考虑包含的情况（因为不交会多出中间的代价，不如包含），我们可以等价于从 $[l,r-1]$ 延申出来一个 $col_i$ 所以有 $dp_{l,r}=dp_{l,r-1}$。
- 当 $l<r$ 时，若 $col_l \ne col_r$ 只能选不交的，易得 $dp_{l,r}=\min dp_{l,i}+dp_{i+1,r} (l \le i < r)$。
## 代码
```
#include <bits/stdc++.h>
using namespace std;

namespace akak
{
	char A[60];
	int dp[60][60];
	int main()
	{
		cin>>A+1;
		int len=strlen(A+1);
		for(int i=0;i<len;i++)
		{
			for(int j=1;j<=len-i;j++)
			{
				int r=j+i;
				if(i==0)dp[j][r]=1;
				else if(A[j]==A[r])dp[j][r]=min(dp[j+1][r],dp[j][r-1]);
				else 
				{
					dp[j][r]=1e9;
					for(int k=j;k<r;k++)
					{
						dp[j][r]=min(dp[j][r],dp[j][k]+dp[k+1][r]);
					}
				}
			}
		}
		
		cout<<dp[1][len];
		return 0;
	} 
}
int main()
{

	akak::main();
	return 0;
}


```
