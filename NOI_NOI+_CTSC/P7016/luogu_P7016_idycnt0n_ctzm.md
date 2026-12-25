构造

$$
h(x) = \sum_{i=1}^k c_ix^i
$$

使得

$$
h(f_i) = f_i^{k+1}
$$

则题目所求

$$
g(k+1) = \sum_{i=1}^k a_i f_i^{k+1} = \sum_{i=1}^k a_i \sum_{j=1}^k c_j f_i^j = \sum_{j=1}^k c_j \sum_{i=1}^k a_i f_i^j = \sum_{j=1}^k c_j g(j)
$$

因此只需求出一种系数 $c$ 即可。

尽管 $h(x) = x^{k+1}$ 看似直接可行，但是 $c_i$ 的下标最多只能是 $k$。

我们如此构造：

$$
h(x) = x^{k+1} - x \prod_{i = 1}^{k}(x - f_i)
$$

这样 $h(x)$ 就是一个 $k$ 次多项式，满足我们的要求，并且 $x = f_i$ 时其值总是 $f_i^{k+1}$。

求系数可以直接暴力 $O(k^2)$ 进行多项式乘法（或者理解成 DP）。

```cpp
#include<bits/stdc++.h>
using namespace std;
int t,k,p,ans,a[4040],f[4040],dp[4040]; 
int main(){
	ios::sync_with_stdio(0);
	cin/*code by @ctzm*/.tie(0);
	cin>>t;
	while(t--){
		ans=0;
		cin>>k>>p;
		for(int i=1;i<=k;i++)cin>>a[i];
		f[0]=f[1]=1;
		for(int i=2;i<=k;i++)f[i]=(f[i-1]+f[i-2])%p;
		dp[1]=1;
		for(int i=1;i<=k;i++){
			for(int j=k;j>=1;j--)dp[j]=(dp[j-1]-1ll*dp[j]*f[i]%p+p)%p;
		}
		for(int i=1;i<=k;i++){
			dp[i]=p-dp[i];
//			cerr<<dp[i]<<' ';
			ans=(ans+1ll*dp[i]*a[i])%p;
			dp[i]=0;
		}
		cout<<ans<<'\n';
	}

	return 0;
}
```
