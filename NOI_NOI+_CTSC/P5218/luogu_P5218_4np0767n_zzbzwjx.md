前置知识：[裴蜀定理](https://oi-wiki.org/math/number-theory/bezouts/)、[杜教筛](https://oi-wiki.org/math/number-theory/du/)、[莫比乌斯反演](https://oi-wiki.org/math/number-theory/mobius/)。

## 题意
[~~自己看题~~](https://www.luogu.com.cn/problem/P5218)

## 分析
由于斐蜀定理可以用于任意正整数个数的正整数间，所以我们只需要统计有多少种选数的方案使得选出的数的最大公约数为 $1$。

考虑所求答案的倍数的答案和。设 $f(n)$ 表示所选数的最大公约数为 $n$ 的方案数，$g(n, m) = \displaystyle \sum_{n\ |\ d}^m f(d)$，则 $g(n)$ 表示选出数的最大公约数为 $n$ 的倍数的方案数。显然，$g(n, m) = 2^{\lfloor \frac{m}{n} \rfloor} - 1$。

由莫比乌斯反演公式可得：

原式 = $f(1) = \displaystyle \sum_{i = 1}^n \mu(i) F(i, n) = \displaystyle \sum_{i = 1}^n \mu(i) (2^{\lfloor \frac{n}{i} \rfloor}- 1)$

使用数论分块和杜教筛计算即可。时间复杂度为 $O(n^{\frac{2}{3}} \log n)$。

## 代码
```cpp
#include<bits/stdc++.h>
using namespace std;
int cnt,aa[30000003],mu[30000003],sum[30000003];
long long n,ans,mod=1e9+7;
bool p[30000003];
map<long long,int>mp;
long long poww(long long x, long long p, long long mod){
	long long ans=1;
	while(p){
		if(p&1)ans=ans*x%mod;
		x=x*x%mod;
		p>>=1;
	}
	return ans;
}
int gg(long long n){
	if (n<30000003)return sum[n];
	if (mp.count(n))return mp[n];
	int ans=1;
	for (long long i=2,j;i<=n;i=j+1){
		long long tn=n/i;j=n/tn;
		ans-=gg(tn)*(j-i+1);
	}
	return mp[n]=ans;
}
int main(){
	cin>>n;
	p[0]=p[1]=1,mu[1]=1;
	for (int i=2;i<30000003;i++){
		if(!p[i]){aa[++cnt]=i,mu[i]=-1;}
		for(int j=1;j<=cnt&&i*aa[j]<30000003;j++){
			int t=i*aa[j];
			p[t]=1;
			if (i%aa[j]==0){
				mu[t]=0;break;
			}
			mu[t]=-mu[i];
		}
	}
	for(int i=1;i<30000003;i++)sum[i]=sum[i-1]+mu[i];
	for(long long i=1,j;i<=n;i=j+1){
		long long tn=n/i;j=n/tn;
		ans=((ans+(pow(2,tn,mod)-1)*(gg(j)-gg(i - 1))%mod)%mod+mod)%mod;
	}
	cout<<ans<<'\n';
	return 0;
}
```
改了点细节直接抄代码过不了哦。
