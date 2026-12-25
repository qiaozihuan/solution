因为题目是问一个范围内的数是否满足某个条件，所以我们会想到数位 dp

对于本题，我有个不同于其他题解的思路，不用那么多状态（但其实还是有 4 个），我们可以分类讨论一下

首先我们把一个数，比如  114514  ，分成
1 - 9 ，10 - 99 ，100 - 999 ， 1000 -9999 ， 10000 - 99999，  100000 - 114514，然后就可以分类讨论了

`我们用四个维度，具体可以参考代码，现在考虑到（从高位到低位）第  $i$  个数， $a$ 表示目前的众数（出现最多的数），  $c$ 表示 $a$ 出现了多少次， $limit$ 表示现在的数是否达到上界

和我一开始想不清楚为什么要有    $limit$   的存在的童鞋可以去看这个文章       [点这里]（https://www.acwing.com/blog/content/34709/）

我知道你现在还是很懵，但你先别急

#### 初始化

初始化是单独求出第 $1$ 位（最高位）的答案
， 循环  $ i $  从  $1$  （最高位不能为 $0$ ） 到 $maxn$ （第一位最大的数），循环 $j$ （代表枚举众数） 从  $0$  到  $9$ （每个数，因为下面转移要用到）
`


#### 一般情况

我们先考虑一般的情况（除去 1122 这种只有两个数并且这两个数都是众数的情况）

我们枚举众数 $a$ ，从 $0$ 到 $9$ ，枚举出现的次数  $c$  ，从 $0$ 到  $n$ ，枚举  $limit$  ，要么 $0$ ，要么 $1$ ，再枚举当前的 第 $i$ 位，可以选择的数  $y$  （前面如果都选满了，即  `limit==1`  ， $y$ 就只能选到这个数的当前位置的数了（$maxy$），否则就可以选 $0$ 到    $9$

那么状态转移方程就是

`
 dp[i][a][c+（a==y）[ limit && y==maxy ]+=dp[i][a][c][limit]
`


这里如果枚举到的数和 $a$ 相等，那么 $c$ 就可以加 $1$ 
，如果前面的数都顶满了 （`limit==1`） ，并且当前位也顶满了 （`y==max_y`），那么这个状态就顶满了


最后把所有数加起来就行了

#### 特殊情况

好了，这样求我们会把 $ 1122 $ 的贡献算两次，重复了，所以我们还要一个函数把一个数字的贡献减去

没错我们还是枚举， $i$ 从 $0$ 到  $9$ ， $j$ 从 $i+1$ 到 $9$ ，
减去两个数字分别为为 $i$ 和 $j$ 的贡献

这个函数跟上面的函数差不多，但是我们可选择的数只有 $i$ 和 $j$ 了，所以可以去掉第二维（众数那一维），  $c$  只用枚举到   $\frac{n}{2}$   就行了，然后统计的时候统计和就行了，**注意，如果当前数的数位是奇数的话不可能用到这个函数，直接返回 0 就好了**

代码里还有一个小细节，我注释上了

#### 代码



---





 

```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
ll dp[21][11][21][2];
ll p10[21];
ll L,R;
ll calc3(int n,int a,int b,ll x)
{
	if(n%2) return 0;
	int f[21][21][2]={0}; 
	int maxn=x/p10[n-1];
	if(a>0&&a<=maxn) f[1][(a==a)][a==maxn]+=1;
	if(b>0&&b<=maxn) f[1][(b==a)][b==maxn]+=1;
	for(int i=1;i<=n-1;i++)
	{
		maxn=x/p10[n-1-i]%10;
		for(int c=0;c<=n/2;c++)
		{
			for(int p=0;p<=1;p++)
			{
				if(f[i][c][p])
				{
					int max_y= p ? maxn : 9;
					if(a<=max_y) f[i+1][c+(a==a)][p && a==max_y]+=f[i][c][p];
					if(b<=max_y) f[i+1][c+(b==a)][p && b==max_y]+=f[i][c][p];
				}
			}
		}
	}
	ll res=0;
	for(int p=0;p<=1;p++)
	{
		res+=f[n][n/2][p];
	}
	return res;
}
ll calc2(int n,ll x)
{
	memset(dp,0,sizeof(dp));
	int maxn=x/p10[n-1];
	for(int a=1;a<=maxn;a++)
	{
		for(int b=0;b<=9;b++)
		{
			dp[1][b][a==b][a==maxn]+=1;
		}
	 }
	for(int i=1;i<=n-1;i++)
	{
		maxn=x/p10[n-1-i]%10;
		for(int a=0;a<=9;a++)
		{
			for(int c=0;c<=n;c++)
			{
				for(int p=0;p<=1;p++)
				{
					if(dp[i][a][c][p])
					{
						int max_y= p? maxn : 9 ;
						for(int y=0;y<=max_y;y++)
						{
							dp[i+1][a][c+(a==y)][p && (y==max_y)]+=dp[i][a][c][p];
						}
					}
				}
			}
		}
	}
	long long res=0;
	for(int a=0;a<=9;a++)
	{
		for(int c=(n+1)/2;c<=n;c++)
		{
			for(int p=0;p<=1;p++)
			{
				res+=dp[n][a][c][p];
			}
		}
	}
	return res;
}
ll calc1(int n,ll x)
{
	long long res=calc2(n,x);
	for(int a=0;a<=9;a++)
	{
		for(int b=a+1;b<=9;b++)
		{
			res-=calc3(n,a,b,x);
		}
	}
	return res;
}
ll calc(ll x)
{
	ll res=0;
	for(int i=1;i<=18;i++)
	{
		if(x>=p10[i]) res+=calc1(i,p10[i]-1);
		else if(x>=p10[i-1]) res+=calc1(i,x);
		else break;
	 } 
	if(x==1e18) res++;//这里非常重要，不然会wa一个点
	//因为1e18会漏掉 1e18 - 1e18 这个情况，然而i枚举不到19，所以不会执行else if语句 
	return res;
}
int main()
{
	cin>>L>>R;
	p10[0]=1;
	for(int i=1;i<=18;i++) p10[i]=p10[i-1]*10; 
	cout<<calc(R)-calc(L-1);
	return 0;
}
```
