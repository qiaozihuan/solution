## [P4213 题目](https://www.luogu.com.cn/problem/P4213)

杜教筛可以在低于线性时间的复杂度内求积性函数前缀和。
### 杜教筛
设数论函数 $f$ 的前缀和 $S(n)=\sum_{i=1}^nf(i)$。

设有一数论函数 $g$，令 $h=f*g$。
$$\begin{aligned}\sum_{i=1}^nh(i)&=\sum_{i=1}^n\sum_{d|i}g(d)f(\frac{i}{d})\\&=\sum_{d=1}^n g(d)\sum_{j=1}^{\lfloor\frac{n}{d}\rfloor}f(j)\\&=\sum_{d=1}^n g(d)S(\lfloor\frac{n}{d}\rfloor)\\&=g(1)S(n)+\sum_{d=2}^n g(d)S(\lfloor\frac{n}{d}\rfloor)\end{aligned}$$
将上面的等式变形得
$$g(1)S(n)=\sum_{i=1}^nh(i)-\sum_{i=2}^ng(i)S(\lfloor\frac{n}{i}\rfloor)$$
在知道 $O(\sqrt{n})$ 个 $S(\lfloor\frac{n}{i}\rfloor)$ 的值的情况下，显然 $\sum_{i=2}^ng(i)S(\lfloor\frac{n}{i}\rfloor)$ 可以整除分块，但想要在 $O(\sqrt{n})$ 求出 $S(n)$ 的值，我们还需要在 $O(1)$ 的时间内求出 $g$ 和 $h$ 的前缀和。

但仍有一个问题，就是我们还需要计算 $S(\lfloor\frac{n}{i}\rfloor)$ 的值，虽然 $\lfloor\frac{n}{i}\rfloor$ 的值只有 $O(\sqrt{n})$ 个，但是为计算 $S(\lfloor\frac{n}{i}\rfloor)$ 的值，我们还需计算  $S(\lfloor\frac{\lfloor\frac{n}{i}\rfloor}{j}\rfloor)(2\le j\le\lfloor\frac{n}{i}\rfloor)$ 的值，但众所周知，$S(\lfloor\frac{\lfloor\frac{n}{i}\rfloor}{j}\rfloor)=S(\lfloor\frac{n}{i\times j}\rfloor)$，不难发现这个值在计算 $S(\lfloor\frac{n}{i}\rfloor)$ 的值的时候一定被计算过了，也就是说，我们总共只要计算 $O(\sqrt{n})$ 个 $S(\lfloor\frac{n}{i}\rfloor)$ 的值。

那么这样做的复杂度是多少呢？经过上面的推导，我们可以得出在知道 $O(\sqrt{n})$ 个 $S(\lfloor\frac{n}{i}\rfloor)$ 的值的情况下，计算 $S(n)$ 的复杂度是 $O(\sqrt{n})$ 的，那么根据 $\lfloor\frac{n}{i}\rfloor$ 的性质，我们将复杂度分为两部分计算：

$$\begin{aligned}\sum_{i=1}^{{n}}\sqrt{\frac{n}{i}}+\sum_{i=1}^{\sqrt{n}}\sqrt{i}&=O(\sum_{i=1}^{\sqrt{n}}\sqrt{\frac{n}{i}}+\sum_{i=1}^{\sqrt{n}}\sqrt{i})\\&=O(\sum_{i=1}^{\sqrt{n}}\sqrt{\frac{n}{i}}+\sum_{i=1}^{\sqrt{n}}\sqrt{i})\\&=O(\sum_{i=1}^{\sqrt{n}}\sqrt{\frac{n}{i}})\\&=O(\sqrt{n}\sum_{i=1}^{\sqrt{n}}\sqrt{\frac{1}{i}})\end{aligned}$$

第三行是因为后面的部分对整体的影响很小，所以不必计算。

这里我们需要运用一个微积分的结论：$O(\sum_{i=1}^mi^k)=O(m^{k+1})$，不难发现上面的式子的后半部分即 $m=\sqrt{n},k=-\frac{1}{2}$ 的情况，于是
$$O(\sqrt{n}\sum_{i=1}^{\sqrt{n}}\sqrt{\frac{1}{i}})=O(\sqrt{n}\times\sqrt{\sqrt{n}})=O(n^{\frac{3}{4}})$$
不过，如果我们将其与线性筛一同使用，复杂度还能做到更优，我们可以用线性筛处理每个 $\lfloor\frac{n}{i}\rfloor\le m$ 的 $S(\lfloor\frac{n}{i}\rfloor)$ 的值，当 $m=n^{\frac{2}{3}}$ 时，杜教筛只需处理每个 $1\le i\le n^{\frac{1}{3}}$ 的 $S(\lfloor\frac{n}{i}\rfloor)$ 的值即可，此时线性筛的复杂度和杜教筛的复杂度达到平衡，杜教筛的复杂度计算过程如下：

$$\begin{aligned}O(\sqrt{n}\sum_{i=1}^{n^{\frac{1}{3}}}\sqrt{\frac{1}{i}})=O(\sqrt{n}\times\sqrt{n^{\frac{1}{3}}})=O(n^{\frac{2}{3}})\end{aligned}$$

于是整个算法的时间复杂度就是 $O(n^{\frac{2}{3}})$（当 $m$ 取其他值时可以自己算一下，此时杜教筛的复杂度与线性筛不一样，并且必有一复杂度大于 $O(n^{\frac{2}{3}})$）。

让我们来回到这道题，这道题要求的是 $\varphi$ 和 $\mu$ 的前缀和，而 $1*\mu=\epsilon,\varphi*1=\operatorname{id}$。

那么将 $f=\mu,g=1,h=\epsilon$ 带入我们推出的式子中便可得到
$$1(1)S(n)=\sum_{i=1}^n\epsilon(i)-\sum_{i=2}^n1(i)S(\lfloor\frac{n}{i}\rfloor)$$
那么显然我们就可以得出
$$S(n)=1-\sum_{i=2}^nS(\lfloor\frac{n}{i}\rfloor)$$
当 $f=\varphi,g=1,h=\operatorname{id}$ 时同理可得
$$S(n)=\frac{n\times(n+1)}{2}-\sum_{i=2}^nS(\lfloor\frac{n}{i}\rfloor)$$

### Code
```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
unordered_map<int,int> dmo,dphip;
int pr[2000001],mu[2000001],mo[2000001],phi[2000001],phip[2000001],top,fj;
bool pri[2000001];
inline void prime(int n)
{
    memset(pri,1,sizeof(pri));
    mu[1]=1,phi[1]=1,pri[1]=0;
    for(int i=2;i<=n;i++)
    {
        if(pri[i])
			pr[++top]=i,mu[i]=-1,phi[i]=i-1;
        for(int j=1;j<=top&&i*pr[j]<=n;j++)
        {
            pri[i*pr[j]]=0;
            if(i%pr[j]==0)
            {
            	phi[i*pr[j]]=phi[i]*pr[j];
				break;
            }
			mu[i*pr[j]]=-mu[i],phi[i*pr[j]]=phi[i]*(pr[j]-1);
        }
    }
}
inline int Smo(int n)
{
	if(n<=fj)
		return mo[n];
	if(dmo[n]!=0)
		return dmo[n];
	int s=1;
	for(int l=2,r;l<=n;l=r+1)
		r=n/(n/l),s-=(r-l+1)*Smo(n/l);
	dmo[n]=s;
	return dmo[n];
}
inline int Sphi(int n)
{
	if(n<=fj)
		return phip[n];
	if(dphip[n]!=0)
		return dphip[n];
	int s=n*(n+1)/2;
	for(int l=2,r;l<=n;l=r+1)
		r=n/(n/l),s-=(r-l+1)*Sphi(n/l);
	dphip[n]=s;
	return dphip[n];
}
signed main()
{
	ios::sync_with_stdio(false);
	prime(2000000);
	for(int i=1;i<=2000000;i++)
		mo[i]=mo[i-1]+mu[i],phip[i]=phip[i-1]+phi[i];
	int t;
	cin>>t;
	while(t--)
	{
		int n;
		cin>>n;
		fj=cbrt(n)*cbrt(n);
		cout<<Sphi(n)<<' '<<Smo(n)<<"\n";
	}
	return 0;
}
```
