### 题意
设 $\text{inv}_{\pi}$ 表示排列 $\pi$ 的逆序对数。如果 $\pi$ 长度为 $n$ 则有

$$\text{inv}_{\pi}=\sum\limits_{i=1}^{n}\sum\limits_{j=i+1}^{n}[\pi_i>\pi_j]$$

给定两个正整数 $n,k$，和一个排列 $\pi^\prime$，定义一个长度为 $n$ 的排列 $\pi$ 的权值 $\text{val}_{\pi}$ 为

$$\text{val}_{\pi}=\prod\limits_{i=1}^{n}\prod_{j=i+1}^{n}\pi_i^{[\pi_{i}>\pi_j]}$$

对于 $0\leq m\leq k$ 求

$$\sum\limits_{\pi}[\text{inv}_\pi=m]\text{val}_\pi$$

其中 $\pi$ 是长度为 $n$ 的排列。

$\texttt{Data Range:}2\leq n\leq 998244352$，$1\leq k\leq \min(2\times 10^5,\frac{n(n-1)}{2})$。

### 题解

当时忘记上传出题人题解了，现在突然想起来这件事，所以补一发。

首先考虑 DP，设 $f_{i,j}$ 表示长度为 $i$ 逆序对数量为 $j$ 的所有排列的权值之和，那么有

$$f_{i,j}=\sum\limits_{k=0}^{i-1}i^kf_{i-1,j-k}$$

设 $F_i(x)$ 表示一行的 GF，则有

$$F_i(x)=F_{i-1}(x)\left(\sum\limits_{j=0}^{i-1}i^jx^j\right)$$

注意到右边是等比数列求和的形式，也即

$$F_i(x)=F_{i-1}(x)\frac{1-i^ix^i}{1-ix}$$

所以答案的 GF 为

$$\prod\limits_{i=1}^{n}\frac{1-i^ix^i}{1-ix}$$

显然考虑分成分母和分子两部分计算，先考虑计算分子，则有

$$\ln\left(\prod\limits_{i=1}^{n}1-i^ix^i\right)=\sum\limits_{i=1}^{n}\ln(1-i^ix^i)$$

有泰勒展开式：

$$\ln(1-ax^b)=-\sum\limits_{i=1}^{\infty}\frac{a^ix^{bi}}{i}$$

直接计算，这部分时间复杂度为 $O(k\log k)$，接下来考虑分母，很明显有

$$\prod\limits_{i=1}^{n}(1-ix)=\sum\limits_{i=0}^{n}(-1)^i\begin{bmatrix}n+1\\n+1-i\end{bmatrix}x^i$$

直接计算第一类斯特林数复杂度为 $O(n\log n)$，但是有更好的做法。注意到式子可以写成这样：

$$\prod\limits_{i=1}^{n-1}(1-ix)=\sum\limits_{i=0}^{n}(-1)^{i}\begin{bmatrix}n\\n-i\end{bmatrix}x^{i}$$

考虑直接算这个东西的逆，相当于我需要凑出一个 $f_n$ 使得

$$\sum\limits_{i=0}^{n}(-1)^{n-i}\begin{bmatrix}n\\i\end{bmatrix}f_{i}=[n=0]$$

这个时候我们马上想到了两类斯特林数之间的反转公式，然而直接做显得非常不好做，考虑将右边的 $[n=0]$ 换成 $[n=k]$，则有

$$\sum\limits_{i=0}^{n}(-1)^{n-i}\begin{bmatrix}n\\i\end{bmatrix}f_{i}=[n=k]$$

这个时候直接套公式有 $f_i=\begin{Bmatrix}i\\k\end{Bmatrix}$，所以将这个东西再平移回来，即 $f_i=\begin{Bmatrix}i+k\\k\end{Bmatrix}$。

这个很明显是一列第二类斯特林数的形式，直接求即可，复杂度 $O(k\log k)$。

### 代码

代码是三年前的。

```cpp
#include<bits/stdc++.h>
using namespace std;
typedef int ll;
typedef long long int li;
typedef unsigned long long int ull;
const ll MAXN=524291,MOD=998244353;
ll n,kk,x,r;
ll omgs[MAXN],fact[MAXN],finv[MAXN],invf[MAXN],f[MAXN],g[MAXN];
ll h[MAXN];
inline ll read()
{
    register ll num=0,neg=1;
    register char ch=getchar();
    while(!isdigit(ch)&&ch!='-')
    {
        ch=getchar();
    }
    if(ch=='-')
    {
        neg=-1;
        ch=getchar();
    }
    while(isdigit(ch))
    {
        num=(num<<3)+(num<<1)+(ch-'0');
        ch=getchar();
    }
    return num*neg;
}
inline ll qpow(ll base,ll exponent)
{
    ll res=1;
    while(exponent)
    {
        if(exponent&1)
        {
            res=(li)res*base%MOD;
        }
        base=(li)base*base%MOD,exponent>>=1;
    }
    return res;
}
inline void setupOmg(ll cnt)
{
    ll limit=__lg(cnt)-1;
    omgs[0]=1,omgs[1<<limit]=qpow(31,1<<(21-limit));
    for(register int i=limit;i;i--)
    {
        omgs[1<<(i-1)]=(li)omgs[1<<i]*omgs[1<<i]%MOD;
    }
    for(register int i=1;i<cnt;i++)
    {
        omgs[i]=(li)omgs[i&(i-1)]*omgs[i&-i]%MOD;
    }
}
inline void setup(ll cnt)
{
    fact[0]=fact[1]=finv[0]=invf[1]=1;
    for(register int i=2;i<=cnt;i++)
    {
        fact[i]=(li)fact[i-1]*i%MOD,invf[i]=MOD-(li)(MOD/i)*invf[MOD%i]%MOD;
    }
	finv[cnt]=qpow(fact[cnt],MOD-2);
	for(register int i=cnt-1;i;i--)
	{
		finv[i]=(li)finv[i+1]*(i+1)%MOD;
	}
}
inline ll& reduce(ll &x)
{
	return x+=x>>31&MOD;
}
inline void DIF(ll *cp,ll cnt)
{
	ll lim=__lg(cnt),len=cnt>>1,x;
	for(register int i=0;i<lim;i++,len>>=1)
	{
		for(register int *j=cp,*omg=omgs;j!=cp+cnt;j+=len<<1,omg++)
		{
			for(register int *k=j;k!=j+len;k++)
			{
				x=(li)*omg*k[len]%MOD,reduce(k[len]=*k-x),reduce(*k+=x-MOD);
			}
		}
	}
}
inline void DIT(ll *cp,ll cnt)
{
	ll lim=__lg(cnt),len=1,x,invl;
	for(register int i=0;i<lim;i++,len<<=1)
	{
		for(register int *j=cp,*omg=omgs;j!=cp+cnt;j+=len<<1,omg++)
		{
			for(register int *k=j;k!=j+len;k++)
			{
				reduce(x=*k+k[len]-MOD);
				k[len]=(li)(*k-k[len]+MOD)**omg%MOD,*k=x;
			}
		}
	}
	reverse(cp+1,cp+cnt),invl=MOD-(MOD-1)/cnt;
	for(register int i=0;i<cnt;i++)
	{
		cp[i]=(li)cp[i]*invl%MOD;
	}
}
inline void NTT(ll *cp,ll cnt,ll inv)
{
    inv==1?DIF(cp,cnt):DIT(cp,cnt);
}
inline void deriv(ll fd,ll *f,ll *res)
{
    for(register int i=1;i<fd;i++)
    {
        res[i-1]=(li)f[i]*i%MOD;
    }
    res[fd-1]=0;
}
inline void integ(ll fd,ll *f,ll *res)
{
    for(register int i=1;i<fd;i++)
    {
        res[i]=(li)f[i-1]*invf[i]%MOD;
    }
    res[0]=0;
}
inline void conv(ll fd,ll *f,ll *g,ll *res)
{
    static ll tmpf[MAXN],tmpg[MAXN];
    ll cnt=1,limit=-1;
    while(cnt<(fd<<1))
    {
        cnt<<=1,limit++;
    }
    for(register int i=0;i<cnt;i++)
    {
		tmpf[i]=i<fd?f[i]:0,tmpg[i]=i<fd?g[i]:0;
    }
    NTT(tmpf,cnt,1),NTT(tmpg,cnt,1);
    for(register int i=0;i<cnt;i++)
    {
		tmpf[i]=(li)tmpf[i]*tmpg[i]%MOD;
    }
    NTT(tmpf,cnt,-1),memcpy(res,tmpf,fd<<2);
}
inline void inv(ll fd,ll *f,ll *res)
{
	static ll tmp[MAXN],tmpr[MAXN];
	ll cnt=2,limit=0;
	tmpr[0]=res[0]=qpow(f[0],MOD-2);
	while(cnt<(fd<<1))
	{
		for(register int i=0;i<cnt;i++)
		{
			tmp[i]=f[i],tmpr[i]=i<(cnt>>1)?res[i]:0;
		}
		NTT(tmp,cnt,1),NTT(tmpr,cnt,1);
		for(register int i=0;i<cnt;i++)
		{
			tmp[i]=(li)tmp[i]*tmpr[i]%MOD;
		}
		NTT(tmp,cnt,-1),memset(tmp,0,cnt<<1),NTT(tmp,cnt,1);
		for(register int i=0;i<cnt;i++)
		{
			tmp[i]=(li)tmp[i]*tmpr[i]%MOD;
		}
		NTT(tmp,cnt,-1);
		for(register int i=(cnt>>1);i<cnt;i++)
		{
			res[i]=!tmp[i]?0:MOD-tmp[i];
		}
		cnt<<=1,limit++;
	}
	for(register int i=fd;i<cnt;i++)
	{
		res[i]=0;
	}
}
inline void lnDeriv(ll fd,ll *f,ll *res)
{
	static ll tmp[MAXN],tmp2[MAXN],tmp3[MAXN],tmp4[MAXN];
	ll cnt=1,r,invr;
	if(fd<=1)
	{
		return (void)(res[0]=(li)f[0]*qpow(f[0],MOD-2));
	}
	while(cnt<=fd)
	{
		cnt<<=1;
	}
	inv(cnt>>1,f,tmp4),deriv(fd,f,tmp),memcpy(tmp3,tmp,cnt<<1);
	for(register int i=0;i<cnt;i++)
	{
		tmp2[i]=i<(cnt>>1)?tmp4[i]:0,tmp3[i]=i<(cnt>>1)?tmp3[i]:0; 
	}
	NTT(tmp2,cnt,1),NTT(tmp3,cnt,1);
	for(register int i=0;i<cnt;i++)
	{
		res[i]=tmp3[i]=(li)tmp3[i]*tmp2[i]%MOD;
	}
	NTT(res,cnt,-1),r=MOD-(MOD-1)/cnt,invr=qpow(r,MOD-2);
	for(register int i=0;i<cnt;i++)
	{
		res[i]=tmp4[i]=i<(cnt>>1)?res[i]:0,tmp3[i]=f[i];
	}
	NTT(tmp3,cnt,1),NTT(tmp4,cnt,1);
	for(register int i=0;i<cnt;i++)
	{
		tmp3[i]=(li)tmp3[i]*tmp4[i]%MOD;
	}
	NTT(tmp3,cnt,-1),reverse(tmp3+1,tmp3+cnt);
	for(register int i=(cnt>>1);i<cnt;i++)
	{
		tmp3[i]=(tmp3[cnt-i]+MOD-tmp[i])%MOD;
	}
	for(register int i=0;i<(cnt>>1);i++)
	{
		tmp3[i]=(li)tmp3[i]*invr%MOD;
	}
	memset(tmp3,0,cnt<<1),NTT(tmp3,cnt,1);
	for(register int i=0;i<cnt;i++)
	{
		tmp3[i]=(li)tmp3[i]*tmp2[i]%MOD;
	}
	NTT(tmp3,cnt,-1);
	for(register int i=cnt>>1;i<cnt;i++)
	{
		res[i]=MOD-tmp3[i];
	}
}
inline void ln(ll fd,ll *f,ll *res)
{
	static ll der[MAXN];
	lnDeriv(fd,f,der),integ(fd,der,res);
}
inline void exp(ll fd,ll *f,ll *res)
{
    static ll texp[MAXN];
    if(fd==1)
    {
        return (void)(res[0]=1);
    }
    exp((fd+1)>>1,f,res),ln(fd,res,texp),texp[0]=(f[0]+1-texp[0]+MOD)%MOD;
    for(register int i=1;i<fd;++i)
    {
        texp[i]=(f[i]-texp[i]+MOD)%MOD;
    }
    conv(fd,texp,res,res);
}
int main()
{
    n=read(),setupOmg(524288),setup((kk=read())+5);
    for(register int i=0;i<=kk;i++)
    {
    	f[i]=finv[i+1];
	}
	ln(kk+1,f,g);
	for(register int i=0;i<=kk;i++)
	{
		g[i]=(li)g[i]*n%MOD,f[i]=0;
	}
	exp(kk+1,g,f),x=1;
	for(register int i=0;i<=kk;i++)
	{
		f[i]=(li)f[i]*x%MOD,x=(li)x*(i+n+1)%MOD,g[i]=0;
	}
	for(register int i=1;i<=min(n,kk);i++)
	{
		x=1,r=qpow(i,i);
		for(register int j=i,k=1;j<=kk;j+=i,k++)
		{
			x=(li)x*r%MOD,h[j]=(h[j]+(li)x*invf[k])%MOD;
		}
	}
	for(register int i=0;i<=kk;i++)
	{
		h[i]=!h[i]?0:MOD-h[i];
	}
	exp(kk+1,h,g),conv(kk+1,f,g,f);
	for(register int i=0;i<=kk;i++)
	{
		printf("%d ",f[i]);
	}
}
```
