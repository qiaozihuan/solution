[![](https://img.shields.io/badge/Luogu-P2155-blue?style=for-the-badge&logo=luogu)](https://www.luogu.com.cn/problem/P2155)

## Solution

首先，根据 $\gcd$ 的相关性质，有个结论：$[1,x\times y]$ 中与 $x$ 互质的数的个数为 $y\times \varphi(x)$，这里不过多赘述。

然后答案就出来了：
$$
\frac{n!}{m!}\times \varphi(m!)
$$
化简得
$$
\frac{n!}{m!}\times m!\times\prod_{p\le m\land p\in\text{prime}}\frac{p-1}p\\
=n!\times\prod_{p\le m\land p\in\text{prime}}\frac{p-1}p
$$
然后做个预处理就结束了?

注意：模数 $R$ 可能很小！  

当 $n\ge R\land m!<R$ 或 $n\ge2\times R$ 时，答案为 $0$，需要特判。原因就是当 $m!\ge R$ 时只会为分母提供一个 $R$，这两种情况下 $R$ 消不干净。

此外还有一个 Corner Case：由于判完答案为 $0$，所以剩下的 $R$ 一定都能消掉。在预处理阶乘的时候把 $R$ 全部剔除，包括预处理 $\prod$ 的时候，遇到 $p=R$，不用再除去 $p$ 了，只乘上 $p-1$ 就够了。

:::success[code]
```cpp line-numbers
#include <bits/stdc++.h>
using namespace std;
#define int long long
int T,mod,n,m,jc[10000005],qzj[10000005];
bool is_prime[10000005];
vector<int> prime;
int qpow(int a,int b){
	int res=1;
	while(b){
		if(b&1) res=res*a%mod;
		a=a*a%mod;
		b>>=1;
	}
	return res;
}
signed main(){
	cin>>T>>mod;
	jc[0]=1;
	for(int i = 1;i<=10000000;i++){
		if(i%mod) jc[i]=jc[i-1]*i%mod;
		else{
			int t=i;
			while(t%mod==0) t/=mod;
			jc[i]=jc[i-1]*t%mod;
		}
		if(i==1) continue;
		if(!is_prime[i]) prime.push_back(i);
		for(auto p:prime){
			if(i*p>1e7) break;
			is_prime[p*i]=1;
			if(i%p==0) break;
		}
	}
	qzj[1]=1;
	for(int i = 2;i<=10000000;i++){
		if(!is_prime[i]&&i!=mod) qzj[i]=qzj[i-1]*(i-1)%mod*qpow(i,mod-2)%mod;
		else if(i==mod) qzj[i]=qzj[i-1]*(i-1);
		else qzj[i]=qzj[i-1];
	}
	while(T--){
		cin>>n>>m;
		if((n>=mod&&m<mod)||n>=2*mod) cout<<"0\n";
		else cout<<jc[n]*qzj[m]%mod<<'\n';
	}
	return 0;
}
