## Question Description

有一个长度为 $n$ 的初始值均为 0 的序列 $a$，每次操作可以将其中任意一个子段中所有值改为一个任意值。

现给定一个长度为 $n$ 的目标序列 $b$，求最少操作次数。\
[P7414 \[USACO21FEB\] Modern Art 3 G](https://www.luogu.com.cn/problem/P7414)

## Solution

此题为区间 DP ，做法类似于石子合并。

### 设计 DP 数组

$f_{i,j}$ 表示画 (抄) 完 $[i , j]$ 这一段区间的最小染色次数。\
显然 $f_{1,n}$ 即为答案。

### 初始化

显然初始化为

$$
f_{i,j} = \begin{cases}
1 & i = j \\
∞ & i \neq j \\
\end{cases}
$$

### 动态转移

1. 先枚举长度与左端点，计算右端点，再枚举中间节点 $k$。

2. 如果 $color_l = color_r$\
   那么 $f_{l,r} = \operatorname{min}( f_{l,r} , f_{l,k} + f_{k + 1,r} - 1 )$\
   否则 $f_{l,r} = \operatorname{min}( f_{l,r} , f_{l,k} + f_{k + 1,r} )$

综上转移方程为

$$
f_{l,r} = \begin{cases}
\operatorname{min}( f_{l + 1,r} , f_{l,r - 1} ) & color_l = color_r \\
\operatorname{min}_{k = l}^{j - 1} f_{l,k} + f_{k + 1,r} & color_l \neq color_r\\
\end{cases}
$$

## Code

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=300+10;
int f[N][N];
int n,color[N];
int main()
{
	cin>>n;
	for(int i=1;i<=n;i++) cin>>color[i];
	for(int i=1;i<=n;i++)
		for(int j=1;j<=n;j++) f[i][j]=1e8;
	for(int i=1;i<=n;i++) f[i][i]=1;
	for(int len=2;len<=n;len++)
	{
		for(int l=1;l+len-1<=n;l++)
		{
			int r=l+len-1;
			for(int k=l;k<r;k++)
			{
				if(color[l]==color[r]) f[l][r]=min(f[l][r],f[l][k]+f[k+1][r]-1);
				else f[l][r]=min(f[l][r],f[l][k]+f[k+1][r]);
			}
		}
	}
	cout<<f[1][n]<<endl;
	return 0;
}
```
