一道求最值的双指针好题。

首先我们显然要拆这个形状不难想到可以拆成两个矩形维护。

我们发现两个矩形匹配的关键是上矩形的底边，下矩形的顶部，所以我们以此来表示矩形记录最值。

我们可以设 $f_{i,l,r}$ 表示上矩形底边为 $(i,l)$ 至 $(i,r)$ 矩形的最大面积。

显然使其最大只需要找到一个最小的 $j$ 使得 $(i,l)(i,r)(j,l)(j,r)$ 可以构成一个合法的矩形，而对于合法的 $j$ 显然随着 $i$ 变大而变大，所以考虑直接双指针维护。

我们可以具体分析一下，首先我们需要排开自身有问题的 $j$，也就是 $(j,l)$ 无法连接 $(j,r)$，对于剩下的 $j$，如果不合法，一定是在竖的方向被阻碍，所以上面的 $j$ 都不合法，所以只能不断向下找。

在代码实现的时候注意我们的边界可以设为 $j=i-1$，此时显然上矩形面积为 $0$，在这里停下即可。

接下来我们利用 $f$ 可以推出另外的数组 $F$，$F_{i,l,r}$ 表示上矩形底边在 $(i,l)$ 至 $(i,r)$ 之中所有矩形的最大面积。

具体实现方式可以看我代码，简单来说就是区间不断合并求出，还是很简单的。

最后利用同样的方法来维护下矩形即可，对于每个下矩形，我们让其面积与 $F_{i,l,r}$ 相乘即可得到答案，这显然是符合题目要求的。

注意这题卡空间，需要用一些小技巧。

时间复杂度是 $O(n^3)$。

```cpp
#include<bits/stdc++.h>
#define LL int
using namespace std;
const LL N=305;
LL n,u[N][N],L[N][N],ans,f[N][N][N];
char c[N][N];
int main()
{
	scanf("%d",&n);
	for(int i=1;i<=n;i++)
	{
		scanf("%s",c[i]+1);
		for(int j=1;j<=n;j++)
		{
			if(c[i][j]=='.')u[i][j]=u[i-1][j]+1,L[i][j]=L[i][j-1]+1;		
		}
	}
	for(int l=1;l<=n;l++)
	{
		for(int r=l+2;r<=n;r++)
		{
			LL t=1;
			for(int h=1;h<=n;h++)
			{
				if(l<r-L[h][r]+1)continue;
				while((t<h-min(u[h][l],u[h][r])+1||l<=r-L[t][r]+1)&&t+2<=h)t++;
				if(t+2<=h)f[h][l][r]=(r-l-1)*(h-t-1);
			}
		}
	}
	for(int i=1;i<=n;i++)
	{
		for(int len=4;len<=n;len++)
		{
			for(int l=1;l+len-1<=n;l++)f[i][l][l+len-1]=max(f[i][l][l+len-1],f[i][l][l+len-2]);
			for(int r=n;r-len+1>=1;r--)f[i][r-len+1][r]=max(f[i][r-len+1][r],f[i][r-len+2][r]);
		}
	}
	for(int l=1;l<=n;l++)
	{
		for(int r=l+2;r<=n;r++)
		{
			LL t=n;
			for(int h=n;h>=1;h--)
			{
				if(l<r-L[h][r]+1)continue;
				while((h<t-min(u[t][l],u[t][r])+1||l<=r-L[t][r]+1)&&h+2<=t)t--;
				if(h+2<=t)ans=max((r-l-1)*(t-h-1)*f[h][l][r],ans);
			}
		}
	}
	if(ans)printf("%d",ans);
	else puts("-1");
}
```
