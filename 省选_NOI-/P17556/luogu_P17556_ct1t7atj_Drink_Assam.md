简单题。

看到 $X<k\le 10^{10000}$，不难想到数位 dp。

以下默认第 $i$ 位是指从高到低第 $i$ 位（即从左到右）。

设 $f_{p,1/0}$ 为，可以有前导 0 的后 $|k|-p+1$ 位方案数，$1/0$ 表示是否强制小于等于 $k[p,|k|]$。

设 $g_{p,1/0}$ 为，不可以有前导 0 后 $|k|-p+1$ 位方案数，$1/0$ 表示是否强制小于等于 $k[p,|k|]$。

有转移
$$
\normalsize f_{p,e}=\sum_{i} [\small a_i\text{不会突破上界}\normalsize]f_{p+|a_i|,e'}\\
\normalsize g_{p,e}=\sum_{a_i\ne 0} [\small a_i\text{不会突破上界}\normalsize]f_{p+|a_i|,e'}
$$
其中，$a_i$ 是否有上界取决于 $e$ 是否为 $1$，$a_i$ 是否突破上界取决于 $a_i$ 的字典序是否在 $k[p,|k|]$ 及以前。

比较字典序可以找 lcp 来判，预处理 $lc_{i,p}=\operatorname{lcp}(a_i,k[p,|k|])$。

代码。
```cpp
#include <bits/stdc++.h>
#define fi first
#define se second
#define mid ((l+r)>>1)
#define bmid ((l+r+1)>>1)
#define pb push_back
#define eb emplace_back
#define mp make_pair
#define fswap(a,b) ((a)^=(b)^=(a)^=(b))
using namespace std;
using ll= unsigned long long;
using ull= unsigned long long;
#ifndef ONLINE_JUDGE
template <typename tp>
void _debug(const tp& t) {cerr<<t<<'\n';}
template <typename tp,typename... args>
void _debug(const tp& t, const args&... rest) {cerr<<t<<' ';_debug(rest...);}
#define debug(...) _debug(#__VA_ARGS__ " =", __VA_ARGS__)
#else
#define debug(...) 0
#endif
constexpr int N=2005,L=10005,B=11,H=N<<2,inf=1000000000,mod=998244353;
ull pw[L];
inline void Hash(const string& s,ull h[]) {
	const int n=s.size();
	for(int i=0;i<n;i++)
		h[i+1]=h[i]*B+s[i]-'0';
}
inline ull sh(int l,int r,ull h[]) {
	return h[r]-h[l-1]*pw[r-l+1];
}
inline int lcp(int s1,int l1,int s2,int l2,ull h1[],ull h2[]) {
	int l=0,r=min(l1-s1+1,l2-s2+1);
	while(l<r) {
		const int md=bmid;
		if(sh(s1,s1+md-1,h1)==sh(s2,s2+md-1,h2)) l=md;
		else r=md-1;
	}
	return l;
}
string k,a[N];
int n,l,lc[N][L];
ull hsh[L],ha[N][L];
ll f[L][2],g[L][2];
ll ff(int p,int e) { // k[p,l]
	if(p>l) return p==l+1;
	ll& ret=f[p][e];
	if(~ret) return ret;
	ret=0;
	for(int i=1;i<=n;i++) {
		const int sai=a[i].size();
		if(sai>l-p+1) continue;
		int ne=0;
		if(e) {
			// const int lc=lcp(p,l,1,sai,hsh,ha[i]);
			if(lc[i][p]<sai&&a[i][lc[i][p]]>k[p+lc[i][p]-1]) continue;
			ne=lc[i][p]==sai;
		}
		ret+=ff(p+a[i].size(),ne);
	}
	return ret%=mod;
}
ll gg(const int p,const int e) { // k[p,l]
	if(p>l) return p==l+1;
	ll& ret=g[p][e];
	if(~ret) return ret;
	ret=0;
	for(int i=1;i<=n;i++) {
		const int sai=a[i].size();
		if(sai==1&&a[i][0]=='0') continue;
		if(sai>l-p+1) continue;
		int ne=0;
		if(e) {
			if(lc[i][p]<sai&&a[i][lc[i][p]]>k[p+lc[i][p]-1]) continue;
			ne=lc[i][p]==sai;
		}
		ret+=ff(p+a[i].size(),ne);
	}
	return ret%=mod;
}
int main() {
	cin.tie(nullptr)->sync_with_stdio(false);
	memset(f,-1,sizeof f),memset(g,-1,sizeof g);
	for(int i=pw[0]=1;i<L;i++) pw[i]=pw[i-1]*B;
	// ull aa[L],bb[L];
	// string aaa="1145",bbb="1919";
	// Hash(aaa,aa),Hash(bbb,bb);
	// cout<<lcp(1,4,1,4,aa,bb);
	// return 0;
	cin>>n>>k;
	if(k=="0") return cout<<0,0;
	k[k.size()-1]--;
	for(int i=k.size()-1;i;i--) {
		if(k[i]>='0') break;
		k[i]='9',k[i-1]--;
	}
	if(k[0]=='0') k=k.substr(1);
	l=k.size(); Hash(k,hsh);
	ll ans=0;
	for(int i=1;i<=n;i++) {
		cin>>a[i];
		if(a[i]=="0") ans++;
		if(a[i].size()>l) {n--,i--;continue;}
		Hash(a[i],ha[i]);
	}
	for(int i=1;i<=n;i++) {
		const int sai=a[i].size();
		for(int p=1;p<=l;p++)
			lc[i][p]=lcp(p,l,1,sai,hsh,ha[i]);
	}
	for(int i=1;i<=l;i++)
		ans=(ans+gg(i,i==1))%mod;
	cout<<ans;
	return 0;
}
```
