社贡掉完了，水篇题解。

## 思路

看到生成树数量，考虑矩阵树定理。

容易发现平均值即为 $\sum\prod W_p$ 除以方案数。

方案数就是最基本的矩阵树定理，而 $\sum\prod W_p$ 是带权无向图的矩阵树定理，也可以理解为拆成 $W_p$ 条重边后的方案数。

跑两遍矩阵树定理，时间复杂度 $O(n^3)$。

## 代码

:::success[P15857 [蓝桥杯第二届国际赛] 资源运输]
```cpp
int det(int a[N][N],int n)
{
	int ans=1,f=1;
	for(int i=1;i<=n;i++)
		for(int j=i+1;j<=n;j++)
		{
			while(a[i][i])
			{
				int tmp=a[j][i]/a[i][i];
				for(int k=i;k<=n;k++)
					a[j][k]=(a[j][k]-tmp*a[i][k]%mod+mod)%mod;
				for(int k=1;k<=n;k++)
					swap(a[i][k],a[j][k]);
				f=-f;
			}
			for(int k=1;k<=n;k++)
				swap(a[i][k],a[j][k]);
			f=-f;
		}
	for(int i=1;i<=n;i++)
		ans=ans*a[i][i]%mod;
	return (ans*f%mod+mod)%mod;
}
signed main()
{
	cin.tie(nullptr)->sync_with_stdio(false);
	// __BEGIN_MULTITEST__
	cin>>n>>m;
	for(int i=1;i<=m;i++)
	{
		int u,v,w;
		cin>>u>>v>>w;
		a[u][u]+=w;
		a[u][v]-=w;
		a[v][v]+=w;
		a[v][u]-=w;
		b[u][u]++;
		b[u][v]--;
		b[v][v]++;
		b[v][u]--;
	}
	cout<<1ll*det(a,n-1)*quick_pow(det(b,n-1),mod-2)%mod<<'\n';
	// __END_MULTITEST__
	return 0;
}
```
:::
