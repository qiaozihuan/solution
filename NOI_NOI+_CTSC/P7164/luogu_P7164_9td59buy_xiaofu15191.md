提供一种非常奇怪的方法。

很容易想到 $O(n^2)$ 的暴力：枚举左右端点，取中间的 $a_i$ 与 $b_i$ 最小值算面积。

考虑目前搜到左端点为 $i$，右端点为 $j$ 的情况。显然 $a_i \times b_i$ 的值单调不增。令 $s=a_i \times b_i$，每次更新答案之后，我们将 $j$ 跳到 $ans \div s+i-1$ 处，即最早的一个可能更新答案的点。由于数据水就过了。

```cpp
#include<cstdio>
#include<cstring>
#include<algorithm>
#include<cmath>
using namespace std;
const long long INF=1145141919810;
long long a[200010],b[200010],f_a[200010][20],f_b[200010][20];
long long find_a(long long l,long long r)
{
	long long q=log2(r-l+1);
	return min(f_a[l][q],f_a[r-(1<<q)+1][q]);
}
long long find_b(long long l,long long r)
{
	long long q=log2(r-l+1);
	return min(f_b[l][q],f_b[r-(1<<q)+1][q]);
}
int main()
{
	long long n;
	scanf("%lld",&n);
	for(long long i=1;i<=n;i++)
		scanf("%lld%lld",&a[i],&b[i]);
	for(long long i=n;i>=1;i--)
	{
		f_a[i][0]=a[i];
		for(long long j=1;i+(1<<j)-1<=n;j++)
			f_a[i][j]=min(f_a[i][j-1],f_a[i+(1<<(j-1))][j-1]);
	}
	for(long long i=n;i>=1;i--)
	{
		f_b[i][0]=b[i];
		for(long long j=1;i+(1<<j)-1<=n;j++)
			f_b[i][j]=min(f_b[i][j-1],f_b[i+(1<<(j-1))][j-1]);
	}
	long long ans=0;
	for(long long i=1;i<=n;i++)
		for(long long j=i;j<=n;j++)
		{
			long long tmp=find_a(i,j)*find_b(i,j);
			ans=max(ans,tmp*(j-i+1));
			j=(long long)(ans/tmp)+i-1;
		}
	printf("%lld\n",ans);
}
```

> 注：实际上这种做法是可以被卡掉的，[生成器](https://www.luogu.com.cn/paste/5xdi12xj)。但是目前最优解的第一页都是这种做法，且快于计算几何正解。

> 且[这篇题解](https://www.luogu.com.cn/article/ujaqadl5)在这个数据生成器生成的数据下也会被卡。
