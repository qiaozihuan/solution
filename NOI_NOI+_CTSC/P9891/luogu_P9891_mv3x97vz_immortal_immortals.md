## 思路
1. 从左往右递推，$dp_{i,j}$ 表示第 $i$ 个数可选区间数量为 $j$ 的方案数。
1. 考虑只包含 $0$ 和 $1$ 的情况，每碰到一个 $1$。此 $1$ 的位置为 $i$，前面的 $1$ 的位置为 $k$，则可选区间数要加上：
$$C_{i-k-1}^{2}=\frac{(i-k-1)\times(i-k)}{2}$$
3. 考虑包含2的情况，对于每个 $2$，可选区间数（可选可不选的方案数）减去（必选的方案数）。
1. 利用容斥的思想， 可把 $2$ 拆成 $0$ 和 $1$，对答案的贡献即为 $0$ 的贡献减去 $1$ 的贡献。

时间复杂度 $O(n^4)$。
## 代码
```
#include<bits/stdc++.h>
using namespace std;
inline int read()
{
	int s=0,w=1;
	char ch=getchar();
	while(ch<'0'||ch>'9')
	{
		if(ch=='-')w=-1;
		ch=getchar();
	}
	while(ch>='0'&&ch<='9')
	{
		s=s*10+ch-'0';
		ch=getchar();
	}
	return s*w;
}
const int mod=1000000007;
long long ans;
int t,ll,n,m,dp[105][5565],f[105][5565],a[105];
int js(int a,int b)
{
    int sum=1;
    for(;b;b/=2,a=(long long)a*a%mod)
	{
		if(b%2!=0)
		{
			sum=(long long)sum*a%mod;
		}
	}
    return sum;
}
void work(int i,int j,int x)
{
    if(f[i][j]!=ll)
	{
		f[i][j]=ll;
		dp[i][j]=0;
	}
    dp[i][j]=(dp[i][j]+x)%mod;
}
int main()
{
    t=read();
    for(ll=1;ll<=t;ll++)
	{
        n=read();
		m=read();
        for(int i=1;i<=n;i++)
		{
			a[i]=read();
		}
        a[n+1]=1;
		work(0,0,1);
        for(int i=0;i<=n;i++)
        {
        	for(int j=0;j<=i*(i+1)/2;j++)
			{
				if(f[i][j]==ll&&dp[i][j])
				{
					for(int k=i+1;k<=n+1;k++)
					{
                        if(a[k]==1)
						{
							work(k,j+(k-i)*(k-i-1)/2,dp[i][j]);
							break;
						}
                        else if(a[k]==2)
						{
							work(k,j+(k-i)*(k-i-1)/2,-dp[i][j]);
						}
                    }
				}     
			}
		}
        ans=0;
        for(int i=0;i<=n*(n+1)/2;i++)
		{
			if(f[n+1][i]==ll)
			{
				ans=(ans+(long long)dp[n+1][i]*js(i,m))%mod;
			}
		}
        ans=(ans+mod)%mod;
        cout<<ans<<endl;
    }
    return 0;
}
```
