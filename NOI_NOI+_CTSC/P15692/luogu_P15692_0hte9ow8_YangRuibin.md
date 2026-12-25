这道题大大加深了我对异或卷积本质的认识。
 
# 思路
 
首先不难写出 $O(n \times V)$ 的 DP，其中 $V$ 是值域。
 
$$
dp_{i,s} = dp_{i-1,s} + 2 \times dp_{i-1,s \operatorname{xor} A_i}
$$
 
考虑转移的本质，用异或卷积来表示转移过程。对于原转移数组，位置 $0$ 的值是 $1$，位置 $A_i$ 的值是 $2$。令进行异或变换后的数组为 $f_i$，则：$f_{i,j} = 1 + 2 \times (-1)^{\mathrm{popcount}(j \& A_i)}$。
 
那么 $n$ 个 $f$ 相乘后，令 $cnt_i$ 表示满足 $\mathrm{popcount}(i \& A_j) \equiv 0 \pmod 2$ 的 $A_j$ 的个数，那么 $f_i = 3^{cnt} \times (-1)^{n-cnt}$。最终对 $f$ 进行逆变换后，$f_0$ 就是答案。
 
我们发现关于 $cnt$ 的这个条件恰好与异或变换的定义相符，因此可以令 $g_i$ 表示值为 $i$ 的 $A_j$ 的个数，对 $g$ 进行异或变换即可直接求得每个 $i$ 对应的 $cnt$。

# 代码

```cpp
#include <bits/stdc++.h>
using namespace std;
#define ll long long
const int N=17,mod=998244353;
const ll ni2=(mod+1)>>1;
int n,tmp[1<<N],f[1<<N],g[1<<N],pw[1<<N];
void fwt(int *f)
{
	for(int i=0;i<N;i++)
	{
		memcpy(tmp,f,sizeof(tmp));
		for(int s=0;s<(1<<N);s++)
		{
			if(s&(1<<i))f[s]=(tmp[s^(1<<i)]+mod-tmp[s])%mod;
			else f[s]=(tmp[s]+tmp[s^(1<<i)])%mod;
		}
	}
}
void ifwt(int *f)
{
	for(int i=0;i<N;i++)
	{
		memcpy(tmp,f,sizeof(tmp));
		for(int s=0;s<(1<<N);s++)
		{
			if(s&(1<<i))f[s]=(tmp[s^(1<<i)]+mod-tmp[s])%mod*ni2%mod;
			else f[s]=(tmp[s]+tmp[s^(1<<i)])%mod*ni2%mod;
		}
	}
}
int main()
{
	scanf("%d",&n);
	pw[0]=1;
	for(int i=1,x;i<=n;i++)
		scanf("%d",&x),++g[x],pw[i]=pw[i-1]*3ll%mod;
	fwt(g);
	for(int i=0;i<(1<<N);i++)
	{
		int even=(n+g[i])*ni2%mod,odd=n-even;
		f[i]=pw[even]*((odd&1)?(mod-1ll):1ll)%mod;
	}
	ifwt(f);
	printf("%d",f[0]);
	return 0;
}
```
