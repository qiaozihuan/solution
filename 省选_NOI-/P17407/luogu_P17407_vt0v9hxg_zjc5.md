我们令 $j=n$，此时无论 $i$ 取何值，$a_i+a_n$ 都必然大于序列的最大值 $a_n$。

因此 $i+j\notin(n,2n]$，等价于 $a_i\notin(n,2n]$。

那么可以将序列 $a$ 分为两部分，$a_{1\sim d}$ 是小于等于 $n$ 的，$a_{d+1\sim n}$ 是大于 $2n$ 的。

$d\le\lfloor n/2\rfloor$ 时，因为 $i\le \lfloor n/2\rfloor$ 时 $a_i\notin(i,n]$，所以 $a_d\le d$。

$d\ge\lfloor n/2\rfloor+1$ 时，令 $j=d$，$i\le d$，$a_d<a_d+a_i\le2n$，所以 $a_i\notin(d,2d]$。因为 $2d\ge n$，所以 $a_d\le d$。

两种情况都有 $a_d\le d$，同时 $a$ 严格递增，那么可以得到 $\forall i\le d,a_i=i$。

$a_{d+1\sim n}$ 的取值可以是 $(2n,m]$ 间的任意数，方案数为 ${m-2n\choose n-d}$。

因此一组 $n,m$ 的答案为 $\sum\limits_{i=0}^{n}{m-2n\choose i}$，问题转化为求 $S(p)=\sum\limits_{i=0}^{n}{p\choose i}$。

因为 ${p\choose i}={p-1\choose i}+{p-1\choose i-1}$，所以 $S(p)=2S(p-1)-{p-1\choose n}$。

注意：因为 $d$ 可以等于 $n$，所以对于 $m\in[n,2n)$，答案为 $1$。

预处理组合数和 $S(p)$ 的递推时间复杂度均为 $O(r)$。

```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
const int mod=998244353;
const int Mod=1000000007;
const int N=40000010;
int ksm(int a,int b=mod-2){
	int tmp=1;
	while(b){
		if(b&1) tmp=1ll*tmp*a%mod;
		a=1ll*a*a%mod;
		b>>=1;
	}
	return tmp;
}
int fc[N],inv[N];
int C(int n,int m){
	return 1ll*fc[n]*inv[m]%mod*inv[n-m]%mod;
}
void initc(){
	fc[0]=1;
	for(int i=1;i<N;i++)
		fc[i]=1ll*fc[i-1]*i%mod;
	inv[N-1]=ksm(fc[N-1]);
	for(int i=N-2;i>=0;i--)
		inv[i]=1ll*inv[i+1]*(i+1)%mod;
}
ll n;
int l,r;
int ans,prt;
signed main(){
	initc();
	cin>>n>>l>>r;
	if(n>r){
		puts("0");
		return 0;
	}
	for(int i=n;i<=r;i++){
		if(i<=n*2) ans=1;
		else {
			ans=ans*2%mod;
			if(i-2*n>n) ans=(ans-C(i-2*n-1,n)+mod)%mod;
		}
		if(l<=i) {
			prt^=1ll*ans*i%Mod;
		}
	}
	cout<<prt;
	return 0;
}
```
