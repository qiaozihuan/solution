今天模拟赛的 T1。原本 DP 状态设对了，但是连 $O(n^5)$ 的暴力都写炸，只好去打了暴力。

阅读题目，可以想到，每一行选的都是一个连续的区间。从上往下，区间的边界可以先往外延伸再缩回，但是不可以先缩回再延伸。

先设 DP 状态 $f_{i,l,r,p,q}$ 表示当前在第 $i$ 行选择了区间 $[l,r]$，$p=1$ 表示从上往下，区间左边界没有缩回过，可以继续延伸，$p=0$ 表示不可继续延伸，右边界同理。

转移时，对于确定的区间 $[x,y]$，我们要将其转移到当前所在的 $[l,r]$，转移的方法是唯一的，想到可以分 $p,q$ 的情况统计 DP 数组的前缀和省去 $[x,y]$ 的枚举。前缀和不用考虑区间左右边界的顺序，按照正常的二维前缀和处理即可。

现在考虑如何转移。设我们获取数组前缀和的函数为 $\operatorname{pre}(i,l_1,r_1,l_2,r_2,p,q)$，表示获取第 $i$ 行中，左边界位于 $[l_1,r_1]$，右边界位于 $[l_2,r_2]$，边界可延展状态为 $(p,q)$ 的数组前缀和。

- 对于 $f_{i,l,r,1,1}$，因为两边界都可延伸，显然我们应当从 $[l,r]$ 区间中的子区间转移而来，所以 $f_{i,l,r,1,1}=\operatorname{pre}(i-1,l,r,l,r,1,1)+1$。

- 对于 $f_{i,l,r,1,0}$，分两种情况。从可延伸的右边界转移为不可延伸，那么它一定有「缩进来」这个操作，所以从 $\operatorname{pre}(i-1,l,r,r+1,n,1,1)$ 转移过来；从不可延伸的右边界转移，那么前一个状态的右边界一定大于等于 $r$，从 $\operatorname{pre}(i-1,l,r,r,n,1,0)$ 转移。

- 对于 $f_{i,l,r,0,1}$ 大体同上，$f_{i,l,r,0,0}$ 的情况也是上面几种的综合。

```cpp
#include<iostream>
#include<algorithm>
#include<vector>
#include<queue>
using namespace std;
const long long mod=1000000007;
long long n,ans,f[160][160][160][2][2],sum[160][160][160][2][2],check[160][160];//1 means spread
char graph[160][160];
long long get_pre(long long i,long long l1,long long r1,long long l2,long long r2,long long p1,long long p2)
{
	return (sum[i][r1][r2][p1][p2]-sum[i][l1-1][r2][p1][p2]-sum[i][r1][l2-1][p1][p2]+sum[i][l1-1][l2-1][p1][p2])%mod;
}
int main()
{
	cin>>n;
	for(int i=1;i<=n;i++)
		for(int j=1;j<=n;j++)
		{
			cin>>graph[i][j];
			check[i][j]=check[i][j-1]+(graph[i][j]=='G');
		}
	long long ans=0;
	for(int i=1;i<=n;i++)
	{
		for(long long l=1;l<=n;l++)
			for(long long r=l;r<=n;r++)
			{
				if(r-l+1!=check[i][r]-check[i][l-1]) continue;
				f[i][l][r][1][1]=get_pre(i-1,l,r,l,r,1,1)+1;
				f[i][l][r][1][0]=get_pre(i-1,l,r,r+1,n,1,1)+get_pre(i-1,l,r,r,n,1,0);
				f[i][l][r][0][1]=get_pre(i-1,1,l-1,l,r,1,1)+get_pre(i-1,1,l,l,r,0,1);
				f[i][l][r][0][0]=get_pre(i-1,1,l-1,r+1,n,1,1)+get_pre(i-1,1,l,r+1,n,0,1)+get_pre(i-1,1,l,r,n,0,0)+get_pre(i-1,1,l-1,r,n,1,0);
				f[i][l][r][1][1]%=mod;
				f[i][l][r][1][0]%=mod;
				f[i][l][r][0][1]%=mod;
				f[i][l][r][0][0]%=mod;
				for(long long p1=0;p1<=1;p1++)
					for(long long p2=0;p2<=1;p2++)
						ans=(ans+f[i][l][r][p1][p2])%mod;
			}
		for(long long l=1;l<=n;l++)
			for(long long r=1;r<=n;r++)
				for(long long p1=0;p1<=1;p1++)
					for(long long p2=0;p2<=1;p2++)
						sum[i][l][r][p1][p2]=((sum[i][l-1][r][p1][p2]+sum[i][l][r-1][p1][p2]-sum[i][l-1][r-1][p1][p2])%mod+f[i][l][r][p1][p2])%mod;
	}
	cout<<(ans+mod)%mod<<endl;
}
```
