首先考虑没有 $k$ 的限制怎么做，那么我们只需要扫一遍序列，然后记录变量表示 $01$ 的位置的数量或者 $10$ 的位置数量，显然任何时刻这两个至少有一个为 $0$ ，因为当我们碰到 $10$ 的时候，如果手上有 $01$ 就将他们交换，另一种情况也是一样的。

现在加上了 $k$ 的限制，只需要再维护 $01$ 或 $10$ 的位置信息，这样当我们遍历到第 $i$ 的位置时，我们将 第$i-k$ 位置和现在的位置交换，保证距离不超过 $k$。

看一下代码应该就很容易理解。

赛时代码：
```cpp
#include<cstdio>
#include<algorithm>
#include<cstring> 
#include<cmath>
#include<vector>
#include<queue>
#define rep(i,a,b) for(int i=a;i<=b;i++)
#define per(i,a,b) for(int i=a;i>=b;i--)
#define rpe(i,x) for(int i=_he[x];i;i=_ne[i])
using namespace std;
typedef long long LL;
const int N=1e6+10;

int n,k,a[N],b[N],dx[N],dy[N];

int ctx,cty;
int main()
{
	scanf("%d%d",&n,&k);
	rep(i,1,n)scanf("%1d",&a[i]);
	rep(i,1,n)scanf("%1d",&b[i]);
	
	LL ans=0;
	rep(i,1,n)
	{
		if(a[i]!=b[i])
		{
			if(a[i])
			{
				dy[i]++,cty++;
				if(ctx)
				{
					rep(j,max(1,i-k),i-1)
						if(dx[j]){dx[j]--,dy[i]--,ctx--,cty--,ans++;break;}//贪心地拿距离远的换
				}
			}
			else
			{
				dx[i]++,ctx++;
				if(cty)
				{
					rep(j,max(1,i-k),i-1)
						if(dy[j]){dy[j]--,dx[i]--,ctx--,cty--,ans++;break;}				
				}
			}
		}
		if(i-k>=1)
		{
			if(dx[i-k])ans+=dx[i-k],dx[i]+=dx[i-k],dx[i-k]=0;
			if(dy[i-k])ans+=dy[i-k],dy[i]+=dy[i-k],dy[i-k]=0;
		}
	}
	
	printf("%lld\n",ans);
	return 0;
}
```

这一份代码是 $O(n^2)$ 的，但是因为有剪枝所以能直接过，优化到 $O(n\log n)$ 非常的 trival，就不放代码了~~我没写~~。
