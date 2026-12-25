本文将同步发表于[博客园](https://www.cnblogs.com/cwxcplh/p/23209560)。

[题面](https://www.luogu.com.cn/problem/P12742)

忘了初始条件了然后一直没调出来（当然转移方程也有点小问题）。

在图上统计路径方案数，这东西一看就很 DP 啊好吧。数据范围这么小？那我们直接设 $ans_{i,j,d}$ 表示从 $i$ 走到 $j$，经过 $d$ 条边，$i,j$ 不允许重复走的方案数。

当然这个 DP 显然不能直接转移，因为题目中说了 $i,j$ 虽然不能重复走，但是中间的点可以，直接转移相当于也钦定了中间的点不能重复走。

考虑再设一个削弱版的 DP。通过观察你会发现如果只有一头不允许重复走似乎是好转移的，那么我们考虑设 $f_{i,j,d}$ 表示 $j$ 可以重复走时的方案数，$f$ 的转移很显然是 $f_{i,j,d}\to f_{i,v,d+1}$ 的形式的（其中 $v$ 是 $j$ 的相邻节点）。

我们考虑这个东西怎么用来计算答案。你会发现我们可以容斥！我们用可以重复经过结尾的方案减去一定经过结尾的方案，那么就只剩下了不重复经过结尾的方案。

因此我们设 $g_{i,j,d}$ 表示从 $i$ 出发，不经过 $j$（**注意这里必须有这一维，因为你不能重复经过起点**），走 $d$ 步回到 $i$ 的方案数，于是我们得到了 $ans$ 的转移应该是形如：

$$ans_{i,j,d}=f_{i,j,d}-\sum_{k=1}^{d-1}ans_{i,j,k}\times g_{j,i,d-k}$$

新的问题来了：$g$ 怎么转移？

因为有一个不经过 $j$ 的限制，所以这个转移看上去似乎很麻烦。那么我们可不可以再用一次容斥呢？显然是可以的。我们用不限制的方案减去经过 $j$ 的方案就是不经过 $j$ 的方案了。

因此我们再设 $h_{i,j,d}$ 表示从 $i$ 走到 $j$，没有任何限制，走 $d$ 步的方案数。那么转移时我们考虑你最后一次走到 $j$ 的方案数，显然是 $h_{i,j,k}\times f_{j,i,d-k}$。那么我们就得到了转移：

$$g_{i,j,d}=h_{i,i,d}-\sum_{k=1}^{d-1}h_{i,j,k}\times f_{j,i,d-k}$$

最后再考虑这个 $h$，因为 $h$ 没有任何限制，所以 $h$ 的转移应该跟 $f$ 差不多，是形如 $h_{i,j,d}\to h_{i,v,d+1}$ 的一个东西。

代码：

```cpp
const int N=106,D=56;
int n,m,mod,ans[N][N][D],f[N][N][D],g[N][N][D],h[N][N][D];
vector<int>v[N];
signed main()
{
	n=read(),m=read(),mod=read();
	for(int i=1,x,y;i<=m;i++)
	{
		x=read(),y=read();
		v[x].push_back(y);
		ans[x][y][1]=f[x][y][1]=h[x][y][1]=1;
	}
	for(int d=1;d<50;d++)
	{
		for(int i=1;i<=n;i++)
		{
			for(int j=1;j<=n;j++)
			{
				for(auto k:v[j])
				{
					h[i][k][d+1]=(h[i][k][d+1]+h[i][j][d])%mod;
					if(k==i)
					{
						continue;
					}
					if(i==j)
					{
						continue;
					}
					f[i][k][d+1]=(f[i][k][d+1]+f[i][j][d])%mod;
				}
			}
		}
	}
	for(int d=2;d<=50;d++)
	{
		for(int i=1;i<=n;i++)
		{
			for(int j=1;j<=n;j++)
			{
				if(i==j)
				{
					continue;
				}
				g[i][j][d]=h[i][i][d];
				for(int k=1;k<d;k++)
				{
					g[i][j][d]=(g[i][j][d]-h[i][j][k]*f[j][i][d-k]%mod+mod)%mod;
				}
			}
		}
	}
	for(int d=2;d<=50;d++)
	{
		for(int i=1;i<=n;i++)
		{
			for(int j=1;j<=n;j++)
			{
				if(i==j)
				{
					continue;
				}
				ans[i][j][d]=f[i][j][d];
				for(int k=1;k<d;k++)
				{
					ans[i][j][d]=(ans[i][j][d]-ans[i][j][k]*g[j][i][d-k]%mod+mod)%mod;
				}
			}
		}
	}
	int q=read();
	while(q--)
	{
		write(ans[read()][read()][read()]);
		putchar('\n');
	}
	return 0;
}
```
