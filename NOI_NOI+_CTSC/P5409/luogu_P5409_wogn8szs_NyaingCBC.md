## 思路分析

我们抛开那个常见的递推式，重新审视第一类斯特林数的实际组合算子：“轮换”。我们考虑所有非空的轮换（圆排列）构成的组合类，记作 $C$。我们知道，在有 $i$ 个有标号元素上，能形成的不同轮换数量为 $(i-1)!$。

于是，我们直接计算 $C$ 的 EGF 为 $\widehat{C}(x)=\sum_{i\ge1}(i-1)!\frac{x^i}{i!}=\sum_{i\ge1}\frac{x^i}{i}$。我们在此指出 $\widehat{C}(x)$ 的封闭形式为 $-\ln(1-x)$，这也正是多数的博客中那个令人迷惑的公式的来源。不过实际实现的时候，我们一般不写封闭形式，而是展开来。

题目中要求的其实是正好有 $m$ 个轮换的元素个数为各个指定值的取值。显然，我们考虑上面的计数对象的复合。显然，我们也可以考虑列出来转移方程：$dp_{i,a}\times dp_{j,b}\times\binom{i+j}{i}\to dp_{i+j,a+b}$。你一看，那就是正常的 EGF 的 SET 复合了，只需要再在最后除以一个 $m!$ 消除掉“轮换”之间的相对顺序就行了，根本不用额外的参数调整。

于是，我们直接得出了最终答案的 EGF：$\widehat{C}_m(x)=\frac{(-\ln(1-x))^m}{m!}$。

于是我们需要做的就只是一个简单的多项式快速幂就好了，时间复杂度是单 $\log$ 的。特别注意：最后得到的是答案的 EGF 而不是 OGF，所以不要忘记了除掉 $m!$ 之后再乘上 $i!$。

更要注意：$-\ln(1-x)$ 的常数项是 $0$ 而不是 $1$，所以不要直接就上多项式快速幂了，要先除掉一个 $x$，算完再乘上一个 $x^k$。

参考代码如下：

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
constexpr int mod=167772161;
int n,l,lim,k,jc[524288];
inline int qpow(int a,int b){
	int ret=1;
	for(;b;b>>=1,a=a*a%mod)
		(b&1)&&(ret=ret*a%mod);
	return ret;
}
inline void ntt(vector<int>&v,int lim,const vector<int>&cp){
	for(int i=0;i!=lim;++i)
		if(i<cp[i]) swap(v[i],v[cp[i]]);
	for(int i=1;i!=lim;i<<=1){
		int vt=qpow(3,(mod-1)/i/2);
		for(int j=0;j!=lim;j+=i<<1){
			int tv=1,t;
			for(int k=0;k!=i;++k)
				t=v[i+j+k]*tv%mod,
				v[i+j+k]=(v[k+j]-t+mod)%mod,
				v[k+j]=(v[k+j]+t)%mod,
				tv=tv*vt%mod;
		}
	}
}
inline void polyinv(const int* const a,vector<int>&b,int lim,int l){
	if(lim==1){
		b.resize(1);
		b[0]=qpow(a[0],mod-2);
		return;
	}
	polyinv(a,b,lim/2,l-1);
	vector<int>f(lim*2,0),cp(lim*2,0);
	memcpy(f.data(),a,sizeof(int)*lim);
	for(int i=1;i!=lim<<1;++i)
		cp[i]=(cp[i>>1]>>1)|((i&1)<<l);
	b.resize(lim*2,0);
	ntt(f,lim*2,cp); ntt(b,lim*2,cp);
	for(int i=0;i!=lim<<1;++i) b[i]=(2-f[i]*b[i]%mod+mod)*b[i]%mod;
	ntt(b,lim*2,cp); reverse(b.begin()+1,b.end()); int iv=qpow(lim*2,mod-2);
	for(int i=0;i!=lim;++i) b[i]=b[i]*iv%mod;
	memset(b.data()+lim,0,sizeof(int)*lim);
}
inline void polyln(const int* const a,vector<int>&b,int lim,int l,int n){
	polyinv(a,b,lim,l); lim<<=1;
	vector<int>cp(lim,0),f(lim,0);
	for(int i=1;i!=lim;++i)
		cp[i]=(cp[i>>1]>>1)|((i&1)<<l);
	for(int i=1;i!=lim;++i) f[i-1]=a[i]*i%mod;
	memset(f.data()+n,0,sizeof(int)*(lim-n));
	memset(b.data()+n,0,sizeof(int)*(lim-n));
	ntt(f,lim,cp); ntt(b,lim,cp);
	for(int i=0;i!=lim;++i) b[i]=b[i]*f[i]%mod;
	ntt(b,lim,cp); reverse(b.begin()+1,b.end()); int iv=qpow(lim,mod-2);
	for(int i=lim-1;i>=1;--i) b[i]=b[i-1]*iv%mod*qpow(i,mod-2)%mod;
	b[0]=0; b.resize(n);
}
inline void polyexp(const int* const a,vector<int>&b,int lim,int l){
	if(lim==1){
		b.resize(1);
		b[0]=1; return;
	}
	polyexp(a,b,lim/2,l-1);
	vector<int>lnb; b.resize(lim*2,0);
	polyln(b.data(),lnb,lim,l,lim); lnb.resize(lim*2,0);
	for(int i=0;i!=lim;++i) lnb[i]=(a[i]-lnb[i]+mod)%mod;
	vector<int>cp(lim*2,0); lnb[0]++;
	for(int i=1;i!=lim<<1;++i)
		cp[i]=(cp[i>>1]>>1)|((i&1)<<l);
	ntt(b,lim*2,cp); ntt(lnb,lim*2,cp);
	for(int i=0;i!=lim<<1;++i) b[i]=b[i]*lnb[i]%mod;
	ntt(b,lim*2,cp); reverse(b.begin()+1,b.end()); int iv=qpow(lim*2,mod-2);
	for(int i=0;i!=lim;++i) b[i]=b[i]*iv%mod;
	b.resize(lim);
}
signed main(){
	ios::sync_with_stdio(0); cin>>n>>k; lim=1;
	while(lim<n+1) lim<<=1,l++;
	vector<int>a(lim*2,0),b; n++;
	for(int i=0;i!=n;++i) a[i]=qpow(i+1,mod-2);
	polyln(a.data(),b,lim,l,n);
	a=vector<int>(lim*2,0);
	for(int i=0;i!=n;++i) a[i]=b[i]*k%mod;
	b.clear();
	polyexp(a.data(),b,lim,l);
	b.resize(n); jc[0]=1;
	for(int i=n-1;i>=k;i--)b[i]=b[i-k];
	for(int i=0;i!=k;++i) b[i]=0;
	for(int i=1;i<=n;++i) jc[i]=jc[i-1]*i%mod;
	for(int i=0,tv=qpow(jc[k],mod-2);i!=n;++i)
		cout<<b[i]*jc[i]%mod*tv%mod<<" ";
	cout<<endl;
}
//私は猫です!
//Written by cbc on nyarch linux.
```
