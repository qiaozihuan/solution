赛时 1.5h 左右过了。想不通 D 为什么过的这么少，感觉比 H、J 都难。

考虑区间 dp：$dp_{i,j,0/1}$ 表示折整齐 $i\sim j$ 的最小次数/代价和。转移时枚举折叠点 $k$ 即可。

然而时间是 $O(n^3)$ 的。观察到：当两个折叠点 $k_1,k_2$ 在 $i,j$ 的中点的同侧，且 $k_1$ 离中点比 $k_2$ 更近时，选取 $k_1$ 的代价更小，且选取 $k_1$ 后剩下的串是选取 $k_2$ 后剩下的串的子串。故 $k_1$ 必然优于 $k_2$。

因此，只需分别记录在中点左/右侧，且离中点最近的折叠点。

# 代码

实现上需要开一个数组 $g_{i,j}$ 表示 $i\sim j$ 是否能被折叠。

然后设 $f_{i,j,0/1}$ 表示离 $i\sim j$ 的中点最近的，且在 $i\sim j$ 的中点左/右侧的折叠点。

考场代码：

```cpp
#include<bits/stdc++.h>
#define N 5000
using namespace std;
int n,r[N+5],g[N+5][N+5],f[N+5][N+5][2];
int dp[N+5][N+5][2];
bool a[N+5];
string s;
int main()
{
//	ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);
	cin>>n>>s;s=' '+s;
	for(int i=1;i<=n;i++) a[i]=(s[i]=='^');
	for(int i=1;i<=n;i++)
		for(int j=0;;j++)
			if(j==0||i-j>=1&&i+j<=n&&a[i-j]!=a[i+j]) g[i-j][i+j]=1;
			else break;
//	cout<<'A';
	for(int i=1;i<=n;i++)
		for(int j=i;j<=n;j++)
			if(g[i][j]) f[i][j][0]=(i+j)/2;
			else f[i][j][0]=f[i][j-1][0];
//	cout<<'A';
	for(int j=n;j>=1;j--)
		for(int i=j;i>=1;i--)
			if(g[i][j]) f[i][j][1]=(i+j)/2;
			else f[i][j][1]=f[i+1][j][1];
/*	for(int i=1;i<=n;i++)
		for(int j=i;j<=n;j++)
			cout<<i<<' '<<j<<':'<<f[i][j][0]<<' '<<f[i][j][1]<<endl;*/
	for(int i=1;i<=n;i++) dp[i][i][0]=1;
	for(int c=1;c<n;c++)
		for(int i=1,j=c+1;j<=n;i++,j++)
		{
			int l1=f[i][j][0]+1,r1=f[i][j][1]-1;
			if(dp[i][r1][0]<dp[l1][j][0])
				dp[i][j][0]=dp[i][r1][0]+1,
				dp[i][j][1]=dp[i][r1][1]+(r1+1-i)-(j-r1-1);
			else if(dp[i][r1][0]>dp[l1][j][0])
				dp[i][j][0]=dp[l1][j][0]+1,
				dp[i][j][1]=dp[l1][j][1]+(j-l1+1)-(l1-1-i);
			else if(dp[i][r1][1]+(r1+1-i)-(j-r1-1)
			<dp[l1][j][1]+(j-l1+1)-(l1-1-i))
				dp[i][j][0]=dp[i][r1][0]+1,
				dp[i][j][1]=dp[i][r1][1]+(r1+1-i)-(j-r1-1);
			else 
				dp[i][j][0]=dp[l1][j][0]+1,
				dp[i][j][1]=dp[l1][j][1]+(j-l1+1)-(l1-1-i);
		}
	cout<<dp[1][n][0]<<' '<<dp[1][n][1];
	return 0;
}
```
