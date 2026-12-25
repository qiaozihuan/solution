作此文以看一眼我真的会了没有。

## 题意

求

$$
\sum_{i_1=1}^m\sum_{i_2=1}^m\cdots\sum_{i_n=1}^m[\gcd(i_1,i_2)=x_1][\gcd(i_2,i_3)=x_2]\cdots[\gcd(i_{n-1},i_n)=x_{n-1}]$$

对 $998244353$ 取模。

## 推导

$$
\sum_{i_1=1}^m\sum_{i_2=1}^m\cdots\sum_{i_n=1}^m[\gcd(i_1,i_2)=x_1][\gcd(i_2,i_3)=x_2]\cdots[\gcd(i_{n-1},i_n)=x_{n-1}]$$

式子看上去难以化简，那么就寻找它的性质。观察到每一个 $i$ 的取值都是只影响连续的两个位置的，对之后的填空是没有影响的，相当于只要记录前面一个位置填了什么，下一个位置就可以在此限制之下填，等效于若将此位记录进状态里，填空是无后效性的。

那么就请到 DP 出场了。发现 DP 只需要知道这是第几位和上一位填了什么就好了（由上面的观察），则将设 DP 状态： 

$ DP[i][j] $ 表示目前在第 $i$ 位，上一个空填的是 $j$。其中前面 $i$ 的一维可以滚掉。

初始状态是 $DP[1][j]=1$，结束状态为 $ans=\sum_{j=1}^mDP[n][j]$，这是好理解的。

关键在于转移方程的转换。先写出一个朴素的转移方程（本文中的 $x_i$ 其实是原本的 $x_{i-1}$）：

$DP[i][j]=\sum_{k=1}^mDP[i-1][k]\times[\gcd(j,k)=x_{i}]$，发现在原本的数据范围下会翻车。

那么就继续观察，这些里面最好处理的也是最熟悉的东西就是 $\gcd$，那么就从他入手。

在枚举的时候，只有在 $j \equiv 0 (\bmod x_i)$ 时才有可能会产生贡献，则将上界都除以 $x_i$，将柿子转换：

$DP[i][j]=\sum_{k=1}^{\lfloor{\frac{m}{x_i}}\rfloor}DP[i-1][k \times x_i]\times[\gcd(j,k)=1]$

$DP[i][j]=\sum_{k=1}^{\lfloor{\frac{m}{x_i}}\rfloor}DP[i-1][k \times x_i]\times\sum_{d\mid\gcd(j,k)}\mu(d)$

$DP[i][j]=\sum_{d\mid j}\mu(d)\times\sum_{k=1}^{\lfloor{\frac{m}{x_i \times d}}\rfloor}DP[i-1][k \times x_i \times d]$

然后继续观察有没有什么快速求解的方法。将其求和函数最好直接化为容易求和的方法，容易想到前缀和或者其他神秘的东西。继续研究，后面一个式子本身就是 DP 数组里的 $x_i \times d$ 的倍数项的求和。像这种求和，一般采用狄利克雷前/后缀和。则：

$G(d)=sum_{k=1}^{\lfloor{\frac{m}{x_i \times d}}\rfloor}DP[i-1][k \times x_i \times d]$

$DP[i][j]=\sum_{d\mid j}\mu(d)\times G(d)$

前面的式子是狄利克雷后缀和的形式，后面的式子是狄利克雷前缀和的形式，那么直接套用就做完了。

至于复杂度，它的 $x_i$ 不相等使得其最坏情况是调和级数的。

所以我们就解决了这个问题。

:::warning[冗长的代码]

```cpp
#include<bits/stdc++.h>
#define int long long
#define sn 2000005
#define mod 998244353
#define pi pair<int,int>
using namespace std;
int temptation=1,n,m,dp[sn],g[sn],dir[sn],x[sn],ans;
namespace number_theory_shai{
	int cnt,phi[sn],pri[sn],miu[sn],sig[sn],dsr[sn];
	bool vis[sn];
	void getphimiusig()
	{
		phi[1]=1,miu[1]=1,dsr[1]=1,sig[1]=1;
		for(int i=2;i<=1000000;i++)
		{
			if(!vis[i])
			{
				cnt++;
				pri[cnt]=i;
				phi[i]=i-1;
				miu[i]=-1;
				sig[i]=i+1;
				dsr[i]=i+1;
			}
			for(int j=1;j<=cnt&&i*pri[j]<=1000000;j++)
			{
				vis[i*pri[j]]=true;
				if(i%pri[j]==0)
				{
					dsr[i*pri[j]]=dsr[i]*pri[j]+1;
					sig[i*pri[j]]=sig[i]/dsr[i]*dsr[i*pri[j]];
					phi[i*pri[j]]=phi[i]*pri[j];
					break;
				}
				dsr[i*pri[j]]=dsr[pri[j]];
				sig[i*pri[j]]=sig[i]*sig[pri[j]];
				phi[i*pri[j]]=phi[i]*phi[pri[j]];
				miu[i*pri[j]]=-miu[i];
			}
		}
	}
}
using namespace number_theory_shai;
void getpre(int n)
{
	for(int i=1;i<=cnt&&pri[i]<=n;i++)
	{
		for(int j=1;j*pri[i]<=n;j++)
		{
			dir[pri[i]*j]=(dir[pri[i]*j]+dir[j])%mod;
		}
	}
}
void getsuf(int n)
{
	for(int i=1;i<=cnt&&pri[i]<=n;i++)
	{
		for(int j=n/pri[i];j>=1;j--)
		{
			dir[j]=(dir[pri[i]*j]+dir[j])%mod;
		}
	}
}
void berlichingen()
{
    
}
void shinano()
{
	cin>>n>>m,x[1]=1;
	for(int i=2;i<=n;i++)
	{
		cin>>x[i];
	}
	for(int i=1;i<=m;i++)
	{
		dp[i]=1;
	}
	for(int i=2;i<=n;i++)
	{
		for(int j=1;j<=m/x[i];j++)
		{
			dir[j]=dp[j*x[i]];
		}
		for(int j=1;j<=m/x[i-1];j++)
		{
			dp[j*x[i-1]]=0;
		}
		getsuf(m/x[i]);
		for(int j=1;j<=m/x[i];j++)
		{
			dir[j]=(dir[j]*miu[j]+mod)%mod;
		}
		getpre(m/x[i]);
		for(int j=1;j<=m/x[i];j++)
		{
			dp[j*x[i]]=dir[j];
		}
	}
	for(int i=1;i<=m;i++)
	{
		ans=(ans+dp[i])%mod;
	}
	cout<<ans<<'\n';
}
signed main()
{
    ios::sync_with_stdio(0);
    cin.tie(0),cout.tie(0);
    getphimiusig();
    while(temptation--)
    {
        berlichingen();
		shinano();
    }
    return 0;
}
```
