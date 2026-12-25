**题解**
---


注意到合并石子的时候，任意两堆石子 $a_i$ 和 $a_j$ 必然会被合并到一堆里去，同时产生 $a_i \times a_j$ 的贡献。所以最后的代价是固定的，为 $\sum\limits_{i<j}a_i \times a_j$。

考虑其组合意义。可以发现，这个式子相当于求将 $S$ 个球放到 $n$ 个不同的盒子里，然后在 $2$ 个不同的盒子里各选出 $1$ 个球的方案数。

怎么求这个方案数呢？把球放到盒子里的方案数可以用插板法来做，难点在于如何处理后面那一部分。

发现可以将选出的球看成一个板，共 $2$ 个板，再加上原来的 $n-1$ 个板现在就有 $n+1$ 个板，那么这样将选出两个球这一问题转化为了从这 $n+1$ 个板里选出 $2$ 个不相邻的板，方案数为 $\dbinom{n}{2}$。


由于将两个球当做了板，现在还剩 $S-2$ 个球，将他们放入 $n+1$ 个板形成的 $n+2$ 个间隙中，发现代表选出来的那两个球的两个板与他们左右两边的板子形成的间隙中可以为空（为空代表着选出来的球单独放在一个盒子里），这样可以为空的间隙有 $4$ 个。于是可以再补 $4$ 个球，求 $S+2$ 个球，分成 $n+2$ 组并且每组不为空的方案数，这个方案数为 $\dbinom{S+1}{n+1}$。

综上所述，将两部分相乘就是答案，答案为 $\dbinom{n}{2}\dbinom{S+1}{n+1}$。

**Code**
```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
const ll mod=998244353;
const int N=1e6+5;
int T;
ll fac[N],inv[N];
ll qpow(ll a,ll b){
	ll res=1;
	while(b){
		if(b&1) res=res*a%mod;
		a=a*a%mod,b>>=1;
	}
	return res;
}
void init(){
	fac[0]=inv[0]=1;
	for(int i=1;i<=1000001;i++)
		fac[i]=fac[i-1]*i%mod;
	inv[1000001]=qpow(fac[1000001],mod-2);
	for(int i=1000000;i>=1;i--)
		inv[i]=inv[i+1]*(i+1)%mod;
} 
void solve(){
	ll n,S;
	cin>>n>>S;
	ll prd=1;
	for(int i=S-n+1;i<=S+1;i++) prd=prd*i%mod;
	ll x=prd*inv[n+1]%mod,y=n*(n-1)/2%mod;
	cout<<x*y%mod<<'\n';
}
int main(){
	ios::sync_with_stdio(false);
	cin.tie(0);
	init();
	cin>>T;
	while(T--) solve();
	return 0;
}

```
