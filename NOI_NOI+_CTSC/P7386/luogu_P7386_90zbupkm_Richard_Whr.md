就纯推柿子呗。

首先我们知道一个结论：Trie 的大小是：
$$\sum\limits_{S \not= \emptyset}(-1)^{|S|-1} \operatorname{Lcp}(S)$$

其中这个 $\operatorname{Lcp}(S)$ 就是 $S$ 集合中的所有串的 $\operatorname{Lcp}$。

拆了这个式子，统计每种最长公共前缀的长度的容斥系数：

$$\sum\limits_{k=1}^{n}k \sum\limits_{\operatorname{Lcp}(s)=k}(-1)^{|S|-1}$$

由于是最长公共前缀，那就只有两种可能。一种就是一直到底是个完整的串，另一种就是在下一步必须分叉。

这个两个 $1$ 不能相邻的处理方法是给每个 $1$ 前面绑定一个 $0$，相当于有 $n$ 个 $01$ 和 $m-n$ 个 $0$ 在做任意归并。

而最后是 $1$ 的限制相当于直接拿掉了一个 $01$。

在此基础上考虑上面两种东西的容斥系数。

第一种是容易的，所有整串的 $|S|$ 都为 $1$，方案数就是 $\binom{m-1}{n-1}$。

第二种情况考虑什么时候会分叉，由于前面是一样的，因此剩余的两个东西数量都是一样的，两种分叉情况形如 $0,01$ 和 $01,0$ 以及 $01$ 和 $0,0$。

发现第一种情况更好凑，需要的物品数量更少，然后这会使 $\operatorname{Lcp}$ 的长度 $+1$。

算一下此时的容斥系数，所有集合的情况都形如在左分叉选一个非空集合 $S_1$，右分叉选一个非空集合 $S_2$，然后拼起来：

$$\sum\limits_{S_1 \not= \emptyset}\sum\limits_{S_2 \not= \emptyset}(-1)^{|S_1|+|S_2|-1}$$

$$\sum\limits_{S_1 \not= \emptyset}(-1)^{|S_1|}\sum\limits_{S_2 \not= \emptyset}(-1)^{|S_2|-1}$$

我们知道 

$$\sum\limits_{S \not= \emptyset}(-1)^{|S|-1}=1-[|S|=0]$$

$$\sum\limits_{S \not= \emptyset}(-1)^{|S|}=[|S|=0]-1$$

那上面这个容斥系数直接就是 $-1$。

接下来算方案数。

前面完全相同的部分直接枚举两种物品分别用了几个，由于最后钦定要放一个 $01$，分叉要求两个都得留一个，可以依此得出上界：

$$\sum\limits_{i=0}^{m-n-1}\sum\limits_{j=0}^{n-2}\binom{i+j}{i} \times (i+j \times 2+1)$$

令 $m=m-n-1,n=n-2$，拆成三部分：

第一部分：

$$\sum\limits_{i=0}^{m}\sum\limits_{j=0}^{n}\binom{i+j}{i}$$

这个是两次上指标前缀和（组合数列求和），算出来是：

$\binom{m+n+2}{n+1}-1$。

第二部分：

$$\sum\limits_{i=0}^{m}\sum\limits_{j=0}^{n}\binom{i+j}{j} \times i$$

把 $i$ 先提出来，然后后面就是一个上指标前缀和：

$$\sum\limits_{i=0}^{m}\binom{i+n+1}{n} \times i$$

注意到分子是常量，用一步吸收恒等式把分子换出来：

$$\sum\limits_{i=0}^{m}\binom{i+n+1}{n} \times \frac{(i+n+2)}{n+1} \times (n+1)-\sum\limits_{i=0}^{m}\binom{i+n+1}{n} \times (n+2)$$

右边那个不说了，左边这个吸收进去就是 $(n+1)\sum\limits_{i=0}^{m}\binom{i+n+2}{n+1}$，一样的处理手段。

第三部分：

$$\sum\limits_{i=0}^{m}\sum\limits_{j=0}^{n}\binom{i+j}{j} \times j$$

和第二部分对称，把 $n,m$ 互换就行了。

所有求和号都没了，最后的式子挺繁琐的，自己算一下吧。

最终要算三个组合数。

如果想继续化简就拿吸收恒等式乱搞一搞？

注意一下取模，不要爆。

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int N=2e7+10,mod=18888913;
int fac[N],ifac[N];

int qmi(int a,int k)
{
	int res=1;
	while(k)
	{
		if(k&1) res=res*a%mod;
		k>>=1;
		a=a*a%mod;
	}
	return res;
}

int C(int n,int m)
{
	if(n<m || n<0 || m<0) return 0;
	if(n<mod && m<mod) return fac[n]*ifac[m]%mod*ifac[n-m]%mod;
	return C(n/mod,m/mod)*C(n%mod,m%mod)%mod;
}
int T,n,m;

void init(int n)
{
	fac[0]=1;
	for(int i=1;i<=n;i++) fac[i]=fac[i-1]*i%mod;
	ifac[n]=qmi(fac[n],mod-2);
	for(int i=n-1;i>=0;i--) ifac[i]=ifac[i+1]*(i+1)%mod;
}

signed main()
{
	ios::sync_with_stdio(false),cin.tie(0),cout.tie(0);
	
	init(mod-1);

	cin>>T;
	int sum=0; 
	while(T--)
	{
		int n,m;
		cin>>n>>m;
		int ans=(m%mod+n%mod)%mod*C(m-1,n-1)%mod;
		m=m-n-1,n=n-2;
		if(m>=0 && n>=0)
		{
			int a=C(n+m+2,n+1),b=C(n+m+3,n+1),c=C(n+m+3,n+2);
			int _m=(m+1)%mod,_n=(n+1)%mod;
			int res=(a-1)+2*(_m*b%mod-(_m+1)*a%mod+1)%mod+_n*c%mod-(_n+1)*a%mod+1;
			res=(res%mod+mod)%mod;
			ans=((ans-res)%mod+mod)%mod;	
		} 
		sum=sum^ans;
	}
	
	cout<<sum<<"\n";

	return 0;
}
```
