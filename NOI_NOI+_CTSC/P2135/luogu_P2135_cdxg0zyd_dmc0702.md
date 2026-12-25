# P2135
## 分析
一道区间 dp 的题。$dp_{i,j,k}$ 表示在 $i$ 到 $j$ 区间中，$j$ 右边有 $k$ 个与 $j$ 相同颜色的方块时的最大分数。此时可得出两种状态转移方程：

1.$dp_{i,j,k}=dp_{i,j-1,0}+(b_j+k)\times(b_j+k)$

2.$dp_{i,j,k}=\max(dp_{i,j,k},dp_{i,p,k+b_j}+dp_{p+1,j-1,0})$
## 代码

```cpp
#include<bits/stdc++.h>
using namespace std;
int a[55],b[55],dp[55][55][1005],s;
int main(){
	ios::sync_with_stdio(false),cin.tie(0);
	int m;
	cin>>m;
	for(int i=1;i<=m;i++)cin>>a[i];
	for(int i=1;i<=m;i++)cin>>b[i],s+=b[i];
	for(int len=1;len<=m;len++){
		for(int i=1;i+len-1<=m;i++){
			int j=i+len-1;
            for(int k=0;k<=s;k++)dp[i][j][k]=max(dp[i][j-1][0]+(b[j]+k)*(b[j]+k),dp[i][j][k]);
			for(int p=i;p<j-1;p++)
				if(a[p]==a[j])
					for(int k=0;k<=s;k++)
						dp[i][j][k]=max(dp[i][j][k],dp[i][p][k+b[j]]+dp[p+1][j-1][0]);
		}
	}
	cout<<dp[1][m][0];
	return 0;
}
```
