# 前言

春测砸了…… 

T2 用 __int128 输出一个没注意一分不得。 ~~（不过好像注意了也得不了几分）~~ 

T3 T4 直接骗的分，荣获二等奖一个。（考这么烂还能二等奖就离谱）

# 切入点

赛后回顾发现唯一我真的想不到的一点就是怎么证明交叉大于不交叉的特点。


后来发现是一个很简单的证明……

因为这个：

![](https://cdn.luogu.com.cn/upload/image_hosting/xa72zutz.png)

始终优于这个：

![](https://cdn.luogu.com.cn/upload/image_hosting/6pc3kpap.png)

（易证）

# 思路

那么这个题的思路就很明朗了，除了区间 dp 就只能是区间 dp 了。

因为给出的点符合凸多边行的性质，并且为了保证没有交叉，我们就会推出一个特别有趣的结论

如果 $i \sim j$ 已经被连接了，下一个连接的只能是 $i-1$ 或者 $j+1$ 了

$ dp_{i,j} \rightarrow dp_{i-1,j},dp_{i,j+1}$

由这个转移方程我们还知道当前电线要么只能在 $i$ 或者 $j$，因为只能转移到这里。

但由于不知道当前电线到底在 $i$ 还是在 $j$ 所以还得再加上一维。

0 代表在 $i$，1 代表在 $j$。

$dp_{i,j,0/1} \rightarrow dp_{i-1,j,0},dp_{i,j+1,1}$

至于具体去怎么转移我就不多说了，其实就是把当前状态所在点和转移的状态的所在点求个距离，再取个最小值就行了。

**注意：这里需要采用环形数组，因为点满足凸多边形性质，所以 $$1 是可以转移到 $n$，$n$ 也是可以转移到 $1$ 的。**

# 倒推

由于问题问的是这条路线是怎么走出来的，而不是这条路线的最短距离所以我们还得通过倒推的方式找出路径。

其实过程很简单，找到最小的结果状态之后，进行倒推：考虑当前状态可能从哪个状态转移，如果发现哪个状态转移过来的值正好是当前状态的值，那么就跳到那个状态，继续进行倒推，知道倒推到一个状态，而那一个点一定是初始状态，因为所有状态都是从那个点推过来的。

# AC CODE

请鉴赏本蒟蒻丑陋的代码

```cpp
#include <iostream>
#include <cmath>
#include <queue>
#include <cstring>
#include <algorithm>
using namespace std;
const int N=1e3+5;
const long double eps=1e-18;
int n; 
struct node
{
	long double x,y;
	int id;
}p[N],L[N],R[N];
int cntL,cntR,cnt;
long double dp[N][N][2];
int vis[N][N][2];
int ans[N];
long double dis(int a,int b)
{
	return sqrt((p[a].x-p[b].x)*(p[a].x-p[b].x)+(p[a].y-p[b].y)*(p[a].y-p[b].y));
}
void bfs()
{
	queue< pair< pair<int,int>, int> > q;
	dp[0][0][0]=dp[0][0][1]=0;
	q.push(make_pair(make_pair(0,0),0));
	q.push(make_pair(make_pair(0,0),1));
	while(!q.empty())
	{
		int a=q.front().first.first,b=q.front().first.second;
		int p=q.front().second;
		int temp;
		if(p==0)
			temp=L[a].id;
		else
			temp=R[b].id;
		q.pop();
		if(a+b==n-1) 
			continue;
		dp[a+1][b][0]=min(dp[a+1][b][0],dp[a][b][p]+dis(L[a+1].id,temp));
		if(vis[a+1][b][0]==0)
			vis[a+1][b][0]=1,q.push(make_pair(make_pair(a+1,b),0));
		dp[a][b+1][1]=min(dp[a][b+1][1],dp[a][b][p]+dis(R[b+1].id,temp));
		if(vis[a][b+1][1]==0)
			vis[a][b+1][1]=1,q.push(make_pair(make_pair(a,b+1),1));
	}
	return;
}
void goback(int a,int b,int p)
{
	if(a==0 && b==0)
		return;
	int temp;
	if(p==0)
		temp=L[a].id;
	else
		temp=R[b].id;
	ans[cnt]=temp;
	cnt--;
	if(a>0 && p==0)
	{
		if(abs(dp[a-1][b][0]+dis(L[a-1].id,temp)-dp[a][b][p])<eps)
			goback(a-1,b,0);
		else if(abs(dp[a-1][b][1]+dis(R[b].id,temp)-dp[a][b][p])<eps)
			goback(a-1,b,1);
	}
	else if(b>0 && p==1)
	{
		if(abs(dp[a][b-1][1]+dis(R[b-1].id,temp)-dp[a][b][p])<eps)
			goback(a,b-1,1);
		else if(abs(dp[a][b-1][0]+dis(L[a].id,temp)-dp[a][b][p])<eps)
			goback(a,b-1,0);
	}
	return;
}
int main()
{
	int i,j;
	scanf("%d",&n);
	for(i=1; i<=n; i++)
		scanf("%Lf%Lf",&p[i].x,&p[i].y),p[i].id=i;
	long double maxn=-1e15;
	int mk;
	for(i=1; i<=n; i++)
		if(p[i].y>maxn+eps)
			maxn=p[i].y,mk=i;
	for(i=mk-1; i>=1; i--)
		L[++cntL]=p[i];
	for(i=n; i>mk; i--)
		L[++cntL]=p[i];
	for(i=mk+1; i<=n; i++) 
		R[++cntR]=p[i];
	for(i=1; i<mk; i++)
		R[++cntR]=p[i];
	L[0]=R[0]=p[mk];
	for(i=0; i<=cntL; i++)
		for(j=0; j<=cntR; j++)
			dp[i][j][0]=dp[i][j][1]=1e15;
	bfs();
	cnt=n;
	long double minx=1e15;
	int MK0,MK1; 
	for(i=0; i<n; i++)
	{
		if(dp[i][n-i-1][0]<minx)
			minx=dp[i][n-i-1][0],MK0=i,MK1=0;
		if(dp[i][n-i-1][1]<minx)
			minx=dp[i][n-i-1][1],MK0=i,MK1=1;
	}
	goback(MK0,n-MK0-1,MK1);
	ans[1]=mk;
	for(i=1; i<=n; i++)
		printf("%d ",ans[i]);
	/*
	long double sum=0;
	for(i=1; i<n; i++)	
		sum+=dis(ans[i],ans[i+1]);
	cout<<sum<<endl;
	sum=0;
	ans[1]=0,ans[2]=6,ans[3]=5,ans[4]=7,ans[5]=8,ans[6]=9,ans[7]=1,ans[8]=2,ans[9]=3,ans[10]=4;
	for(i=1; i<n; i++)	
		sum+=dis(ans[i],ans[i+1]);
	cout<<sum;
	*/
	return 0;
}
/*
9
-9684715.193871729 -2491237.573858629
-7528435.637345666 -6581992.794171578
-4691417.760190858 -8831226.722433006
3793736.002502969 -9252434.459664606
2611562.156340404 9652965.326002229
513008.006488999 9986832.054957768
-6680826.432385527 7440869.947429749
-7459972.428380551 6659489.761156298
-9251184.581778957 3796783.631937882
*/
```
~~注释没删，代码也没压行，凑合着看吧~~
