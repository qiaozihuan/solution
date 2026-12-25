第一篇题解有些地方讲得不是很好，我根据其参考的原文重新写一篇吧。

这题比较巧妙的思考方式是分层考虑，我们考虑每一行独立分析。

首先我们定义移动 $i$ 个平台的那一层叫第 $i$ 层，也就是从下往上第 $i+1$ 只。

为啥呢？因为每一行都是独立的，我们考虑最高的平台，要是转换之后不变，那么其高度不变，为了让奶牛落在这个位置，前面必然也有一个最高的平台来给其贡献（不可能更高，我们前面假设了）。其他的层数情况类似。

进一步地，我们发现每一层应该都是循环节，由于第 $i$ 层会移动 $i$ 个平台，所以最大循环层应该是 $\gcd(i,n)$。

考虑层与层之间的关系，显然第 $i-1$ 层为了”托起“第 $i$ 层，所以其循环节必然是第 $i$ 层循环节的约数。

我们发现循环节是 $i$ 的约数，考虑下面一层 $i-1$，显然 $\gcd(i-1,i)=1$，所以第 $i-1$ 层循环节为 $1$，进一步地，除了最高层，其他层都是满的。

因此我们枚举最高层即可，对于每种最高层 $m$，循环节内显然有 $2^{\gcd(m,n)}-1$ 种方案，也就是咋选都行了，但是不能都选，不然这种情况已经被认为是 $m+1$ 层不选，而 $m$ 层不能这么认为，所以整体答案要加一。
$$
1+\sum_{i=1}^{n-1}(2^{\gcd(i,n)}-1)
$$
你可以化简一下：
$$
2-n+\sum_{i=1}^{n-1}2^{\gcd(i,n)}
$$
右边的式子可以利用欧拉函数计算，这个技巧比较经典，不多赘述。
$$
\sum_{i|n}2^{\dfrac n i}\varphi(i)
$$
考虑枚举因数，在这个过程中会枚举到每一种质因子，可将欧拉函数一并算出。

我们可以计算一下时间复杂度，枚举因数的时间复杂度大概是 $\mathcal O(\sqrt n\log n)$。

```cpp
#include<bits/stdc++.h>
#define LL long long
using namespace std;
const LL mod=998244353;
const LL N=1e6+5;
LL n,ans,cnt[N][2],tot;
LL ksm(LL x,LL y)
{
	LL ans=1;
	while(y)
	{
		if(y&1)ans=ans*x%mod;
		x=x*x%mod;
		y>>=1;
	}
	return ans;
}
void dfs(LL x,LL t,LL phi)
{
	if(x>tot)
	{
		if(t==n)return;
		ans=(ans+ksm(2,t)*phi%mod)%mod;
		return;
	}
	dfs(x+1,t,phi);
	phi*=(cnt[x][0]-1);
	for(int i=1;i<=cnt[x][1];i++)
	{
		t/=cnt[x][0];
		dfs(x+1,t,phi);
		phi*=cnt[x][0];
	}
}
int main()
{
	scanf("%lld",&n);
	LL t=n;
	for(LL i=2;i*i<=t;i++)
	{
		if(t%i==0)
		{
			LL b=0;
			while(t%i==0)
			{
				t/=i;
				b++;
			}
			cnt[++tot][0]=i,cnt[tot][1]=b;			
		}

	}
	if(t!=1)
	{
		cnt[++tot][0]=t,cnt[tot][1]=1;
	}
	dfs(1,n,1);
	ans=(ans-n+2)%mod;
	ans=(ans%mod+mod)%mod;
	printf("%lld",ans);
}
```
