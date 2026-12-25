### Solution

提供一个不用组合数学的简单做法。

考虑直接令 $f_{i,j}$ 表示在大小为 $i\times j$ 的矩形中题目所求答案。

不妨以第 $j$ 列的状态进行转移：

- 第 $j$ 列不放帐篷。

- 第 $j$ 列只放一个帐篷，且帐篷所在行无其他帐篷。

- 第 $j$ 列只放一个帐篷，且帐篷所在行存在一个其他帐篷。

- 第 $j$ 列有两个帐篷。

由此得到：

$$f_{i,j}=f_{i-1,j}+4j\times f_{i-1,j-1}+\dfrac{j(j-1)}{2}\times f_{i-1,j-2}+(i-1)j\times f_{i-2,j-1}$$

初值：$f_{x,0}=f_{0,x}=1(0\le x\le\max\{n,m\})$。

### Code

```cpp
#include<bits/stdc++.h>
#define int long long
#define N 3005
using namespace std;
const int M=1e9+7;
int n,m,dp[N][N];
signed main(){
	ios::sync_with_stdio(false);
	cin>>n>>m;
	for(int i=0;i<=m;i++) dp[0][i]=1;
	for(int i=0;i<=n;i++) dp[i][0]=1;
	for(int i=1;i<=n;i++){
		for(int j=1;j<=m;j++){
			dp[i][j]=dp[i-1][j]+4*j*dp[i-1][j-1]%M;
			if(j>=2) dp[i][j]+=j*(j-1)/2*dp[i-1][j-2]%M;
			if(i>=2) dp[i][j]+=(i-1)*j*dp[i-2][j-1]%M;
			dp[i][j]%=M;
		}
	}
	cout<<(dp[n][m]-1+M)%M;
	return 0;
}
```
