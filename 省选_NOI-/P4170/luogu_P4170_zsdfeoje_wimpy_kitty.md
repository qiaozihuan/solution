### 题意
题目是给你一种操作，这个操作就是把 $l \le i \le r$ 的 $a_i$ 全部变成同样的字母，求变成题目给定的序列的最少次数是多少。（原本的序列没有进行过一次操作）

### 思路
我们定义 $dp_{i,j}$ 表示其子序列 $a_{i,j}$ 要满足条件的操作次数，显而易见 $dp_{1,n}$ 就是我们的答案，而因为 $n \le 50$ 所以我们可以想到区间 dp，我们就会去推转移式子：

对于一个区间 $[l,r]$ 我们分两类，如果 $a_l = a_r$ 则我们可以从 $dp_{l+1,r}$ 和 $dp_{l,r-1}$ 中去转移，我们想怎么转移：如果两边的值相等，则我们总是涂了最左边**和**最右边的，而两个子状态都是图了最左边**或者**最右边的，所以：$dp_{l,r} = \min(dp_{l,r-1},dp_{l+1,r})$，我们考虑另一种情况如果 $a_i \neq a_j$，则我们使用普通的区间dp，寻找一个最小的 $k$ 即可，就此我们已经推出了转移式子了。

### Code
```cpp
#include<bits/stdc++.h>
using namespace std;
char s[509];
int n=1,dp[509][509];
int main()
{
	while(cin>>s[n]) n++;
	n--;
	memset(dp,0x3f,sizeof(dp));
	for(int i=1;i<=n;i++) dp[i][i]=1;
	for(int len=1;len<=n;len++)
		for(int l=1;l<=n;l++)
		{
			int r=l+len-1;
			if(s[l]==s[r])
				dp[l][r]=min(dp[l][r],min(dp[l+1][r],dp[l][r-1]));
			else 
				for(int i=l;i<r;i++)
					dp[l][r]=min(dp[l][r],dp[l][i]+dp[i+1][r]);
		}
	cout<<dp[1][n];
	return 0;
}
```
