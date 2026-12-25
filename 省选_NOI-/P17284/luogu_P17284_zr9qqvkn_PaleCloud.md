[题目传送门](https://www.luogu.com.cn/problem/P17284)
## 思路
::::info[建议略过]
打的太区了，$100+100+100+\mathbf5+100+0$。

题目名称顾名思义，~~想不出来~~。想出来了没写出来。
::::
考虑计数 dp。显然手玩样例后发现序列 $p'$ 是愚蠢序列当且仅当：
- $\displaystyle\sum_{i=1}^np'_i=n$，因为怎么操作总和一定不变。
- 如果位置 $i$ 操作了，则 $p'_{i-1}=p'_{i+1}=0,p'_i\ge2$。
- 如果位置 $i$ 没有操作，并且 $i-1$ 和 $i+1$ 也没有操作，那么 $p'_i=1$。并且显然的是，只有当 $p'_i=1$ 时才可能相邻。

所以设计 $f_{i,j,k}$ 表示填了前 $i$ 个位置，已经用的总和为 $j$，当前位置填 $k$。

显然第三维 $k$ 只需要判断是不是 $0/1$ 或者 $\ge2$。因为 $\ge2$ 都属于操作的。所以 $k\in\{0,1,2\}$。

考虑转移：
- $f_{i,j,0}=f_{i-1,j,0}+f_{i-1,j,1}+f_{i-1,j,2}$。
- $f_{i,j,1}=x_if_{i-1,j-1,0}+[i=j]\cdot x_if_{i-1,j-1,1}$。
- $f_{i,j,2}=\displaystyle\sum_{k=0}^{j-2}x_i^{j-k}f_{i-1,k,0}$

最终答案就是 $f_{n,n,0}+f_{n,n,1}+f_{n,n,2}$。

时间复杂度 $O(n^3)$。

优化。发现瓶颈再 $f_{i,j,2}$。注意到 $j$ 每次多 $1$ 都只会改变前面的指数。用一个变量递推即可。

时间复杂度 $O(n^2)$。空间第一位可以滚掉。空间复杂度 $O(n)$。所以开 `long long` 也不会爆空间。

$f$ 数组即代码中的 $dp$ 数组。
::::info[代码]
```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
const int N=8005,mod=1e9+7;
int n,dp[2][N][3];
signed main(){
	scanf("%lld",&n);
	dp[0][0][0]=1;
	for(int i=1,x;i<=n;i++){
		scanf("%lld",&x);
		int f1=i%2,f2=1-f1,sum=0;
		memset(dp[f1],0,sizeof(dp[f1]));
		for(int j=0;j<=n;j++){
			dp[f1][j][0]=(dp[f2][j][0]+dp[f2][j][1]+dp[f2][j][2])%mod;
			if(j!=0) dp[f1][j][1]=(dp[f2][j-1][0]*x%mod+(i==j)*dp[f2][j-1][1]*x%mod)%mod;
			if(j>1){
				sum=(sum*x%mod+dp[f2][j-2][0])%mod;
				dp[f1][j][2]=sum*x%mod*x%mod;
			}
		}
	}
	int f=n%2;
	printf("%lld",(dp[f][n][0]+dp[f][n][1]+dp[f][n][2])%mod);
	return 0;
}
```
::::
