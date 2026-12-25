感觉有点恶心……

我们可以先解决这个问题：到底有多少可能的珠子？也就是说，我们需要化简：$m=\sum_{i=1}^{a}\sum_{j=i}^{a}\sum_{k=j}^{a}[\gcd(i,j,k)=1]$。

发现可以容斥，果断用莫比乌斯反演，化简成：$m=\sum_{d=1}^{a}\mu(d)\sum_{i=1}^{\lfloor\frac{a}{d}\rfloor}\sum_{j=i}^{\lfloor\frac{a}{d}\rfloor}\sum_{k=j}^{\lfloor\frac{a}{d}\rfloor}1$。本质相当于在 $\lfloor\frac{a}{d}\rfloor$ 个数中选三个，可以重复。答案为 $\binom{\lfloor\frac{a}{d}\rfloor+2}{3}$，考虑其组合意义：选三个互不相同的数，然后把第二个数减一，第三个数减二，就是上述要求的东西。

因此，$m=\sum_{d=1}^{a}\mu(d)\binom{\lfloor\frac{a}{d}\rfloor+2}{3}$，这个直接求是 $O(a)$ 的。

然后考虑如何算方案，置换环我们可以直接联想到群论计数。关系比较复杂，所以不能直接用 Pólya 定理，因此我们用 Burnside 定理。

根据式子，不难得出答案就是 $\frac{1}{n}\sum_{i=1}^{n}f(\gcd(i,n))$。解释一下原因：我们让 $x$ 向 $x+i$ 连边（循环数组，因此 $x+i$ 大于 $n$ 自己知道）， 这样会连成若干环，不难得出环的个数是 $\gcd(i,n)$，并且每个环涂的颜色也需要是一样的。

$f(n)$ 表示什么？我们想一想限制条件：相邻两个珠子不相同。不难得出 $f(n,m)$ 表示环上染色，有 $m$ 种颜色，并且让首尾不同的方案数。我们能得出递推式 $f(n)=m\times(m-1)^{n-2}\times(m-1)-f(n-1)$。然后经过一些繁琐的化简我们能得到：$f(n)=(m-1)\times(-1)^n+(m-1)^n$，具体你可以看这篇[博客](https://zhuanlan.zhihu.com/p/507310484)，讲得肯定比我好。

但是你发现这是 $O(n)$ 的，怎么优化呢？考虑枚举 $n$ 的因数 $d$，那么我们就是算 $\sum_{i=1}^{n}[\gcd(n,i)=d]=\sum_{i=1}^{\frac{n}{d}}[\gcd(\frac{n}{d},i)=1]=\varphi(\frac{n}{d})$。

这样总体复杂度为 $O(a+\sqrt n+\operatorname{d}(n)\log m)$，其中 $\operatorname{d}(n)$ 表示 $n$ 的因数个数。

或许有人会问，你的欧拉函数复杂度呢？因为我们枚举的因数，它的质因数出现集合就是 $n$ 的质因数集合的子集。因此，我们可以先对 $n$ 分解质因数，直接求 $\varphi(d)$ 即可，一次求 $\varphi(d)$ 的复杂度变成 $d$ 的质数个数级别。

但是你发现交上去是 WA，为什么呢？原来 $n$ 可以是 $10^9+7$ 的倍数，这样就没有 $n$ 的逆元了。怎么办呢？我们考虑把模数变成 $(10^9+7)^2$，然后算完之后，如果 $n$ 是 $10^9+7$ 的倍数，就将答案和 $n$ 除以 $10^9+7$，最后直接算 $n$ 在模 $10^9+7$ 的逆元即可。

然后你可能又超时了，为什么呢？问题还是在于预处理 $m$ 太慢了，我们发现可以除法分块，于是最终复杂度就是 $O(\sqrt a+\sqrt n+\operatorname{d}(n)\log m)$，跑的很快。

惨不忍睹的代码，将就看看吧：

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
typedef __int128 LL;
const int N=10000010;
const int mods=1e9+7;
const int mod=mods*mods;
const int inv6=833333345000000041ll;
signed mu[N],vis[N],ss[N],m;
signed smu[N];
void prework(int n=N-10){
	mu[1]=1;
	vis[1]=1;
	for(int i=2;i<=n;i++){
		if(!vis[i]){
			ss[++m]=i;
			mu[i]=-1;
		}
		for(int j=1;i*ss[j]<=n&&j<=m;j++){
			vis[i*ss[j]]=1;
			if(i%ss[j]==0){
				mu[i*ss[j]]=0;
				break;
			}
			mu[i*ss[j]]=-mu[i];
		}
	}
	for(int i=1;i<=n;i++)smu[i]=smu[i-1]+mu[i];
	return;
}
int n,a;
vector<int>p;
inline void init(int n){
	p.clear();
	for(int i=2;i*i<=n;i++)
		if(n%i==0){
			p.push_back(i);
			while(n%i==0)n/=i;
		}
	if(n>1)p.push_back(n);
	return;
}
inline int C3(int n){
	return (LL)n*(n-1)%mod*(n-2)%mod*inv6%mod;
}
inline int ksm(int a,int b){
	int z=1;
	while(b){
		if(b&1)z=(LL)z*a%mod;
		a=(LL)a*a%mod;
		b>>=1;
	}
	return (z+mod)%mod;
}
inline int inv(int n){return ksm(n,mod-2);}
inline int f(int n,int m){
	if(n==1)return 0;
	return ((LL)(m-1)*ksm(-1,n)+ksm(m-1,n))%mod;
}
inline int phi(int n){
	int res=n;
	for(auto pr:p){
        if(pr>n)break;
        if(n%pr==0)res=res/pr*(pr-1);
    }
	return res;
}
void solve(){
	cin>>n>>a;
	init(n);
	int m=0;
	for(int l=1,r=1;l<=a;l=r+1){
		r=a/(a/l);
		m+=(LL)(smu[r]-smu[l-1])*C3(a/l+2)%mod;
		m=(m+mod)%mod;
	}
	// for(int i=1;i<=a;i++)m=(m+(LL)mu[i]*C3(a/i+2)+mod)%mod;
	int ans=0;
	for(int d=1;d*d<=n;d++){
		if(n%d)continue;
		ans=(ans+(LL)phi(n/d)*f(d,m)%mod)%mod;
		if(d*d!=n)ans=(ans+(LL)phi(d)*f(n/d,m)%mod)%mod;
	}
	if(n%mods==0){
		assert(ans%mods==0);
		ans/=mods;
		n/=mods;
	}
	cout<<(long long)((LL)ans%mods*inv(n)%mods)<<"\n";
	return;
}
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0);
	cout.tie(0);
	prework();
	int T=1;
	cin>>T;
	while(T--)solve();
	return 0;
}
```
