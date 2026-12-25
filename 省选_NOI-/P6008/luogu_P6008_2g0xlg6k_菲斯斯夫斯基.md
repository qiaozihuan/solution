一种没有见过的 dp，记录一下。神 @[aioilit](https://www.luogu.com.cn/user/496021) 教会了我。

[P6008 [USACO20JAN] Cave Paintings P](https://www.luogu.com.cn/problem/P6008)。

自底向上进行 dp 是显然的，考虑对每个连通块计算贡献。

以样例为例，对于 `#.#...#.#` 有 $3$ 个连通块，每个联通块都有画和不画两种选择。

任意两个连通块不干扰，所以总方案是 $2^3=8$。

思考如何转移。现在多了一行 `#...#...#`，和刚刚那行连起来就只剩一个连通块了。所以可以看做这一层只有一个节点，有 $3$ 个儿子。

所以转移方程是很朴素的 $dp_x=1+\prod dp_i$。$i$ 是能与当前连通块 $x$ 相连的另一个连通块。$+1$ 是因为可以把整个连通块都画上。

用并查集维护即可，讲的可能不是很好，细节见代码吧。

```cpp
#include<bits/stdc++.h>
#define int long long
#define id(x,y) ((x-1)*m+y)
using namespace std;
const int N=1010,mod=1e9+7;
int n,m;
int a[N][N],f[N*N],dp[N*N];
int find(int k)
{
	return f[k]==k?k:f[k]=find(f[k]);
}
signed main()
{
	cin>>n>>m;
	for(int i=1;i<=n;i++)
		for(int j=1;j<=m;j++)
		{
			char c;
			cin>>c;
			a[i][j]=c=='.';
			f[id(i,j)]=id(i,j);
			dp[id(i,j)]=1;
		}
	for(int i=n;i>=1;i--)
	{
		for(int j=3;j<m;j++)
			if(a[i][j]&&a[i][j-1])
				f[find(id(i,j))]=find(id(i,j-1));//同一个连通块
		for(int j=2;j<m;j++)
			if(a[i][j]&&a[i+1][j])
			{
				int x=find(id(i,j)),y=find(id(i+1,j));
				if(x==y)continue;//同一个连通块无需转移
				f[y]=x;
				dp[x]*=dp[y],dp[x]%=mod;//不同的连通块不干涉，相乘即可
			}
		for(int j=2;j<m;j++)
			if(a[i][j]&&find(id(i,j))==id(i,j))
				dp[id(i,j)]++;//在根节点计算都画上的贡献
	}
	int ans=1;
	for(int i=1;i<=n;i++)
		for(int j=1;j<=m;j++)
			if(a[i][j]&&find(id(i,j))==id(i,j))
				ans*=dp[id(i,j)],ans%=mod;
	cout<<ans;
	return 0;
}
```
