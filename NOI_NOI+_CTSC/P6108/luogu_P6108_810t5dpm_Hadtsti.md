### 题意简述

对长度为 $n(1\le n\le 5\times 10^6)$ 的全 $0$ 的序列 $a_i$ 进行 $q(1\le q\le 10^5)$ 次操作。操作分两种：

1. 区间加

2. 求区间里所有子序列的方差之和。

### 题目分析

在处理之前我们先转化一下方差的形式：

$$\frac{\displaystyle\sum_{i=1}^n(a_i-\bar a)^2}n=\frac{\displaystyle\sum_{i=1}^na_i^2}n-\displaystyle\frac{\left(\displaystyle\sum_{i=1}^na_i\right)^2}{n^2}=\frac{\displaystyle\sum_{i=1}^na_i^2}n-\displaystyle\frac{\left(\displaystyle\sum_{i=1}^na_i^2\right )+\left(\displaystyle\sum_{i=1}^n\sum_{j=1}^n (a_i a_j\times [i\neq j])\right)}{n^2}$$


先分析对于序列 $a_1,a_2,\cdots,a_n$，其所有子序列的方差之和。可以发现答案只与 $\displaystyle\sum_{i=1}^na_i^2$ 和 $\displaystyle\sum_{i=1}^n\sum_{j=1}^n (a_i a_j\times [i\neq j])$ 有关。问题在于求它们的系数。

暴力化一下式子，就能得到答案是：

$$\left (\sum_{i=1}^na_i^2\right)\times\left (\sum_{i=1}^n \left( \frac{\binom{n-1}{i-1}}{i}-\frac{\binom{n-1}{i-1}}{i^2}\right)\right)+\left (\sum_{i=1}^n\sum_{j=1}^n (a_i a_j\times [i\neq j])\right)\times\left (\sum_{i=2}^n \frac{\binom{n-2}{i-2}}{i^2}\right)$$

考虑快速求这几个系数。不妨设 $A_n=\displaystyle\sum_{i=1}^n \frac{\binom{n-1}{i-1}}{i},B_n=\displaystyle\sum_{i=1}^n \frac{\binom{n-1}{i-1}}{i^2},C_n=\sum_{i=2}^n \frac{\binom{n-2}{i-2}}{i^2}$，则对 $A_n$ 有：

$$\begin{aligned}
A_n &=\sum_{i=1}^n \frac{\binom{n-1}{i-1}}{i} \\
&=\sum_{i=1}^n \frac{(n-1)!}{(n-i)!\times(i-1)!\times i}\\
&=\sum_{i=1}^n \frac{(n-1)!}{(n-i)!\times i!}\\
&=\frac1n\sum_{i=1}^n \binom{n}{i}\\
&=\frac{2^n-1}n
\end{aligned}
$$

对 $B_n$ 有：

$$\begin{aligned}
B_n &=\sum_{i=1}^n \frac{\binom{n-1}{i-1}}{i^2} \\
&=\sum_{i=1}^n \frac{(n-1)!}{(n-i)!\times i!\times i}\\
&=\frac1n\sum_{i=1}^n \frac{\binom{n}{i}}i\\
\end{aligned}
$$

转化一下得

$$\begin{aligned}
nB_n &=\sum_{i=1}^n \frac{\binom{n}{i}}i\\
&=\frac1n+\sum_{i=1}^{n-1} \frac{\binom{n-1}{i}+\binom{n-1}{i-1}}i\\
&=(n-1)B_{n-1}+\frac1n+\sum_{i=1}^{n-1} \frac{\binom{n-1}{i-1}}i\\
&=(n-1)B_{n-1}+\frac1n+A_n-\frac1n\\
&=(n-1)B_{n-1}+A_n\\
\end{aligned}
$$

即 $\displaystyle B_n=\frac{\displaystyle\sum_{i=1}^nA_i}{n}$。

对 $C_n$ 有：

$$\begin{aligned}
C_n&=\sum_{i=2}^n \frac{\binom{n-2}{i-2}}{i^2}\\
&=\sum_{i=2}^n \left(\frac{(n-2)!}{(n-i)!\times (i-2)!}\times\frac1{i^2} \right)\\
&=\sum_{i=2}^n \left(\frac{(n-2)!}{(n-i)!\times (i-2)!}\times\left(\frac1{i\times(i-1)} -\frac1{i^2\times(i-1)}\right)\right)\\
&=\sum_{i=2}^n \left(\frac{(n-2)!}{(n-i)!\times i!} -\frac{(n-2)!}{(n-i)!\times i!}\times\frac1i\right)\\
&=\frac{\left(\displaystyle\sum_{i=2}^n\binom{n}{i} \right)-\left(\displaystyle\sum_{i=2}^n\frac{\binom{n}{i}}{i}\right)}{n\times(n-1)}\\
&=\frac{2^n-n-1-(nB_n-n)}{n\times(n-1)}\\
&=\frac{2^n-nB_n-1}{n\times(n-1)}
\end{aligned}
$$

这样，只要线性预处理 $2$ 的幂和 $1\sim n$ 的逆元，就可以以 $O(n)$ 的复杂度算出 $A_1\sim A_n,B_1\sim B_n,C_1\sim C_n$ 了。

回到原题。我们需要在区间加操作的同时维护区间值的平方和以及区间值两两积之和。可以使用线段树，详情见[ P1471 方差](https://www.luogu.com.cn/problem/P1471)。而二者的系数已经预处理出来了，分别乘一下加起来就行。总的时间复杂度为 $O(n+q\log n)$。

### 代码实现

```cpp
#include<bits/stdc++.h>
using namespace std;
const int mod=998244353;
int n,q,ans1,ans2,op,x,y,z,pow2[5000010],inv[5000010];
int A[5000010],B[5000010],C[5000010];
struct node
{
	int sum,sq,tag;
}tr[20000010];
int modadd(int x,int y)
{
	return x+y>=mod?x+y-mod:x+y;
}
void pushup(int p)
{
	tr[p].sum=modadd(tr[p<<1].sum,tr[p<<1|1].sum);
	tr[p].sq=modadd(tr[p<<1].sq,tr[p<<1|1].sq);
}
void addtag(int p,int tag,int l,int r)
{
	tr[p].sq=modadd(tr[p].sq,modadd(2ll*tag*tr[p].sum%mod,1ll*(r-l+1)*tag%mod*tag%mod));
	tr[p].sum=modadd(tr[p].sum,1ll*tag*(r-l+1)%mod);
	tr[p].tag=modadd(tr[p].tag,tag);
}
void pushdown(int p,int l,int r)
{
	if(tr[p].tag)
	{
		int mid=l+r>>1;
		addtag(p<<1,tr[p].tag,l,mid);
		addtag(p<<1|1,tr[p].tag,mid+1,r);
		tr[p].tag=0;
	}
}
void change(int p,int L,int R,int tag,int l=1,int r=n)
{
	if(l>=L&&r<=R)
		return addtag(p,tag,l,r);
	pushdown(p,l,r);
	int mid=l+r>>1;
	if(mid>=L)
		change(p<<1,L,R,tag,l,mid);
	if(mid<R)
		change(p<<1|1,L,R,tag,mid+1,r);
	pushup(p);
}
int query1(int p,int L,int R,int l=1,int r=n)
{
	if(l>=L&&r<=R)
		return tr[p].sum;
	pushdown(p,l,r);
	int mid=l+r>>1,res=0;
	if(mid>=L)
		res=query1(p<<1,L,R,l,mid);
	if(mid<R)
		res=modadd(res,query1(p<<1|1,L,R,mid+1,r));
	return res;
}
int query2(int p,int L,int R,int l=1,int r=n)
{
	if(l>=L&&r<=R)
		return tr[p].sq;
	pushdown(p,l,r);
	int mid=l+r>>1,res=0;
	if(mid>=L)
		res=query2(p<<1,L,R,l,mid);
	if(mid<R)
		res=modadd(res,query2(p<<1|1,L,R,mid+1,r));
	return res;
}
int main()
{
	scanf("%d%d",&n,&q);
	pow2[0]=1;
	for(int i=1;i<=n+2;i++)
		pow2[i]=modadd(pow2[i-1],pow2[i-1]);
	inv[1]=1;
	for(int i=2;i<=n+2;i++)
		inv[i]=1ll*(mod-mod/i)*inv[mod%i]%mod;
	for(int i=1;i<=n;i++)
	{
		A[i]=1ll*modadd(pow2[i],mod-1)*inv[i]%mod;
		B[i]=modadd(B[i-1],A[i]);
		if(i>1)
			C[i]=1ll*modadd(pow2[i],mod-B[i]-1)*inv[i]%mod*inv[i-1]%mod;
	}
	for(int i=1;i<=n;i++)
		B[i]=1ll*inv[i]*B[i]%mod;
	for(int i=1;i<=q;i++) 
	{
		scanf("%d%d%d",&op,&x,&y);
		if(op==1)
		{
			scanf("%d",&z);
			change(1,x,y,z);
		}
		else
		{
			ans1=query2(1,x,y),ans2=query1(1,x,y);
			ans2=modadd(1ll*ans2*ans2%mod,mod-ans1);
			printf("%d\n",modadd(1ll*modadd(A[y-x+1],mod-B[y-x+1])*ans1%mod,mod-1ll*C[y-x+1]*ans2%mod));
		}
	}
	return 0;
}
```
