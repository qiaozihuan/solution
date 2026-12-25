### [题目传送门](https://www.luogu.com.cn/problem/P7201)

## 解题思路
域值这么大，显然不能放 dp 里。

但是 $n$ 比较小，可以开两堆。

预设 $f_{i,j}$ 为 $i$ 子树内有 $j$ 个点被选择的最小费用。
 
但是这样状态表示不明确。
 
所以再添加一维 $0/1/2$ 表示没选、选了没有成为贡献、选了成为贡献。

然后转移一下，树形 dp 常见 $O(n^2)$ 的套路。

然后对每个询问处理后缀 $\min$ 二分即可。

时间复杂度 $O(n^2+q \log n)$。

## AC Code：
```cpp
#include<cstdio>
#include<cstring>
#define N 1100
#define ll long long
#define I inline
#define min(a,b) ((a)<(b)?(a):(b))
using namespace std;
int n,m,k,x,y,z;
int w[N+5],fa[N+5],fl[N+5],siz[N+5];
ll dp[N+5][3][N+5],b[N+5],l,r,mid;
I int findfa(int x)
{
	return x==fa[x]?x:fa[x]=findfa(fa[x]);
}
struct data
{
	int to,z;
};
struct node
{
	int head,h[N+5];
	data f[N+5<<2];
	I void add(int x,int y)
	{
		f[++head]=(data){y,h[x]},h[x]=head;
	}
}s;
I void dfs(int x,int last)
{
	dp[x][1][0]=w[x];dp[x][0][0]=0;
	data tmp;
	int i,j,cur;
	siz[x]=1;ll now;
	for(cur=s.h[x];cur;cur=tmp.z)
	{
		tmp=s.f[cur];
		if(tmp.to==last) continue;
		dfs(tmp.to,x);
		for(i=siz[x];~i;i--)
		{
			for(j=siz[tmp.to];~j;j--)
			{
				now=min(dp[tmp.to][0][j],min(dp[tmp.to][1][j],dp[tmp.to][2][j]));
				dp[x][0][i+j]=min(dp[x][0][i+j],dp[x][0][i]+now);
				dp[x][1][i+j]=min(dp[x][1][i+j],dp[x][1][i]+dp[tmp.to][0][j]);
				now=min(dp[x][1][i]+dp[tmp.to][2][j],dp[x][2][i]+dp[tmp.to][1][j]);
				dp[x][2][i+j+1]=min(dp[x][2][i+j+1],now);
				dp[x][2][i+j+2]=min(dp[x][2][i+j+2],dp[x][1][i]+dp[tmp.to][1][j]);
				now=dp[x][2][i]+min(dp[tmp.to][2][j],dp[tmp.to][0][j]);dp[x][2][i+j]=min(dp[x][2][i+j],now);
			}
		}
		siz[x]+=siz[tmp.to];
	}
}
int main()
{
	register int i,j;
	scanf("%d%d",&n,&m);
	for(i=1;i<=n;i++) 
		fa[i]=i,scanf("%d",&w[i]);
	memset(dp,0x3f,sizeof(dp));w[0]=2e9;
	for(i=1;i<=m;i++)
		scanf("%d%d",&x,&y),s.add(x,y),s.add(y,x),fa[findfa(x)]=findfa(y);
	for(i=1;i<=n;i++)
		fl[findfa(i)]=1;
	for(i=1;i<=n;i++) 
		fl[i]&&(s.add(0,i),s.add(i,0),0);
	dfs(0,0);
	for(b[n+1]=2e18,i=n;i;i--) 
		b[i]=min(b[i+1],dp[0][0][i]);
	scanf("%d",&k);
	while(k--)
	{
		scanf("%d",&x);
		l=1;
		r=n+1;
		while(l+1<r) 
			mid=l+r>>1,(b[mid]<=x?l:r)=mid;
		printf("%d\n",l==1?0:l);
	}
	return 0; 
}
```
~~难度不低啊……~~
