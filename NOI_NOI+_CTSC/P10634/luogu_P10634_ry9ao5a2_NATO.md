你说得对，但是为什么要动脑把题目转化成离散化呢？

#### 思路浅析：

强行维护所有偏序关系，容易想到使用哈希压缩信息，考虑如何压缩偏序关系的信息。对于 $t$ 的一组偏序关系 $i,j$，我们首先考虑如何体现位置的独特性，首先 $base^{i+j}$ 这样的东西显然是会重的，于是考虑用两个不同的 $base$ 之积表示，即 $base^i\times {base_2}^j$，这是不会重的，对于 $>,=,<$ 三种偏序关系，可以对应乘上 ${base_3}^2,base_3,1$ 来进行区分。

从前往后扫 $t$ 计算上述哈希，发现加一个字符需要维护 $0,1,...,25$ 每个数的所有出现位置的 $base_2$ 的哈希，整体乘上一个 $base_2$ 即可变成到当前位置的次方，同时给之前的哈希值乘上 $base$ 以维护 $base^i$，然后按 $0,1,...,25$ 与当前数的大小关系加上哈希值即可。

得到 $t$ 的哈希值后扫 $s$，加数同上，为了长度为 $m$ 需要支持删最后一个字符，发现需要维护 $0,1,...,25$ 每个数的所有出现位置的 $base$ 的哈希，同上维护即可，按哈希压缩的方式减去它与其它位置偏序关系的贡献即可，建议配合代码实践理解。

时间复杂度 $O(vn)$，其中 $v$ 是值域，为 $26$。

##### 参考代码：


```cpp
#include<bits/stdc++.h>
#define ll long long
#define un unsigned
using namespace std;
ll n,m;
ll s[1000005],t[1000005];
un ll bs=19260817;
un ll bs2=19260803;
un ll bs3=218479;
un ll cnt[26],cot[26];
ll ans[1000005];
un ll qpow(un ll a,ll b)
{
	un ll res=1;
	while(b)
	{
		if(b&1)res=res*a;
		a=a*a;b>>=1;
	}
	return res;
}
int main()
{
//	freopen("youran.in","r",stdin);
//	freopen("youran.out","w",stdout);
	ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);
	ll nu;
	cin>>n>>m>>nu;
	for(ll i=1;i<=n;++i)cin>>s[i];
	for(ll i=1;i<=m;++i)cin>>t[i];
	if(n<m)
	{
		cout<<0;return 0;
	}
	un ll tv=0;
	for(ll i=m;i>=1;--i)
	{
		for(ll j=0;j<26;++j)cnt[j]*=bs3;
		un ll now=0;
		for(ll j=0;j<t[i];++j)now+=cnt[j];now*=bs2;
		now+=cnt[t[i]];now*=bs2;
		for(ll j=t[i]+1;j<26;++j)now+=cnt[j];
		tv=(tv*bs*bs3+now);
		++cnt[t[i]];
	}
	memset(cnt,0,sizeof(cnt));
	un ll sv=0;
	for(ll i=n;i>=n-m+1;--i)
	{
		for(ll j=0;j<26;++j)cnt[j]*=bs3,cot[j]*=bs;
		un ll now=0;
		for(ll j=0;j<s[i];++j)now+=cnt[j];now*=bs2;
		now+=cnt[s[i]];now*=bs2;
		for(ll j=s[i]+1;j<26;++j)now+=cnt[j];
		sv=(sv*bs*bs3+now);
		++cnt[s[i]];++cot[s[i]];
	}
	ll res=0;
	if(sv==tv)ans[++res]=n-m+1;
	un ll mul=qpow(bs3,m-1),mul2=qpow(bs,m-1);
	for(ll i=n-m;i>=1;--i)
	{
		ll del=i+m;
		cnt[s[del]]-=mul;cot[s[del]]-=mul2;
		for(ll j=0;j<s[del];++j)sv-=cot[j]*mul;
		sv-=bs2*cot[s[del]]*mul;
		for(ll j=s[del]+1;j<26;++j)sv-=cot[j]*mul*bs2*bs2;//减去当前最后一个字符的贡献
		for(ll j=0;j<26;++j)cnt[j]*=bs3,cot[j]*=bs;
		un ll now=0;
		for(ll j=0;j<s[i];++j)now+=cnt[j];now*=bs2;
		now+=cnt[s[i]];now*=bs2;
		for(ll j=s[i]+1;j<26;++j)now+=cnt[j];
		sv=(sv*bs*bs3+now);
		++cnt[s[i]];++cot[s[i]];
		if(sv==tv)ans[++res]=i;
	}
	cout<<res<<'\n';
	for(ll i=res;i;--i)cout<<ans[i]<<'\n';
}//考虑哈希将字符条件压起来
//怎么减去一个字符的贡献？ 
//hash 杀之！ 
```
