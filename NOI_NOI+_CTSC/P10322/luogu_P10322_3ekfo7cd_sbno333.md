这个题难度比较高，赛时没调出来。

由于数据很大，一定要开 `__int128`。

当然，全开 `__int128` 有可能 RE，因此我们开的时候要慎重。

我们先考虑一个简单的问题。

给定 $a,b$，求出最小正整数 $k$，使得 $b|a^k$。

此时我们可以质因数分解 $a,b$，计算每个质因数次数的比，取最大值向上取整即可。

于是质因数分解 $b$ 变成了必要的一步。

显然如果 $d|i^k$，则一定有 $d|i^{k+x}$，$x$ 为任意自然数。

我们可以假设所有 $v(i)=0$，算出答案。

然后枚举 $v(i)$。

每次枚举到 $e$ 时，我们假设所有 $v(i)\le e$ 的 $v(i)$ 为 $e$，由于 $d|i^{k+x}$，因此枚举到后面的情况一定被前面的包含。

那么枚举时计算贡献要先减去这些数原来的贡献，即上次枚举得到的贡献，然后加上当前的贡献。

我们枚举到 $v(o)$ 时，满足条件的数计算是好维护的，即设 $d=\prod\limits_{i=1}^{inn}a_i^{p_i}$，其中 $a_i$ 均为质数，$p_i$ 为正整数。

即所有正整数 $l$，使得 $\prod\limits_{i=1}^{inn}a_i^{\lceil\cfrac{p_i}{v(o)}\rceil}|l$，$l\le n$。

下文为了方便，记 $s=\prod\limits_{i=1}^{inn}a_i^{\lceil\cfrac{p_i}{v(o)}\rceil}|l$。

即设正整数 $y$ 满足 $y\le\cfrac{n}{s}$，所有 $s\times y$ 都满足条件。

此时贡献为 $\sum\limits_{i=1}^{\lfloor\cfrac{n}{s}\rfloor}(is)^{v(i)+1}$。

简单推出原式为 $s^{v(i)+1}\times\sum\limits_{i=1}^{\lfloor\cfrac{n}{s}\rfloor}i^{v(i)+1}$。

对于 $\sum\limits_{i=1}^{\lfloor\cfrac{n}{s}\rfloor}i^{v(i)+1}$，这一看就是个板子，可以通过 bdfs 得出，具体可以看[这里](https://www.luogu.com.cn/problem/CF622F)。

于是代码出炉啦！
```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
const __int128 mod=998244353;
__int128 a[109],p[109],pp[109];
__int128 inn;
__int128 ksm(__int128 a,__int128 b){
	int ans=1;
	while(b){
		if(b&1) ans=ans*a%mod;
		b>>=1,a=a*a%mod;
	}
	return ans;
}
__int128 _sum(int n,int k){//计算 1^k+2^k+3^k...+n^k
	if(n==0){
		return 0;
	}
	int pri[109]={},mi[109]={},cnt=0;
	bool P[109]={};
	int f[109]={},g[109]={};
	__int128 fac[109]={},inv[109]={},ans=0;
	mi[1]=1;
	for(__int128 i=2;i<=k+2;++i){
		if(!P[i]) mi[i]=ksm(i,k),pri[++cnt]=i;
		for(__int128 j=1;j<=cnt&&i*pri[j]<=k+2;++j){
			P[i*pri[j]]=1;
			mi[i*pri[j]]=mi[i]*mi[pri[j]]%mod;
			if(i%pri[j]==0) break;
		}
	}
	for(__int128 i=1;i<=k+2;++i) mi[i]=(mi[i]+mi[i-1]>mod?mi[i]+mi[i-1]-mod:mi[i]+mi[i-1]);
	f[0]=g[0]=1;
	if(n<=k+2) return mi[n]; 
	f[0]=g[k+3]=fac[0]=inv[0]=1;
	for(__int128 i=1;i<=k+2;++i) f[i]=f[i-1]*(n-i)%mod;
	for(__int128 i=k+2;i>=1;--i) g[i]=g[i+1]*(n-i)%mod;
	for(__int128 i=1;i<=k+2;++i) fac[i]=fac[i-1]*i%mod;
	inv[k+2]=ksm(fac[k+2],mod-2);
	for(__int128 i=k+1;i>=1;--i) inv[i]=inv[i+1]*(i+1)%mod;
	for(__int128 i=1;i<=k+2;++i){
		__int128 a=f[i-1]*g[i+1]%mod;
		__int128 b=inv[i-1]*((k-i)&1?(mod-inv[k+2-i]):inv[k+2-i])%mod;
		ans=(ans+mi[i]*a%mod*b%mod)%mod;
	}
	return ans;
}
void _main(){
	long long a1,a2;
	cin>>a1>>a2;
	__int128 n,d;
	n=a1,d=a2;
	if(d==1){//d=1 并不寻常，因此特判
	    cout<<(long long)_sum(n,2)<<endl;
	    return;
	}
	while(inn>0){//多测清空
		a[inn]=p[inn]=0;
		inn--;
	}
	__int128 ma;
	ma=0;
	for(__int128 i=2;i*i<=d;i++){//质因数分解
		if(d%i==0){
			a[++inn]=i;
			while(d%i==0){
				d/=i;
				p[inn]++;
			}
			if(p[inn]>ma)//计算最大值方便循环，因为 v(i) 最大显然为 ma
			ma=p[inn];
		}
		
	}
	if(d>1){
		a[++inn]=d;
		p[inn]=1;
		if(p[inn]>ma)
			ma=p[inn];
	}
	__int128 ans;
	ans=0;
	ans=(n+1)%mod*n%mod*ksm(2,mod-2)%mod;//v(i) 均为 0 时的答案
	__int128 z=0;
	//cout<<(long long)mi<<endl;
	for(__int128 i=ma;i>=1;i--){//枚举 v(i)
		__int128 an,a1;
		an=1;
		for(__int128 j=1;j<=inn;j++){//计算 an=s
			pp[j]=(p[j]+i-1)/i;
			an*=ksm(a[j],pp[j]);
		}
		a1=n/an;
		ans+=_sum(a1,i+1)%mod*ksm(an,i+1)%mod;//计算当前的贡献
		ans+=100*mod;
		ans-=_sum(a1,z+1)%mod*ksm(an,z+1)%mod;//去除之前的多余贡献
		ans%=mod;
		z=i;
	}
	ans%=mod;
	cout<<(long long)ans<<endl;
}
signed main(){
	long long t;
	cin>>t;
	while(t--){
		_main();
	} 
	return 0;
}
```
