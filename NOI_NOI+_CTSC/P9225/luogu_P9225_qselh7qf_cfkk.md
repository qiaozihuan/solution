`by wrzSama`

### subtask 1

爆搜。

### subtask 2

用 $dp_{i,j}$ 表示使用前 $i$ 个机器获得 $j \times 2^i$ 的价值需要的最小时间，转移时枚举开动几次第 $i$ 级机器，然后取 $\min$ 即可。

### subtask 3

直接开动第 $n$ 个机器会使用 $a_n$ 的时间，所以答案不会大于 $a_n$。由于 $b_i \ge 1$，所以任何机器开动 $i$ 次都至少需要 $\dfrac{i(i+1)}2$ 的代价，所以任意一个机器都不会被开动多于 $\sqrt{2a_n}$ 次。因此前 $i$ 个机器不会制造出多于 $2^i \times 2 \sqrt{2a_n}$ 的价值，所以 $j$ 最大只用枚举到 $2 \sqrt{2a_n}$。

时间复杂度 $O(n \sqrt{a_n}^2) = O(na_n)$。

### subtask 4

用斜率优化就可以做到 $O(n \sqrt{a_n})$。

代码：
```cpp
#include<bits/stdc++.h>
#define ll long long
using namespace std;
inline int read()
{
	int read_result=0,is_below_0=0;
	char now_ch=0;
	while(!isdigit(now_ch))
	{
		is_below_0|=now_ch=='-';
		now_ch=getchar();
	}
	while(isdigit(now_ch))
	{
		read_result=(read_result<<3)+(read_result<<1)+(now_ch^48);
		now_ch=getchar();
	}
	return is_below_0?-read_result:read_result;
}
inline void write(ll x)
{
	if(x<0)
	{
		putchar('-');
		x=-x;
	}
	if(x>9) write(x/10);
	putchar(x%10+'0');
}
int n,hd=1,tl;
ll a[1005],b[1005],dp[1005][10005];
struct node
{
	ll x,y;
}q[10005],lst[10005];
int main()
{
	n=read();
	for(int i=1;i<=n;++i) a[i]=read();
	for(int i=1;i<=n;++i) b[i]=read();
	for(int i=0;i<=10000;++i) dp[1][i]=(a[1]+a[1]+(i-1)*b[1])*i/2;
	for(int i=0;i<=5000;++i)
	{
		lst[i].x=i;
		lst[i].y=(dp[1][i<<1]+(i+1)*i*b[2]/2-a[2]*i);
	}
	for(int i=2;i<=n;++i)
	{
		q[hd=tl=1]=lst[0];
		for(int j=1;j<=10000;++j)
		{
			if(j<=5000)
			{
				while(hd<tl&&(__int128)(q[tl].y-q[tl-1].y)*(lst[j].x-q[tl].x)>=(__int128)(lst[j].y-q[tl].y)*(q[tl].x-q[tl-1].x)) --tl;
				q[++tl]=lst[j];
			}
			while(hd<tl&&(q[hd+1].y-q[hd].y)<=(__int128)b[i]*j*(q[hd+1].x-q[hd].x)) ++hd;
			dp[i][j]=dp[i-1][q[hd].x<<1]+(a[i]+a[i]+(j-q[hd].x-1)*b[i])*(j-q[hd].x)/2;
		}
		for(int j=0;j<=5000;++j)
		{
			lst[j].x=j;
			lst[j].y=(dp[i][j<<1]+(j+1)*j*b[i+1]/2-a[i+1]*j);
		}
	}
	write(dp[n][1]);
	return 0;
}
//dp[i-1][k<<1]=dp[i][j]-(a[i]+a[i]+(j-k-1)*b[i])*(j-k)/2;
//dp[i-1][k<<1]=dp[i][j]-a[i]*(j-k)-(j-k-1)*b[i]*(j-k)/2;
//dp[i-1][k<<1]=dp[i][j]-a[i]*j+a[i]*k-j*j*b[i]/2+k*j*b[i]/2+(k+1)*b[i]*(j-k)/2;
//dp[i-1][k<<1]+(k+1)*k*b[i]/2-a[i]*k=b[i]*j*k+dp[i][j]-a[i]*j-(j-1)*j*b[i]/2;
//(k,dp[i-1][k<<1]+(k+1)*k*b[i]/2-a[i]*k)
```
