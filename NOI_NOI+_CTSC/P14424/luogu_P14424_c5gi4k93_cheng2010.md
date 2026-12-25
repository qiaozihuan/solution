竟是无人区。

题面看晕了的可以看这张图。

![](https://cdn.luogu.com.cn/upload/image_hosting/rsjvs133.png)

由于走得路径可能会很复杂，考虑对于每个邮戳站分开考虑。

首先，最后肯定是乘坐动向列车去往 $n+1$ 站台，但是中途可能乘坐西向列车回去盖邮戳，但最终仍然要回到东向列车。

于是如果走 $U+E$，那么一定会有 $D+V$ 走回来。

换言之就是 $U+E$ 与 $D+V$ 是匹配的！考虑对着这个 dp。

设 $f_{i,j}$ 为前 $i$ 个站有 $j$ 个 $U+E$ 没有匹配的最小代价。

容易有转移：$f_{i,j}=\min\{f_{i-1,j}+D+E,f_{i-1,j-1}+D+V,f_{i-1,j+1}+E+U,f_{i-1,j}+U+V\}$，注意边界条件。

但这够了吗？显然不够，因为一个点可能被多次经过用来绕，所以还有转移：$f_{i,j}=\min\{f_{i,j-1}+D+V,f_{i,j+1}+E+U\}$。

但这对就了吗？不对！$T$ 去哪了？？

用贡献提前计算的思想，每多一个 $j$ 就要耗费两次 $T$，一次去一次回，所以算完后给 $f_{i,j}$ 加上 $2jT$ 即可。

答案就是 $f_{n,0}+(n+1)T$，因为最直接走的那一次我们没算。

:::info[code]
```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int N=3e3+7;
int n,T;
int w[4][N];
int f[N][N];
signed main()
{
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	cin>>n>>T;
	for(int i=1;i<=n;i++)
	{
		int u,v,d,e;
		cin>>u>>v>>d>>e;
		w[0][i]=d+e;
		w[1][i]=u+v;
		w[2][i]=e+u;
		w[3][i]=d+v;
	}
	memset(f,0x3f,sizeof(f));
	f[0][0]=0;
	for(int i=1;i<=n;i++)
	{
		for(int j=1;j<=n;j++)
			f[i][j]=min(f[i][j],f[i-1][j]+w[0][i]);
		for(int j=0;j<=n;j++)
			f[i][j]=min(f[i][j],f[i-1][j]+w[1][i]);
		for(int j=0;j<n;j++)
			f[i][j]=min(f[i][j],f[i-1][j+1]+w[2][i]);
		for(int j=1;j<=n;j++)
			f[i][j]=min(f[i][j],f[i-1][j-1]+w[3][i]);
		for(int j=1;j<=n;j++)
			f[i][j]=min(f[i][j],f[i][j-1]+w[3][i]);
		for(int j=n-1;j>=0;j--)
			f[i][j]=min(f[i][j],f[i][j+1]+w[2][i]);
		for(int j=0;j<=n;j++)
			f[i][j]+=2*j*T;
	}
	cout<<f[n][0]+T*(n+1);
}
```

:::
