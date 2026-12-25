ix35 的耳分解做法太神仙了，所以介绍一个状压 dp 做法。

最后的答案一定是几个强连通分量加上一些重合的边（2 条边都连接 $u,v$ 则这两条边重合）构成，所以如果我们求出 $f_S$ 表示使点集 $S$ 中所有点强连通的最小花费后可以子集枚举在 $O(3^nm)$ 的复杂度内求出答案。所以我们现在只需要求出 $f_S$。

因为边权非负，所以如果少选一条边且不改变连通性的话一定少选最优，所以达到 $f_S$ 的边集所构成的子图一定是一个环或者几个环的并（如果是几个环的并则每两个环最多相交一个点）。我们先求出来所有环的答案，可以枚举环的起点，然后 $O(2^nn)$ 求出 $f_S$。对于环的并的情况再 $O(3^nn)$ 子集枚举求出。

最终复杂度 $O(3^n(n+m)+2^nn)$，远不如耳分解，所以建议去学习 ix35 的耳分解。

最后给出代码。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
const int N = 13,MX=1e9+1;
int n,m,f[1<<12],g[1<<12][12];
struct edge{int t,w;};
vector<edge> a[N];
int e[N][N];
signed main()
{
	int tt;
	cin>>tt;
	while(tt--)
	{
		cin>>n>>m;
		for(int i=1;i<=n;i++)a[i].clear();
		memset(f,0x3f,sizeof(f));
		memset(e,0x3f,sizeof(e));
		int x,y,z;
		for(int i=1;i<=m;i++)
		{
			cin>>x>>y>>z;
			a[x].push_back({y,z});
			a[y].push_back({x,z});
			e[x][y]=min(e[x][y],z);
			e[y][x]=min(e[y][x],z);
		}
		for(int i=1;i<=n;i++)e[i][i]=0;
		for(int s=1;s<=n;s++)
		{
			memset(g,0x3f,sizeof(g));
			g[1<<(s-1)][s-1]=0;
			for(int i=1;i<(1<<n);i++)
				for(int j=1;j<=n;j++)
				{
					if(g[i][j-1]>MX)continue;
					for(auto p:a[j])
						if(!(i&(1<<(p.t-1))))
						g[i|(1<<(p.t-1))][p.t-1]=min(g[i|(1<<(p.t-1))][p.t-1],g[i][j-1]+p.w);
					if(__builtin_popcount(i)>2)f[i]=min(f[i],g[i][j-1]+e[s][j]);
				}
		}
		for(int i=1;i<(1<<n);i++)
			for(int j=1;j<=n;j++)
				if(i&(1<<(j-1)))
					for(int p=((1<<n)-1)^i;p;p=(p-1)&(((1<<n)-1)^i))
						f[i|p]=min(f[i|p],f[i]+f[p|(1<<(j-1))]);
		for(int i=0;i<n;i++)g[1<<i][i]=0,f[1<<i]=0;
		for(int i=1;i<(1<<n);i++)
			for(int j=(i-1)&i;j;j=(j-1)&i)
			{
				int st=i^j,mi=1e9,smi=1e9;
				for(int p=1;p<=n;p++)
					if(st&(1<<(p-1)))
						for(auto u:a[p])
							if(j&(1<<(u.t-1)))
							{
								if(u.w<mi)smi=mi,mi=u.w;
								else smi=min(smi,u.w);
							}
				assert((j|st)==i);
				f[i]=min(f[i],f[j]+f[st]+mi+smi);
			}
		if(f[(1<<n)-1]<MX)cout<<f[(1<<n)-1]<<'\n';
		else cout<<"impossible\n";
	}
}
```
