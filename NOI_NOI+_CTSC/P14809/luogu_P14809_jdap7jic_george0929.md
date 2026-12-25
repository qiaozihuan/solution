思考了一会，没有得到任何 poly 的思路。考虑直接暴搜所有因数分解方案，发现复杂度不可接受，当 $M=2^{33}$ 时复杂度达到 $O(M)$。

考虑 meet in the middle，设阈值 $B$，暴搜所有最小因数 $> B$ 的方案和最大因数 $\leq B$ 的方案，然后拼接。

粗略估计的状态数为 $O(d(M)\times B\times B\log M+\frac{M}{B})$，取 $B=\sqrt[3]{\frac{M}{d(M)\log M}}$ 即可。

转移时前面带的 $\log$ 常数更大，因此取 $B=0.2\sqrt[3]{\frac{M}{d(M)\log M}}$ 较为合适。

需要大力卡常。

合并时直接暴力枚举所有乘积是 $M$ 的状态对，感性理解，搜出来的状态的乘积是随机分布的，因此复杂度可以接受。

代码的 $23\sim 34$ 和 $36$ 行（即 `gp_hash_table` 部分）由 Gemini 3 Pro 编写。

```cpp
#include<bits/stdc++.h>
#include<ext/pb_ds/assoc_container.hpp>
#include<ext/pb_ds/hash_policy.hpp>
using namespace std;
using namespace __gnu_pbds;
#define ll long long
const ll inf=1e18;
int n;
ll S,M;
vector<ll> fac;
map<ll,int> cnt;
struct Res{
	ll s,m,ans;
	bool operator< (const Res &b) const{
		if(s==b.s&&m==b.m) return ans<b.ans;
		if(m==b.m) return s<b.s;
		return m<b.m; 
	} 
	bool operator == (const Res &b) const{
		return s==b.s&&m==b.m&&ans==b.ans;
	} 
};
struct chash {
	size_t operator()(const Res &x) const {
		size_t seed = 0;
		auto hash_combine = [&](size_t &seed, size_t v) {
			seed ^= v + 0x9e3779b9 + (seed << 6) + (seed >> 2);
		};
		hash_combine(seed, hash<ll>{}(x.s));
		hash_combine(seed, hash<ll>{}(x.m));
		hash_combine(seed, hash<ll>{}(x.ans));
		return seed;
	}
};
vector<Res> mp1,mp2;
gp_hash_table<Res, null_type, chash> qwq;
void dfs(int l,int r,ll s,ll m,int res,vector<Res> &mp){
	if(M%m||s>S) return;
	if(l>r){
		if(qwq.find({s,m,res})==qwq.end()){
			qwq.insert({s,m,res});
			mp.push_back({s,m,res});
		}
		return;
	}
	ll v=fac[l],c=cnt[v];
	for(int x=0;M%m==0&&s<=S;x++){
		dfs(l+1,r,s,m,res+abs(x-c),mp);
		s+=v;
		m*=v;
	}
}
int main(){
	ios::sync_with_stdio(false);
	cin.tie(0);
	cout.tie(0);
	cin>>n>>S>>M;
	int tmp=0;
	for(int i=1;i<=n;i++){
		ll x;cin>>x;
		if(M%x) tmp++;
		else cnt[x]++;
	}
	if(M==1){
		cout<<n-cnt[1]+abs(cnt[1]-S)<<"\n"; 
		return 0;
	}
	for(ll i=1;i*i<=M;i++){
		if(M%i==0){
			if(i!=1) fac.push_back(i);
			if(i!=M/i) fac.push_back(M/i); 
		}
	}
	sort(fac.begin(),fac.end());
	ll B=M/(fac.size());
	B=pow(B,0.34)/5;
	int r=0;
	for(int i=0;i<(int)fac.size();i++){
		if(fac[i]<=B) r=i;
	}
	sort(fac.begin(),fac.begin()+r+1,[&](int x,int y){
		return x>y;
	});
	sort(fac.begin()+r+1,fac.end(),[&](int x,int y){
		return x>y;
	});
	dfs(0,r,0,1,0,mp1);
	qwq.clear();
	dfs(r+1,(int)fac.size()-1,0,1,0,mp2);
	sort(mp1.begin(),mp1.end());
	sort(mp2.begin(),mp2.end());
	ll ans=inf;
	int cnt1=cnt[1];
	ll w=0;
	mp1.swap(mp2);
	for(auto x:mp1){
		ll s=x.s,m=x.m,res=x.ans;
		ll rs=S-s,rm=M/m;
		auto itr=upper_bound(mp2.begin(),mp2.end(),(Res){inf,rm,inf});
		auto itl=lower_bound(mp2.begin(),mp2.end(),(Res){0,rm,0});
		for(auto it=itl;it!=itr;++it){
			if(it!=mp2.end()){
				if((*it).s<=rs){
					ans=min(ans,res+(*it).ans+tmp+abs(cnt1-abs(rs-(*it).s)));
				}else break;
			} 
		}
	}
	if(ans>=inf){
		cout<<-1<<"\n";
		return 0; 
	}
	cout<<ans<<"\n";
	return 0;
}
```
