[题目链接](https://www.luogu.com.cn/problem/P3592)

## **题目分析：**
给了很多个区间，进行构造是利益最大化，很明显区间 DP。

## **定义状态：**
避免不了的 $dp_{i,j}$，表示区间 $i$ 到 $j$ 只考虑选择区间完全在 $i$ 和 $j$ 内的人的最大利益。显然，每个人的最大能接受的的值不同我们还需要再加一维变成：$dp_{i,j,k}$ 表示区间 $i$ 到 $j$ 中最小接收值为 $k$，只考虑选择区间完全在 $i$ 和 $j$ 内的人的贡献的最大收益。

## **状态转移：**

$dp_{i,j,k}=\max(f_{i,z-1,k}+f_{z+1,j,k}+val(i,j,z,k)\times a_z)$

$f_{i,j,k}=\max(dp_{i,j,k2})$ $(k2>k$)。

$z$ 是从 $i$ 到 $j$。

$val(i,j,z,k)$ 表示区间完全在 $i$ 到 $j$ 之间且穿过点 $z$ 并且其贡献大于等于 $k$ 的个数。

本题 dp 的核心思想就是这些，记得离散化贡献。最外层枚举 $k$ 将 $m$ 个区间按贡献从大到小排序，可高效求 $val$，还可将 $dp$ 数组压掉一维。还需要输出构造，记录每一次的最优 $z$，最后跑一遍赋值。

## Code：
```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int N=55,M=4e3+10;
int n,m,dp[N][N],g[N][N][N],b[N],pre2[N][N][M],h[N],pre[N][N][M],ans[N];
struct node
{
	int l,r,c;
}a[M];
bool cmp(node sh,node jy)
{
	return sh.c>jy.c;
}
void print(int l,int r,int k)
{
	if(l>r)return;
	int mid=pre[l][r][k=pre2[l][r][k]];
	ans[mid]=h[k];
	print(l,mid-1,k),print(mid+1,r,k);
}
signed main(){
	scanf("%lld%lld",&n,&m);
	for(int i=1;i<=m;i++)scanf("%lld%lld%lld",&a[i].l,&a[i].r,&a[i].c),b[i]=a[i].c;
	sort(b+1,b+1+m);
	int p=unique(b+1,b+1+m)-(b+1);
	for(int i=1;i<=m;i++)
	{
		int x=lower_bound(b+1,b+1+p,a[i].c)-b;
		h[x]=a[i].c,a[i].c=x;
	}
	sort(a+1,a+1+m,cmp);
	int op=1;
	for(int k=m;k>=1;k--)
	{
		while(op<=m&&a[op].c>=k)
		{
			for(int z=a[op].l;z<=a[op].r;z++)
				for(int l=1;l<=a[op].l;l++)
					for(int r=a[op].r;r<=n;r++)
						g[l][r][z]++;
			op++;
		}
		for(int len=0;len<n;len++)
		{
			for(int i=1;i<=n;i++)
			{
				int j=i+len;
				if(j>n)break;
				int q=0;
				int maxn=0;
				for(int z=i;z<=j;z++)
				{
					int x=dp[i][z-1]+dp[z+1][j]+g[i][j][z]*h[k];
					if(x>=maxn)pre[i][j][k]=z,maxn=x;
				}
				if(maxn>=dp[i][j])pre2[i][j][k]=k,dp[i][j]=maxn;
				else pre2[i][j][k]=pre2[i][j][k+1];
			}
		}
	}
	printf("%lld\n",dp[1][n]);
	print(1,n,1);
	for(int i=1;i<=n;i++)printf("%lld ",ans[i]);
	return 0;
}
