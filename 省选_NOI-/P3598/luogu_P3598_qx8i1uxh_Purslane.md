# Solution

首先注意到：

$$
\operatorname{lcm}_{u \in \{1,2,\dots,n\}} a_u = \prod_{S \subseteq \{1,2,\dots,n\}} (\gcd_{u \in S} a_u)^{(-1)^{|S|-1}} 
$$

> 为什么要做这个“反演”呢？因为求这一堆很大东西的 $\rm lcm$ 是挺困难的，但是求它们的 $\rm gcd$ 是有规律的。那种“求一些数 $\rm lcm$ 对 $998244353$ 取模”的题，一般有特殊规律，不然在中间对答案取模是会出错的。

根据幼儿园数论知识，当 $x \in \mathbb Z_{\ge 2}$ 时，$\gcd(x^a-1,x^b-1) = x^{\gcd(a,b)}-1$。而 $f(n) = \dfrac{x^{n+1}-1}{x-1}$，因此 $\gcd(f(a),f(b)) = f(\gcd(a+1,b+1)-1)$。

我们把 $\gcd_{u\in S} (a_u+1) = v$ 的 $S$ 全部算出来。注意到 $v$ 必须是某个数的因子，因此其个数只有 $O(n d(V))$ 级别。

复杂度 $O(n^2d(V) \log \square)$，那个 $\square$ 看起来无关紧要，没有分析了。

```cpp
#include<bits/stdc++.h>
#define int long long
#define ffor(i,a,b) for(int i=(a);i<=(b);i++)
#define roff(i,a,b) for(int i=(a);i>=(b);i--)
using namespace std;
const int MAXN=100+10,MOD=1e9+7;
int n,x,ans=1,inv,a[MAXN];
map<pair<int,int>,int> dp[MAXN];
int qpow(int base,int p) {
	base%=MOD;
	int ans=1;
	while(p) {
		if(p&1) ans=ans*base%MOD;
		base=base*base%MOD,p>>=1;
	}
	return ans;
}
int f(int n) {return (qpow(x,n)-1)*inv%MOD;}
signed main() {
	ios::sync_with_stdio(false),cin.tie(0),cout.tie(0);
	cin>>x>>n,inv=qpow(x-1,MOD-2);
	ffor(i,1,n) cin>>a[i],a[i]++;
	dp[0][{0,0}]=1;
	ffor(i,1,n) {
		dp[i]=dp[i-1];
		for(auto pr:dp[i-1]) {
			int val=pr.first.first,op=pr.first.second,cnt=pr.second;
			dp[i][{__gcd(val,a[i]),op^1}]=(dp[i][{__gcd(val,a[i]),op^1}]+cnt)%MOD;
		}
	}
	for(auto pr:dp[n]) {
		int val=pr.first.first,op=pr.first.second,cnt=pr.second;
		if(val==0) continue ;
		if(op) ans=ans*qpow(f(val),cnt)%MOD;
		else ans=ans*qpow(qpow(f(val),(MOD-2)),cnt)%MOD;
	}
	cout<<(ans%MOD+MOD)%MOD;
	return 0;
}
```
