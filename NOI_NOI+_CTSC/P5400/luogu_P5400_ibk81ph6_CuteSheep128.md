看到恰好我们自然而然就想到了容斥。

我们设 $G(k)$ 为答案，即**恰好**为 $k$ 个极大数的方案。

设 $F(k)$ 为**钦定 $k$ 个，其余乱放**的方案。

那么根据幼儿园学的反演知识我们得到：

$$F(k)=\sum_{i=k}^{\min(n,m,l)} \binom ik G(i) $$ 

$$G(k)=\sum_{i=k}^{\min(n,m,l)} (-1)^{i-k}\binom ik F(i)$$

那么求 $F(i)$。

首先我们确定是那些位置，有个显然的结论是他们不能在同一维上坐标相等，不然这面就有两个最大值。

那么第一个极大数就有 $nml$ 种方案，同理第二个就有 $(n-1)(m-1)(l-1)$ 种方案。

相互无序所以一共是 $\dfrac{n^{\underline{k}}m^{\underline{k}}l^{\underline{k}}}{k!}$。

好的那么所有极大数加上他制约的数共有多少个呢？

自由的只有 $(n-k)(m-k)(l-k)$，这段随便选应为 $((n-k)(m-k)(l-k))!$。

为表示方便记 $N=nml,g_i=(n-i)(m-i)(l-i)$。

其余的就有 $G_i=T-g_i$ 个。

先选出这么多个数 $\binom N {G_i}$。

我们如何选呢？

不妨填的数从小到大考虑，因为这样几个面的交集我们不需要考虑，因为先填的一定比后填的小，所以不用考虑交集。

最大值需要考虑的范围是 $g_k-g_{k-1}$，除去了比他还小的极大数的交集，这段之后考虑。

有了个最大值是固定的所以答案为 $A^{g_k-g_{k-1}}_{G_k-1}=\frac{(G_k-1)!}{G_3}!$

依次计算得到乘一起，还可以相互交换，得到答案：

$$k!\binom N{G_k}\prod_{i=1}^k\frac{(G_i-1)!}{G_{i-1}}$$

总结一下，方案数为：

$$\dfrac{n^{\underline{k}}m^{\underline{k}}l^{\underline{k}}}{k!}(g_k)!k!\binom N{G_k}\prod_{i=1}^k\frac{(G_i-1)!}{G_{i-1}}$$

化简得：

$$\prod_{i=0}^{k-1}g_i\frac{N!}{G_k!}\prod_{i=1}^k\frac{(G_i-1)!}{G_{i-1}}$$

把 $G_k!$ 乘到后面去修改乘积顺序得到：

$$N!\prod_{i=0}^{k-1}g_i!\prod_{i=1}^k{G_{i}}$$

由于算的的是概率那个 $N!$ 不要了。

$$\prod_{i=0}^{k-1}g_i!\prod_{i=1}^k{G_{i}^{-1}}$$

好的是个前缀，算出所有 $F$，然后反演求 $G$ 即可。

代码如下：


```cpp
#include<bits/stdc++.h>
using namespace std;
const long long mod=998244353,N=5e6;
long long ifac[5000005],fac[5000005];
long long fpow(long long a,long long b){
	long long ans=1;
	while(b){
		if(b&1)ans=ans*a%mod;
		a=a*a%mod;
		b>>=1;
	}
	return ans;
}
int main(){
	fac[0]=ifac[0]=1;
	for(int i=1;i<=N;i++){
		fac[i]=fac[i-1]*i%mod;
		ifac[i]=fpow(fac[i],mod-2)%mod;
	}
	int t;
	cin>>t;
	while(t--){
		long long n,m,l,k,T;
		cin>>n>>m>>l>>k;
		T=min(n,min(m,l));
		if(k>T){
			cout<<0<<"\n";
			continue;
		}
		long long ans=0,sum=1;
		for(int i=1;i<=k-1;i++){
			sum=sum*((n-i+1)*(m-i+1)%mod*(l-i+1)%mod)%mod*fpow((n*m%mod*l%mod-(n-i)*(m-i)%mod*(l-i)%mod+mod)%mod,mod-2)%mod;
		}
		for(int i=k;i<=T;i++){
			sum=sum*((n-i+1)*(m-i+1)%mod*(l-i+1)%mod)%mod*fpow((n*m%mod*l%mod-(n-i)*(m-i)%mod*(l-i)%mod+mod)%mod,mod-2)%mod;
			ans=(ans+sum*(fac[i]*ifac[k]%mod*ifac[i-k]%mod)%mod*(((i-k)%2==1)? -1:1)%mod)%mod;
//			cout<<((n-i-1)*(m-i-1)%mod*(l-i-1)%mod)<<"\n";
			ans=(ans%mod+mod)%mod;
//			cout<<sum<<"\n";
		}
		cout<<ans<<"\n";
	}
} 
```
