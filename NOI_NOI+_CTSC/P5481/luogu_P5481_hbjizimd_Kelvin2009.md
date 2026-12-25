这是一类比较经典的排列组合。

要求单行序列单调不降，其实就是考虑这 $k$ 个数每个数被选了几次。

但是有的数可以没被选过，所以直接对所有数的总被选次数 $m$ 进行插板显然不对。

于是引出一个经典思路：先给每个数都选一次，再进行插板，这样插板插出 1 的间隔就是没被选过。把插出的方案里每个数的被选次数减 1 就是真实的被选次数。

于是每行可以有 $C_{m+k-1}^{k-1}$ 种方案。

由于 $k$ 的范围过大，考虑杨辉三角的对称性。则有：
$$C_{m+k-1}^{k-1}=C_{m+k-1}^{m}$$ 

所以单行的总方案数 $s$ 为 $C_{m+k-1}^{m}$。

这样的作用在于，由于不保证 $p$ 和组合数的分母互质，无法用逆元，只能直接从分子中消去分母。

直接消掉太慢了，考虑质因数分解。有一个重要结论：勒让德定理
$$L_p(n!)=\sum\limits_{k\geqslant1}^{\infty}\left\lfloor\dfrac{n}{p^k}\right\rfloor$$ 

可以参考[这篇](https://blog.csdn.net/liangzhaoyang1/article/details/52431214)。

而表格有顺序区别，所以考虑填入的每行。总共有 $A_{n}^{s}$ 个不同的表格。


---

代码：


---


```cpp
#include<bits/stdc++.h>
using namespace std;
const int range=2e5+5;
int n,m,k;
long long mod;
bool flag[range];
int len,tim[range],fac[range],prime[range];
inline void init()
{
	for(int i=2;i<=m;i++)
	{
		if(flag[i]) continue;
		prime[++len]=i;
		for(int j=i+i;j<=m;j+=i) flag[j]=true;
	}
	for(int i=1;i<=len;i++)
	{
		int base=prime[i];
		while(m/base>=1) tim[i]+=m/base,base*=prime[i];
		//cout << tim[i] << endl;
	}
	return ;
}
int main()
{
	scanf("%d%d%d%lld",&n,&m,&k,&mod);
	init();
	for(int i=0;i<m;i++) fac[i]=k+i;//cout << k+i << " ";
	//cout << endl;
	for(int i=1;i<=len;i++)
	{
		int posi=((k+prime[i]-1)/prime[i])*prime[i];
		posi-=k;
		for(int j=posi;j<m;j+=prime[i])
		{
			//cout << fac[j] << " ";
			while(fac[j]%prime[i]==0)
			{
				fac[j]/=prime[i];
				tim[i]--;
				if(!tim[i]) break;
			}
			if(!tim[i]) break;
		}
	}
	//cout << endl;
	long long pai=1ll,ans=1ll;
	for(int i=0;i<m;i++) (pai*=fac[i])%=mod;
	//cout << pai << endl;
	for(int i=1;i<=n;i++) (ans*=(((pai-i+1ll)%mod+mod)%mod))%=mod;
	printf("%lld",ans);
	return 0;
}
```
