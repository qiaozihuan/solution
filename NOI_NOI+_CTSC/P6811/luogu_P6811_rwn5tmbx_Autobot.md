好妙的 trick。

首先考虑 $q=1$ 的情况。很容易得出一个 dp 状态：$dp_i$ 表示考虑前 $i$ 个数的答案。

进行转移，分两种情况：  
1. 第 $i$ 个数删除，则 $dp_i=dp_i+dp_{i-1}$。
2. 第 $i$ 个数加入子序列。设 $p$ 表示离 $i$ 最近的值等于 $a_i$ 的下标，由题可知 $p=i-m$。那么首先 $dp_i$ 要加上 $dp_{i-1}$，然后再减去重复的 $dp_{p-1}$。即 $dp_i=dp_{i-1}-dp_{i-m-1}$。

合起来得到 $dp_i=2 \times dp_{i-1}-dp_{i-m-1}$，最后答案为 $dp_n$。

考虑正解怎么做。乍一看好像没有什么可以优化的。但我们可以从转移的过程入手。  

设当前下标为 $i$，对答案的贡献为 $v$，则它的下一步转移有可能是转移到 $i+1$，$v$ 乘以 $2$（我们称为第一种转移），也有可能是转移到 $i+m+1$，$v$ 乘以 $-1$（称为第二种转移），直到 $i=n$ 时停止转移，加上 $v$ 的贡献。

这样的方案数是指数级别的。但我们发现我们在意的只是两种转移的数量，因为在两种转移的数量相同时，最后的 $v$ 都是相等的，即对答案的贡献都是相等的。

所以我们只需枚举第二种转移的数量，设为 $x$。则第一种转移的数量为 $n-(m+1)\times x$，最后的 $v$ 为 $2^{n-(m+1)\times x}\times (-1)^{x}$。而第二种转移的数量为 $x$ 的方案的数量为 $C_{x+n-(m+1)\times x}^{x}$，所以答案为 $\sum_{x=0}^{n/(m+1)}(2^{n-(m+1)\times x}\times (-1)^{x}\times C_{x+n-(m+1)\times x}^{x})$。

预处理 $m=1,2,......,n$ 时的答案，进行回答即可，时间复杂度 $O(\sum_{i=1}^{n}{\frac{n}{i+1}})$。

```cpp
#include<bits/stdc++.h>
using namespace std;
const long long mod=1e9+7;
long long n,q,fac[1000010],inv[1000010];
long long pw[1000010],ans[1000010];
long long qsm(long long x,long long y){
	if(y==0)return 1;
	long long res=x%mod,sum=1;
	while(y>0){
		if(y%2==1)sum*=res,sum%=mod;
		res=res*res,res%=mod;
		y/=2;
	}
	return sum;
}
long long C(long long x,long long y){
	if(x<y)return 0;
	if(x==y||y==0)return 1;
	return ((fac[x]*inv[x-y])%mod*inv[y])%mod;
}
int main(){
	scanf("%lld%lld",&n,&q);
	pw[0]=1,fac[0]=1,inv[0]=1;
	for(int i=1;i<=n;i++){
		pw[i]=(pw[i-1]*2)%mod;
		fac[i]=(i*fac[i-1])%mod;
		inv[i]=qsm(fac[i],mod-2);
	}
	for(int i=1;i<=n;i++){
		long long cnt=0;
		for(int x=0;x<=n/(i+1);x++){
			cnt+=((pw[n-(i+1)*x]*qsm(-1,x%2)+mod)%mod*C(x+n-(i+1)*x,x))%mod;
			cnt%=mod;
		}
		ans[i]=cnt;
	}
	while(q--){
		long long x;
		scanf("%lld",&x);
		printf("%lld\n",ans[x]);
	}
	return 0;
}
```
