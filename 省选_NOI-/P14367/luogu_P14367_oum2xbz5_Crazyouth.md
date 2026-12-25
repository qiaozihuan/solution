两年前被搬到过模拟赛里面的题目。

## 分析

考虑到一列放下两个帐篷之后就不能再放，其实相当于删除这一列，因此直接令 $f_{i,j}$ 表示网格大小是 $i$ 行 $j$ 列的方案数。

按行 dp。对于 $f_{i,j}$ 有四种转移：

- 这一行什么都不放，直接删除该行，$f_{i,j}\xleftarrow+f_{i-1,j}$。
- 这一行放一个任意方向的帐篷并立即删除该列与该行，$f_{i,j}\xleftarrow+f_{i-1,j-1}\times 4\times j$。
- 这一行和之前 $i-1$ 行各放一个帐篷，等价于删除两行一列，$f_{i,j}\xleftarrow+f_{i-2,j-1}\times (i-1)\times j$。
- 这一行放两个帐篷，等价于删除两列一行，$f_{i,j}\xleftarrow+f_{i-1,j-2}\times \binom j2$。

边界值为所有 $i\times j=0$ 的 $f$ 值都为 $1$ 代表空着。最后答案要减一去掉什么都不放的一种。

## AC Code
```cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long
const int N=3010;
const int mod=1e9+7;
int f[N][N];
signed main()
{
	int n,m;
	cin>>n>>m;
	for(int i=0;i<=n;i++) f[i][0]=1;
	for(int i=1;i<=m;i++) f[0][i]=1;
	for(int i=1;i<=n;i++)
	for(int j=1;j<=m;j++)
	{
		f[i][j]=f[i-1][j]+f[i-1][j-1]*j*4+f[i-1][j-2]*j*(j-1)/2;
		if(i>1) f[i][j]+=f[i-2][j-1]*(i-1)*j;
		f[i][j]%=mod; 
	}
	cout<<f[n][m]-1;
}
