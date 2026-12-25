[原题链接](https://www.luogu.com.cn/problem/P3462)

有许多个砝码，这些砝码是倍数关系，而且每个砝码都不是太重，所有 $m_i \le 10^9$，所以不同的砝码个数顶多就是 $\log(10^9) \approx 32$ 种。

我们可以考虑使用类似二进制拆分的方法，把每个容器拆开，看他可以装下多少的那样重的砝码。

用样例举个例子，$13=12 \times 1+1,9=4 \times 2+1$，则容器可以装下 $1$ 个 $12$ 和 $2$ 个 $4$ 那么重的砝码，答案是 $3$。

你以为这样就对了吗？我们看一下这个例子

`4 2 4 5 2 4 2 4`

在这个例子中，答案显然是 $3$，方案是容器一装 $2$ 个重 $2$ 的砝码，容器二装 $1$ 个重 $4$ 的砝码，但是以上面那种方法只能算出 $4=4 \times 1+0,5=4 \times 1+1$，装下两个重为 $4$ 的砝码。

所以，我们可以考虑退位，让一个 $4$ 的容量变成两个 $2$ 的容量。

那就要问了，如果退位下来会有剩余，使答案更少怎么办？其实，只要退下来一位，就至少可以再放一个砝码，最差的情况也不会变少，一个大砝码和一个小砝码都是一个，放小的还可能多放。

具体实现看代码。

code

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
const int maxn=1e5+5;
int n,m,ans=0;
int w[maxn];
int gs[55];
int num[55],g[55];
int cnt=0;
void dfs(int id,int y)
{
	if(id>cnt)
	{
		return ;
	}
	if((num[id]/num[y])*gs[id]<g[y])
	{
		g[y]-=(num[id]/num[y])*gs[id];
		ans+=(num[id]/num[y])*gs[id];
		gs[id]=0;
		dfs(id+1,y);
		return ;
	}
	else
	{
		gs[id]-=(g[y]-1)/(num[id]/num[y])+1;
		ans+=g[y];g[y]=0;
		return ;
	}
}
int a[maxn];
signed main()
{
	cin>>n>>m;
	for(int i=1;i<=n;i++)
	{
		cin>>w[i];
	}
	for(int i=1;i<=m;i++)
	{
		cin>>a[i];
	}
	sort(a+1,a+m+1);
	for(int i=1;i<=m;i++)
	{
		if(a[i]!=a[i-1])
		{
			g[++cnt]=1;
			num[cnt]=a[i];
		}else
		g[cnt]++;
	}
	for(int i=1;i<=n;i++)
	{
		for(int j=cnt;j>=1;j--)
		{
			gs[j]+=w[i]/num[j];
			w[i]=w[i]%num[j];
		}
	}
	for(int i=1;i<=cnt;i++)
	{
		dfs(i,i);
		if(g[i]!=0)
		{
			break;
		}
	}
	cout<<ans;
}
```
