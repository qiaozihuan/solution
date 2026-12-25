我们考虑 $O(nm)$。

设 $i$ 次操作后大小为 $j$ 的星团个数为 $f_{i,j}$。

显然有 $f_{i,j}=f_{i-1,j}+f_{i,j+1}$。

可以变成一维，就是做 $m$ 次后缀和，其实后缀和显然可以优化成组合数，然后 $O(n)$，但是这不重要。

我们设初始大小星团为 $n$，$m$ 次操作后权值为 $f_m(n)$。

我们有 $f_1(n)=\frac{k^{n+1}-1}{k-1}-1$。

根据上述后缀和略一推导可得 $f_m(n)=\sum_{i=1}^n f_{m-1}(i)$。

通过推导，可以得到 $O(m)$ 计算的式子。

具体式子参考代码。

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
int jc[4000009];
int ny[4000009];
#define mod 998244353ll
inline int ksm(int a,int b){
	int ans;
	ans=1;
	while(b){
		if(b&1){
			ans*=a;
			ans%=mod;
		} 
		a*=a;
		a%=mod;
		b>>=1;
	}
	return ans;
}
inline int c(int n,int m){
	return jc[n]*ny[m]%mod*ny[n-m]%mod;
}
inline void _main(){
	int n,m,k;
	cin>>n>>m>>k;
	k%=mod;
	if(k==0){
		cout<<0<<"\n";
		return;
	}
	if(k==1){
		cout<<c(n+m-1,m)<<"\n";
		return;
	}
	int ans;
	ans=0;
	int y;
	y=ksm(k-1,mod-2);
	ans=ksm(k,n+m)-1+mod;
	ans%=mod;
	ans*=y;
	ans%=mod;
	int gg;
	gg=ksm(k,m+1);
	int yy;
	yy=ksm(k,mod-2);
	for(int i=m-1;i>=1;i--){
		gg*=yy;
		gg%=mod;
		ans-=(gg-1)*y%mod*c(m-1-i+n-1,m-1-i)%mod+c(m-i+n-1,m-i);
		ans+=mod+mod;
		ans%=mod;
		ans*=y;
		ans%=mod;
	}
	ans-=c(n+m-2,m-1);
	ans+=mod;
	ans%=mod;
	cout<<ans<<"\n";
}
signed main(){
    std::ios::sync_with_stdio(0);
	jc[0]=1;
	for(int i=1;i<=4000000;i++){
		jc[i]=jc[i-1]*i%mod;
	}
	ny[4000000]=ksm(jc[4000000],mod-2);
	for(int i=3999999;i>=0;i--){
		ny[i]=ny[i+1]*(i+1)%mod;
	}
	int t;
	cin>>t;
	while(t--){
		_main();
	}
	return 0;
}
```
