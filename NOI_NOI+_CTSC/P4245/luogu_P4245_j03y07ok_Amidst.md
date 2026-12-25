三模 NTT 题解怎么被撤光了，补一篇。

## 算法介绍

钦定题目给定的模数为 $p$。

考虑用三个模数分别对两个多项式进行 NTT，最后用 CRT 合并答案。

以下令 $H(x)=F(x)\cdot G(x)$。

由于 $n,m \le 10^5$ 且 $a_i,b_i \le 10^9$，令 $n,m$ 同阶，则乘法可能产生的最大系数为

$$n\cdot\max\{a_i\}\cdot\max\{b_i\}=10^5\times 10^9\times 10^9 = 10^{23}$$

所以我们要选择三个乘积超过 $$10^{23}$$ 的 NTT 模数。

一种比较常用的选法是

$$\begin{cases}p_1&=998244353\\p_2&=1004535809\\p_3&=469762049\end{cases}$$

其中 $998244353=2^{23}\times 119+1$，$1004535809=2^{21}\times 479+1$，$469762049=2^{26}\times 7+1$，这种选法的一大优点是这三个模数都有原根 $3$。

用三个模数分别做一遍乘法，得到

$$\begin{cases}[a_i]H(x)&\equiv c_{1,i}\pmod{p_1} \\ [a_i]H(x)&\equiv c_{2,i}\pmod{p_2
} \\ [a_i]H(x)&\equiv c_{3,i}\pmod{p_3}\end{cases}$$

我们发现 CRT 合并过程中会爆 `long long`。虽然你可以直接使用 `__int128`，但是我们还是可以推一下不用 `__int128` 的做法。

我们考虑两两合并，先合并前两个式子，有

$$[a_i]H(x) \equiv c_1p_2I_1+c_2p_1I_2 \pmod {p_1p_2}$$

其中 $I_1$ 表示 $p_2$ 关于 $p_1$ 的逆元，$I_2$ 表示 $p_1$ 关于 $p_2$ 的逆元。

龟速乘即可。

为了方便我们继续推式子，令 $c' = c_1p_2I_1+c_2p_1I_2$，$M=p_1p_2$，则

$$[a_i]H(x)\equiv c' \pmod M$$

我们将它写成

$$[a_i]H(x) = k_1M +c' = k_2m_3+c_3$$

关注后面的 $k_1M +c' = k_2m_3+c_3$，移项后有

$$k_1M \equiv c_3 - c' \pmod{m_3}$$

$$k_1 \equiv (c_3 - c')M^{-1} \pmod{m_3}$$

令 $c'' = (c_3 - c')M^{-1}$，设 $k_1 = k_1' m_3 + c''$。

代回去得到

$$[a_i]H(x)= (k_1' m_3 + c'')M+c'$$

$$[a_i]H(x)= k_1' m_3 M + c''M+c'$$

$$[a_i]H(x)= k_1' m_1m_2m_3 + c''m_1m_2 +c'$$

由于最终答案不超过 $10^{23}$，而 $m_1m_2m_3 \ge 10^{23}$，所以最终答案一定小于 $m_1m_2m_3$，故 $k_1'=0$

于是我们得到

$$[a_i]H(x)=c''m_1m_2+c'$$

套上题目给定的模数，

$$[a_i]H(x) \equiv c'' m_1m_2+c' \pmod p$$

## 正确性证明

我们对多项式分别用三个模数进行 NTT 以后得到的结果，使用 CRT 合并后得到的是三个同余方程的解集，这个解集形如

$$[a_i]H(x) = Km_1m_2m_3 + W$$

我们钦定 $K$ 和 $W$ 为常数，由于 $[a_i]H(x) \le 10^{23} \le m_1m_2m_3$，所以 $K$ 必然为 $0$，则最终答案只能是

$$[a_i]H(x) = W$$

所以我们得到的一定是唯一的正确结果。

关于复杂度，我们使用三个模数共做了 $9$ 次 NTT，所以最终时间复杂度仍然为 NTT 的 $O(n \log n)$，但是常数略大。

## 代码实现

我们注意到 $m_1m_2$ 乘上别的东西的时候会爆 `long long`，可以使用 $O(\log b)$ 的龟速乘，其中 $b$ 为乘数。

如果你不会 NTT，出门左转[模板](https://www.luogu.com.cn/problem/P3803)。

如果你不会 CRT，出门右转[模板](https://www.luogu.com.cn/problem/P1495)。

```cpp
#include <bits/stdc++.h>
//#include <bits/extc++.h>
#define N 800005 
#define __BEGIN_MULTITEST__ \
	signed T; \
	scanf("%d",&T); \
	while(T--) \
	{
#define __END_MULTITEST__ }
using namespace std;
//using namespace __gnu_cxx;
//using namespace __gnu_pbds;
namespace FNTT
{
	const long long modA=998244353,modB=1004535809,modC=469762049,G=3,M=1ll*modA*modB;
	long long mod;
	int rev[N];
	long long quick_pow(long long a,long long b,const long long mod)
	{
		int ret=1;
		while(b)
		{
			if(b&1)
				ret=1ll*ret*a%mod;
			a=1ll*a*a%mod;
			b>>=1;
		}
		return ret;
	}
	const long long MA=quick_pow(modB%modA,modA-2,modA),MB=quick_pow(modA%modB,modB-2,modB),MC=quick_pow(M%modC,modC-2,modC);
	long long slow_mul(long long a,long long b,const long long mod)
	{
		long long ret=0;
		while(b)
		{
			if(b&1)
				ret=(ret+a)%mod;
			a=(a<<1)%mod;
			b>>=1;
		}
		return ret;
	}
	void NTTinit(int &lim,int n)
	{
		lim=1;
		int l=-1;
		while(lim<=(n<<1))
		{
			lim<<=1;
			l++;
		}
		for(int i=0;i<lim;i++)	
			rev[i]=(rev[i>>1]>>1)|((i&1)<<l);
	}
	void NTT(int f[],int type,int lim,int mod)
	{
		for(int i=0;i<lim;i++)
			if(i<rev[i])
				swap(f[i],f[rev[i]]);
		for(int k=1;k<lim;k<<=1)
			for(int i=0,w=quick_pow(G,(mod-1)/(k<<1),mod);i<lim;i+=(k<<1))
				for(int j=0,prodw=1;j<k;j++,prodw=1ll*prodw*w%mod)
				{
					int x=f[i|j],y=1ll*f[i|j|k]*prodw%mod;
					f[i|j]=(x+y)%mod;
					f[i|j|k]=(x-y+mod)%mod;
				}
		if(type==-1)
		{
			int tmpinv=quick_pow(lim,mod-2,mod);
			f[0]=1ll*f[0]*tmpinv%mod;
			for(int i=1;i<=(lim>>1);i++)
			{
				f[i]=1ll*f[i]*tmpinv%mod;
				if(i!=lim-i)
					f[lim-i]=1ll*f[lim-i]*tmpinv%mod;
				swap(f[i],f[lim-i]);
			}
		}
	}
	long long CRT(int a,int b,int c)
	{
		long long A=(slow_mul(1ll*modB*a%M,MA,M)+slow_mul(1ll*modA*b%M,MB,M))%M;
		long long k=(c-A%modC+modC)%modC*1ll*MC%modC;
		return (1ll*k%mod*1ll*(M%mod)%mod+A%mod)%mod;
	}
	void mulNTT(const int f[],const int g[],int h[],int mod,int n,int lim)
	{
		static int a[N],b[N];
		memcpy(a,f,sizeof(int)*n);
		memcpy(b,g,sizeof(int)*n);
		memset(a+n,0,sizeof(int)*(lim-n));
		memset(b+n,0,sizeof(int)*(lim-n));
		NTT(a,1,lim,mod);
		NTT(b,1,lim,mod);
		for(int i=0;i<lim;i++)
			h[i]=1ll*a[i]*b[i]%mod;
		NTT(h,-1,lim,mod);
		memset(h+n,0,sizeof(int)*(lim-n));
	}
	void MTT(int f[],int g[],int h[],int n,int m)
	{
		int lim;
		NTTinit(lim,n+m);
		static int tmpa[N],tmpb[N],tmpc[N];
		mulNTT(f,g,tmpa,modA,n+m+1,lim);
		mulNTT(f,g,tmpb,modB,n+m+1,lim);
		mulNTT(f,g,tmpc,modC,n+m+1,lim);
		for(int i=0;i<=n+m;i++)
			h[i]=(CRT(tmpa[i],tmpb[i],tmpc[i])%mod+mod)%mod;
	}
}
using namespace FNTT;
int n,m;
int f[N],g[N],h[N];
signed main()
{
//	__BEGIN_MULTITEST__
	scanf("%d%d%lld",&n,&m,&mod);
	for(int i=0;i<=n;i++)
		scanf("%d",&f[i]);
	for(int i=0;i<=m;i++)
		scanf("%d",&g[i]);
	MTT(f,g,h,n,m);
	for(int i=0;i<=n+m;i++)
		printf("%d ",h[i]);
	printf("\n");
//	__END_MULTITEST__
	return 0;
}
```
