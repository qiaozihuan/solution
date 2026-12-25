$C_i^j$ 是 $k$ 的倍数等价于 $C_i^j \bmod k=0$。   
看见 $k$ 贼小一只还是质数，我们想到 Lucas 定理：$C_i^j \equiv C_{\lfloor \frac{i}{k} \rfloor}^{\lfloor \frac{j}{k} \rfloor} \times C_{i \bmod k}^{j \bmod k} \pmod k$。      
递归下去我们可以得到 $C_i^j \equiv \prod_a C_{x_a}^{y_a} \pmod k$，其中 $x$ 数组和 $y$ 数组是 $i$ 和 $j$ 的 $k$ 进制表示。    
只要有一项是 $0$，那么全部的乘积都是 $0$。   
而一个 $C_x^y=0$ 当且仅当 $x <y$。    
那么就可以数位 DP。状态为 $f_{i,sml,sam,lim_1,lim_2}$。$sml$ 表示当前 $i$ 是否已经小于当前 $j$，$sam$ 表示当前 $j$ 是否在 $i$ 上限，$lim_1$ 和 $lim_2$ 分别表示 $i$ 和 $j$ 是否到达 $n,m$ 上限。

```cpp
#include<stdio.h>
#include<string.h>
const int mod=1e9+7;
long long t,n,m,k;
int len1,s1[65],len2,s2[65];
long long f[65][2][2][2][2];
int max(int a,int b){return a>b?a:b;}
long long dfs(int wh,bool sml,
bool sam,bool lim1,bool lim2)
{
	if(!wh) return sml;
	if(~f[wh][sml][sam][lim1][lim2])
	return f[wh][sml][sam][lim1][lim2];
	int x=lim1?s1[wh]:k-1,y=lim2?s2[wh]:k-1;
	long long sum=0;for(int i=0;i<=x;i++)
	for(int j=0;j<=y&&(!sam||j<=i);j++)
	sum+=dfs(wh-1,sml|(i<j),sam&(j==i),
	lim1&(i==s1[wh]),lim2&(j==s2[wh])),sum%=mod;
	return f[wh][sml][sam][lim1][lim2]=sum;
}
long long sol()
{
	len1=len2=0,memset(f,-1,sizeof(f));
	memset(s1,0,sizeof(s1));
	memset(s2,0,sizeof(s2));
	while(n) s1[++len1]=n%k,n/=k;
	while(m) s2[++len2]=m%k,m/=k;
	return dfs(max(len1,len2),0,1,1,1);
}
int main()
{
	scanf("%lld%lld",&t,&k);while(t--)
	{
		scanf("%lld%lld",&n,&m);
		printf("%lld\n",sol()%mod);
	}
}
```
