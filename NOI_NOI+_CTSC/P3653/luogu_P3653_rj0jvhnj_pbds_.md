记录一下。

前置知识：[P1835 素数密度](https://www.luogu.com.cn/problem/P1835)（区间筛质数）、[LibreOJ #143. 质数判定](https://loj.ac/p/143)（Miller-Rabin 算法）。

以下记 $n=r$，$L=r-l+1$。

首先如果 $n$ 比较小，是 $10^{12}$ 量级，可以先筛出 $\sqrt{n}$ 之内的质数，然后用这些质数来对 $[l,r]$ 区间筛积性函数（和埃氏筛类似，只不过把筛的区间换成了 $[l,r]$），最后由于不超过 $10^{12}$ 的数最多只有一个超过 $10^6$ 的质因数，可以对每个数直接把这个质因数筛出来单独判断（因为不超过 $10^6$ 的质因数都能被筛掉）。时间复杂度为 $O(\sqrt{n}+L\log n)$，可以获得 $30$ 分。

然后这里 $n$ 是 $10^{18}$ 量级，直接筛到 $10^9$ 肯定 TLE。考虑不超过 $10^{18}$ 的每个数最多只有两个超过 $10^6$ 的质因数，对于每个数 $x$，先把不超过 $10^6$ 的质因数筛掉，设剩下一个 $k$，然后单独判断：

- $k=1$：很明显质因数都被筛掉了，此时 $\mu(x)$ 不变。
- $k=p$（$k$ 是质数）：此时 $\mu(x)$ 要乘上 $-1$。
- $k=p^2$（$k$ 是质数的平方）：此时 $\mu(x)$ 为 $0$，因为有平方因子。
- 其他情况：此时 $k=pq$（$k$ 是两个质数的乘积），$\mu(x)$ 要乘两个 $-1$，也就是不变。

判断 $k$ 是否是质数可以使用 Miller-Rabin 算法。由于两个 $10^{18}$ 的数相乘会爆 `long long`，因此需要使用快速乘或 `__int128`。

```cpp
#include<bits/stdc++.h>
using namespace std;
using ll=long long;
using lll=__int128;
const ll base[]={2,3,5,7,11,13,17,19,23,29,31,37};
const int N=1e6;
bool pri[1000005];
ll l,r,rem[1000005],f[1000005],ans;
ll ksm(ll b,ll k,ll p){
	ll ans=1;
	while(k){
		if(k&1)ans=(lll)ans*b%p;
		b=(lll)b*b%p;
		k>>=1;
	}
	return ans;
}
bool isprime(ll n){
    if(n<=N)return pri[n];
	if(n==2)return 1;
	if(n<2||n%2==0)return 0;
	ll w=n-1;
	while(w%2==0)w/=2;
	for(auto&i:base){
		if(i%n==0)continue;
		ll m=ksm(i,w,n);
		if(m==1||m==n-1)continue;
		while(w<n-1){
			w*=2;
			m=(lll)m*m%n;
			if(m==1)return 0;
            if(m==n-1)break;
		}
        if(m!=n-1)return 0;
	}
	return 1;
}
void init(){
    for(int i=2;i<=N;i++)pri[i]=1;
    for(int i=0;i<=r-l;i++)rem[i]=l+i,f[i]=1;
    for(int i=2;i<=N;i++){
        if(pri[i]){
            for(int j=2*i;j<=N;j+=i)pri[j]=0;
            for(ll j=(l+i-1)/i*i-l;j<=r-l;j+=i){
                if(!f[j])continue;
                if((j+l)/i%i==0)rem[j]=1,f[j]=0;
                else rem[j]/=i,f[j]=-f[j];
            }
        }
    }
    for(int i=0;i<=r-l;i++){
        if(isprime(rem[i]))f[i]=-f[i];
        ll s=sqrt(rem[i]);
        if(s>1&&s*s==rem[i])f[i]=0;
        ans+=f[i];
    }
}
int main(){
    cin>>l>>r;
    init();
    cout<<ans;
}
```
