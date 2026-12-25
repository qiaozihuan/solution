好题，NOIP考前写个题解涨一波RP（

首先，对于这个问题，我们可以发现如下性质：

1. 两个粒子的**相对位置**不会改变。
2. 最终**左侧收集到的粒子总数量**与**电荷为正的粒子数量**相等。
3. 粒子 $i$ 与粒子 $i+1$ 的**撞击次数**与 $0\sim i$ 中的**电荷为负的粒子数量**相等。

基于如上性质我们便有了一种在 $O(n)$ 内得出单个方案的权值的算法。

这是一道计数问题，考虑 dp 与排列组合，由于每一个粒子的最终左右情况比较难在跑 dp 时直接确定，所以我们考虑**对每一个粒子分别计算贡献**。

不妨令 `s[0]='+',[n+1]='-'`，省去烦人的边界问题。

我们记 $dp_{i,j,x,y,z}$ 表示当前考虑到粒子 $i$，下标在 $[0,i]$ 内的粒子中有 $j$ 个电荷为正，$s_{i-1}=x$，$s_{i}=y$，$s_{i+1}=z$ 的情况数量。

那么对于粒子 $i$，如果它是一个最终会向左运动的 B 粒子，就需要满足如下两个条件：

1. 最终序列中有至少 $i+1$ 个正粒子（我们把第 $0$ 号位置的粒子也算上）。
2. 这个粒子的碰撞次数为奇数。

第二个条件可以用 dp 状态判断，至于第一个条件，我们考虑到如果只把目光聚焦于 $i$ 粒子，则编号在 $[i+2,n]$ 的**未知电荷的粒子**是可以随意设定而不改变贡献，所以可以通过预处理组合数与**未知电荷的粒子**、**电荷为正的粒子**的后缀个数来维护进行计算。

具体细节详见代码。

```cpp
#include<iostream>
#include<cstdio>
#include<cstring>
using namespace std;
#define int long long
const int N=2009,mod=998244353;
char s[N];
int n,dp[N][N][2][2][2];
int c[N][N],sum[N][N],cnt[N],cnt0[N];
void gx(int &x,int y){x+=y;while(x>=mod) x%=mod;}
bool pd(char x,int y){return x=='?'||((x=='+'&&y==1)||(x=='-'&&y==0));}
int js(int x,int y){return (y>x||x<0)?0:sum[x][max(y,0ll)];}//choose at least y balls in x balls.
signed main()
{
	scanf("%s",s+1);n=strlen(s+1);
	s[0]='+',s[n+1]='-';
	for(int i=0;i<=n;i++)
	{
		c[i][0]=1;
		for(int j=1;j<=i;j++) c[i][j]=(c[i-1][j]+c[i-1][j-1])%mod;
		for(int j=i;j>=0;j--) sum[i][j]=(sum[i][j+1]+c[i][j])%mod;
	}
	for(int i=n;i>=1;i--) cnt[i]=cnt[i+1]+(s[i]=='?'),cnt0[i]=cnt0[i+1]+(s[i]=='+');
	for(int x=0;x<=1;x++)
	for(int y=0;y<=1;y++)
	if(pd(s[1],x)&&pd(s[2],y)) dp[1][1][1][x][y]=1;
	for(int i=1;i<n;i++)
	for(int j=1;j<=i;j++)
	for(int x=0;x<=1;x++)
	for(int y=0;y<=1;y++)
	for(int z=0;z<=1;z++)
	for(int w=0;w<=1;w++)
	if(pd(s[i-1],x)&&pd(s[i],y)&&pd(s[i+1],z)&&pd(s[i+2],w)&&dp[i][j][x][y][z])
	gx(dp[i+1][j+y][y][z][w],dp[i][j][x][y][z]);
	int ans=0;
	for(int i=1;i<=n;i++)
	for(int j=1;j<=i;j++)
	for(int x=0;x<=1;x++)
	for(int y=0;y<=1;y++)
	for(int z=0;z<=1;z++)
	if(pd(s[i-1],x)&&pd(s[i],y)&&pd(s[i+1],z)&&dp[i][j][x][y][z])
	{
		int cnt1=i-j,cnt2=i-j+(y^1);
		int qwq=cnt1*(x^y)+cnt2*(y^z);
		if(qwq&1) gx(ans,dp[i][j][x][y][z]*js(cnt[i+2],i-j-cnt0[i+2]-y-z+1)%mod);
	}
	printf("%lld",ans);
}
```
