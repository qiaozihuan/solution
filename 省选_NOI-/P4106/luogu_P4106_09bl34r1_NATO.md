本题相当于是有 $2^n$ 个未知数，$n$ 个 $1/-1$ 变量，取便他们的 $2^n$ 种组合 ，每个未知数的系数由其 $S$（包含的变量集合）之积决定，每个 $S$ 恰好出现一次，要你解出每个未知数。

好的你考虑你求出每个 $S$ 的超集前缀和可以发现它就是 $S$ 的所有子集对应的变量的 $2^{n-\operatorname{popcount}{(S)}}$ 倍，考虑为什么是这样的呢，显然 $S$ 内的每次都出现了，其它的你考虑 $S$ 外那些变量导致的正负号必然各恰好一半所以全部消掉了。

除掉 $2^{n-\operatorname{popcount}{(S)}}$ 后做一次高维差分即可。

注意输出格式，非整形可以通过先乘以 $2^n\times100$ 解决。

时间复杂度 $O(2^nn)$。

代码：

```cpp
#include<bits/stdc++.h>
#define ll long long
#define db double
using namespace std;
ll n;
ll dp[1<<20];
void out(ll id)
{
	ll p=(1<<n)*100;
	ll cv=gcd(abs(dp[id]),p);
	if(p/cv!=1)cout<<dp[id]/cv<<'/'<<p/cv<<' ';
	else cout<<dp[id]/p<<' ';
	for(ll i=0;i<n;++i)
		if((id>>i)&1)
		cout<<'x'<<i+1;
	cout<<'\n';
}
void dfs(ll id,ll w,bool ok)
{
	if(id==n)
	{
		if(ok&&dp[w])
		out(w);
		return;
	}
	if(ok&&dp[w])out(w);
	dfs(id+1,w|(1<<id),1);
	dfs(id+1,w,0);
}
int main()
{
	ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);
	cin>>n;
	for(ll i=0;i<(1<<n);++i)
	{
		string s;
		cin>>s;
		ll to=0;
		for(ll i=0;i<n;++i)
			if(s[i]=='+')
			to+=(1<<i);
		db ls;
		cin>>ls;
		dp[to]=round(ls*100);
		dp[to]*=(1<<n);
	}
	for(ll i=0;i<n;++i)
		for(ll j=(1<<n)-1;j;--j)
			if((j>>i)&1)
			dp[j^(1<<i)]+=dp[j];
	for(ll i=0;i<(1<<n);++i)dp[i]>>=(n-__builtin_popcountll(i));
	for(ll i=0;i<n;++i)
		for(ll j=(1<<n)-1;j>=0;--j)
			if(((j>>i)&1)==0)
			dp[j^(1<<i)]-=dp[j];
	dfs(0,0,1);
}
```
