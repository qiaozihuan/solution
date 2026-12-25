我们设 $dp_{i,j}$ 为在 $i$ 行 $j$ 列的矩阵里面的方案数。

然后我们考虑当前行 $i$ 的四种情况：

- 当前行 $i$ 不放，$dp_{i,j}$ 加上 $dp_{i-1,j}$。
- 当前行 $i$ 要放一个且是孤立点（四周无干扰，$4$ 个方向均可），$dp_{i,j}$ 加上 $dp_{i-1,j-1} \times 4j$。
- 当前行 $i$ 要放两个形成水平对，$dp_{i,j}$ 加上 $dp_{i-1,j-2} \times \frac{(j-1)j}{2}$。
- 当前行 $i$ 要放一个作为垂直对的下半部分（必须与上方某一行配对），$dp_{i,j}$ 加上 $dp_{i-2,j-1} \times (i-1)j$。

```cpp
#include<bits/stdc++.h>
#define N 3005
#define int long long
#define endl '\n'
#define mod 1000000007
using namespace std;

int n,m,dp[N][N];

signed main()
{
	scanf("%lld%lld",&n,&m);
	for(int i=0;i<=n;i++){
		dp[i][0]=1;
	}
	for(int i=0;i<=m;i++){
		dp[0][i]=1;
	}
	for(int i=1;i<=n;i++){
		for(int j=1;j<=m;j++){
			dp[i][j]=(dp[i-1][j]+4ll*dp[i-1][j-1]*j%mod)%mod;
			if(i>1) dp[i][j]=(dp[i][j]+1ll*dp[i-2][j-1]*(i-1)%mod*j%mod)%mod;
			if(j>1) dp[i][j]=(dp[i][j]+1ll*dp[i-1][j-2]*(j-1)%mod*j%mod*500000004ll%mod)%mod;
		}
	}
	printf("%lld",(dp[n][m]-1+mod)%mod);
	return 0;
}
```
