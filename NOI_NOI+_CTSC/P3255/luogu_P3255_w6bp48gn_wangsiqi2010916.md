先考虑第一问，先对高度 $h$ 进行排序。

如果没有重复，假设当前点为 $i$，限制数量小于等于 $p$，那么当前点的方案相当于在一个长度为 $i-1$ 的序列中的前 $p$ 个位置插入一个数，方案数为 $\min(p+1,i)$。

对于有重复的位置，假设有 $t$ 个点高度大于当前位置，那么会增加 $i-t-1$ 种方案。

相加得方案数为 $\min(p,t)+i-t$，最后相乘即可。

接下来看第二问，可以使用 DP，设 $f_{i,j}$ 表示当前为第 $i$ 个相同的数，插入到前 $j$ 个数后的方案数。

转移方程显然是 $f_{i,j}=\sum_{k=1}^{\min(t-1,p_i,j)} f_{i-1,k}$。

因为是求前缀和，可以省掉一维，转移方程为 $f_k=f_{k-1}+f_k$。

最后对所有的 $f$ 求和，然后每种情况相乘即可。

这里因为限制松的情况更多，所以应先处理它们保证不重。

代码：

```cpp
#include<cstdio>
#include<algorithm>
using namespace std;
const int mod=2011;
int n,ans,f[2005];
struct node{
	int id,x;
}a[2005];
bool cmp(node x,node y)
{
	if(x.x!=y.x) return x.x>y.x;
	return x.id<y.id;
}
int main()
{
	scanf("%d",&n);
	for(int i=1;i<=n;i++)
	{
		scanf("%d%d",&a[i].x,&a[i].id);
		a[i].id--;
	}
	sort(a+1,a+n+1,cmp);
	ans=1;
	for(int i=1,j=0;i<=n;i++)
	{
		while(a[j+1].x>a[i].x) j++;
		ans=ans*(min(a[i].id,j)+i-j)%mod;
	}
	printf("%d ",ans);
	ans=1;
	for(int i=1;i<=n;i++)
	{
		int j;
		for(int j=0;j<=n;j++) f[j]=0;
		f[0]=1;
		for(j=i;j<=n;j++)
		{
			if(a[i].x!=a[j].x) break;
			for(int k=1;k<=min(i-1,a[j].id);k++)
			{
				f[k]=(f[k-1]+f[k])%mod;
			}
		}
		int sum=0;
		j--;
		for(int k=0;k<=a[j].id;k++) sum=(sum+f[k])%mod;
		ans=ans*sum%mod;
		i=j;
	}
	printf("%d",ans);
	return 0;
}
```
