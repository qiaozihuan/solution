轮廓线 DP 板子，不会轮廓线的可以看[这个](https://www.luogu.com.cn/article/f4gtskp9)。
## 做法
注意到 $n\times m\le 400$，较小值 $\le 20$。考虑状压，首先定义 $f_{x,y,msk},g_{x,y,msk}$ 表示处理到第 $(x,y)$，它的轮廓线是 $msk$ 的最大值和方案数。

而转移的时候只需要前一个和当前一个两个状态，所以滚动压掉前两维。

考虑人人为我的转移，现在要计算如图中绿色格子。

注意，实现上要保证 $m\le n$，这样才能状压。图中 $m>n$ 只是演示转移过程。

![](https://cdn.luogu.com.cn/upload/image_hosting/5fcnb0ri.webp)

这里使用如图标号方式。

![](https://cdn.luogu.com.cn/upload/image_hosting/6kybm005.webp)

首先令绿色格子为 $(x,y)$。


如果 $c_{x,y}\ne 2$。那么考虑绿色格子为无打开服务器或无服务器的状态。

首先考虑轮廓线的变化。$(x,y-1)$ 的轮廓线的第 $y$ 个表示的是 $(x-1,y)$ 的状态。对于 $(x,y)$ 的轮廓线而言，第 $y$ 个应该表示的是 $(x,y)$ 也就是自己的状态。

并且当前考虑绿色无服务器，那么将 $(x,y-1)$ 的 $msk$ 的第 $y$ 个赋值为 $0$ 即可。

发现，对于是 $y=1$。上一个是 $(x-1,m)$ 的情况，轮廓线也满足这个转移。

::::info[示例]{open}
```cpp
//k 是前一个的轮廓线
//p 是前一个存在的位置
//p^1 是当前计算的状态存在的位置
if(d[i][j]!='2')//非必选 
{
    int nm=k&~(1<<(j-1));//将第 j 个位置赋值为 0
    
    if(f[p^1][nm]==-1||f[p^1][nm]<f[p][k])//更新最大值
    {
        f[p^1][nm]=f[p][k];
        g[p^1][nm]=g[p][k];
    }
    else if(f[p^1][nm]==f[p][k])//累计方案数
    {
        g[p^1][nm]=(g[p^1][nm]+g[p][k])%mod;
    }
}
```
::::

如果 $c_{x,y}\ne 0$。那么考虑绿色格子为打开服务器的状态。

依旧是考虑轮廓线的变化，将第 $y$ 个赋值为 $1$ 即可。不过在此之前要先判断相邻是否有打开的服务器，左边一个是轮廓线的第 $y-1$ 个，上面一个是修改前轮廓线的第 $y$ 个。注意如果不存在左边或上边特判即可。

::::info[示例]{open}
```cpp
if(d[i][j]!='0')//可选 
{
	int up=(i==1)||!(k&(1<<(j-1)));
	int lf=(j==1)||!(k&(1<<(j-2)));
	
	if(up&&lf)//上边和左边没有开启的电脑 
	{
		int nm=k|(1<<(j-1)),nv=f[p][k]+(d[i][j]=='1');//选择这个位置并考虑更新 
    
		if(f[p^1][nm]==-1||f[p^1][nm]<nv)
		{
			f[p^1][nm]=nv;
			g[p^1][nm]=g[p][k];
		}
		else if(f[p^1][nm]==nv)
		{
			g[p^1][nm]=(g[p^1][nm]+g[p][k])%mod;
		}
	}
}
```
::::

最后答案就是在最终 $f_{p,msk}$ 中取最大和其对应的 $g_{p,msk}$。注意如果有相同的最大值方案数要累加。

时间复杂度 $O(nm\times 2^m)$，空间复杂度 $O(nm+2^m)$。

## 代码
::::success[Accepted code]
```cpp
#include<bits/stdc++.h>
using namespace std;
#define int unsigned int
const int N=410,mod=998244353;
int f[2][1<<20],g[2][1<<20];
int n,m;
char c[N][N],d[N][N];
signed main()
{
//	freopen("square.in","r",stdin);
//	freopen("square.out","w",stdout);
	ios::sync_with_stdio(0);
	cin.tie(0);
	cout.tie(0);
	cin>>n>>m;
	for(int i=1;i<=n;i++)for(int j=1;j<=m;j++)cin>>c[i][j];
	
	if(n<m)
	{
		swap(n,m);
		for(int i=1;i<=n;i++)
		{
			for(int j=1;j<=m;j++)
			{
				d[i][j]=c[j][i];
			}
		}
	}
	else 
	{
		for(int i=1;i<=n;i++)
		{
			for(int j=1;j<=m;j++)
			{
				d[i][j]=c[i][j];
			}
		}
	}
	memset(f,-1,sizeof f);
	f[0][0]=0;
	g[0][0]=1;
	int p=0;
	for(int i=1;i<=n;i++)
	{
		for(int j=1;j<=m;j++)
		{
			memset(f[p^1],-1,sizeof f[p^1]);
			memset(g[p^1],0,sizeof g[p^1]);
			for(int k=0;k<(1<<m);k++)
			{
				if(f[p][k]==-1)continue;
				int v=f[p][k],w=g[p][k];
				
				if(d[i][j]!='2')//非必选 
				{
					int nm=k&~(1<<(j-1));
					if(f[p^1][nm]==-1||f[p^1][nm]<v)
					{
						f[p^1][nm]=v;
						g[p^1][nm]=w;
					}
					else if(f[p^1][nm]==v)
					{
						g[p^1][nm]=(g[p^1][nm]+w)%mod;
					}
				}
				if(d[i][j]!='0')//可选 
				{
					int up=(i==1)||!(k&(1<<(j-1)));
					int lf=(j==1)||!(k&(1<<(j-2)));
					if(up&&lf)//上边和左边没有开启的电脑 
					{
						int nm=k|(1<<(j-1)),nv=v+(d[i][j]=='1');//选择这个位置并考虑更新 
						if(f[p^1][nm]==-1||f[p^1][nm]<nv)
						{
							f[p^1][nm]=nv;
							g[p^1][nm]=w;
						}
						else if(f[p^1][nm]==nv)
						{
							g[p^1][nm]=(g[p^1][nm]+w)%mod;
						}
					}
				}
			}
			p^=1;
		}
	}
	int best=0,ans=0;
	for(int k=0;k<(1<<m);k++)
	{
		if(f[p][k]==-1)continue;
		if(f[p][k]>best)
		{
			best=f[p][k];
			ans=g[p][k];
		}
		else if(f[p][k]==best)
		{
			ans=(ans+g[p][k])%mod;
		}
	}
	cout<<best<<" "<<ans<<"\n";
	return 0;
}
```
::::
