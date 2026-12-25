# Solution

~~看到标题，死去的回忆突然开始攻击我。~~

考虑如果 $k$ 很小，那么直接使用线性筛预处理。

否则考虑 $n$ 的标准素分解为 $p_1^{\alpha_1} p_2^{\alpha_2} \dots p_t^{\alpha_t}$，显然有 $t \le 8$。

则 $d(n^k) = (1 + k \alpha_1)(1+ k \alpha_2) \cdots (1+k \alpha_t) = F(k)$，其中 $F$ 是一个关于 $k$ 的多项式，满足 $\deg F = t \le 8$。对 $n$ 求和，仍然是一个关于 $k$ 的不超过 $8$ 次多项式。使用拉格朗日插值解决。

注意到事实上我们只需要维护 $8$ 个 $\sum d(i^t)$ 值即可，因为 $t=0$ 的时候结果是确定的。

```cpp
#include<bits/stdc++.h>
#define ll long long
#define ffor(i,a,b) for(int i=(a);i<=(b);i++)
#define roff(i,a,b) for(int i=(a);i>=(b);i--)
using namespace std;
const int MAXN=1e7+10,MOD=998244353;
int T,n,k,d[8][MAXN];
bitset<MAXN> flg; int pc[MAXN],oval[MAXN];
ll qpow(ll base,int p) {
	ll ans=1;
	while(p) {
		if(p&1) ans=ans*base%MOD;
		base=base*base%MOD,p>>=1;	
	}
	return ans;
}
void init(int d[MAXN],int k,int mx) {
	flg=0;
	d[1]=1,pc[1]=1,oval[1]=1;
	vector<int> pr;
	ffor(i,2,mx) {
		if(!flg[i]) pr.push_back(i),pc[i]=d[i]=1+k,oval[i]=1;
		for(auto v:pr) {
			if(i*v>mx) break ;
			flg[i*v]=1;
			if(i%v==0) {pc[i*v]=pc[i]+k,oval[i*v]=oval[i],d[i*v]=1ll*pc[i*v]*oval[i*v]%MOD;break ;}
			pc[i*v]=1+k,oval[i*v]=d[i],d[i*v]=1ll*pc[i*v]*oval[i*v]%MOD;
		}
	}
	return ;
}
int solve(int n,int k) {
	ll ans=0;
	ffor(i,0,8) {
		ll u=1,dyx=1;
		if(i) u=d[i-1][n];
		else u=n;
		ffor(j,0,8) if(i!=j) dyx=dyx*(i-j)%MOD,u=u*(k-j)%MOD;	
		ans=(ans+u*qpow(dyx,MOD-2))%MOD;
	}
	return (ans%MOD+MOD)%MOD;
}
signed main() {
	ios::sync_with_stdio(false),cin.tie(0),cout.tie(0);
	ffor(i,1,8) init(d[i-1],i,10000000);
	ffor(i,1,8) ffor(j,2,10000000) d[i-1][j]=(d[i-1][j]+d[i-1][j-1])%MOD;
	cin>>T;
	while(T--) cin>>n>>k,cout<<solve(n,k)<<'\n';
	return 0;
} 
```
