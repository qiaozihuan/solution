# Solution

简单计数题。

设 $dp_{i,0/1}$ 为，将前 $i$ 个数分成若干段，且最后一段能或不能被 $D$ 整除的方案数。

考虑 $dp_j$ 往 $dp_i$ 转移。记 $pre_i$ 为前 $i$ 个数构成的字符串，那么新加的段是 $pre_i-pre_j 10^{i-j}$，尝试刻画他在模 $D$ 意义下的值。

如果 $\gcd(D,10) = 1$，那么这是简单的，因为等价于 $\dfrac{pre_i}{10^i} \equiv \dfrac{pre_j}{10^j} \pmod D$。

否则，当 $i$ 和 $j$ 比较接近的时候可以暴力算。否则，取 $d$ 为 $D$ 除去 $2$ 和 $5$ 的结果。那么 $i-j$ 比较大，那么一定有 $\dfrac{D}{d} \mid 10^{i-j}$，那如果想让 $D$ 整除这个式子，一定也要有 $\dfrac{D}{d} \mid pre_i$，然后可以转化为 $\gcd(D,10) = 1$ 的问题。即我们只需要 $\dfrac{pre_i}{10^i} \equiv \dfrac{pre_j}{10^j} \pmod {d}$，可以预处理。

复杂度理论上是 $O(|S|)$。

```cpp
#include<bits/stdc++.h>
#define int long long
#define ffor(i,a,b) for(int i=(a);i<=(b);i++)
#define roff(i,a,b) for(int i=(a);i>=(b);i--)
using namespace std;
const int MAXN=1e5+10,MAXM=1e6+10,MOD=1e9+7;
int T,n,D,d1,d2,dp[MAXN][2],pre[MAXN],iv,pw[MAXN];
string S;
pair<int,int> exgcd(int a,int b) {
	if(!b) return {1,0};
	auto pr=exgcd(b,a%b);
	return {pr.second,pr.first-(a/b)*pr.second};
}
int get_inv(int x,int mod) {
	auto pr=exgcd(x,mod);
	return (pr.first%mod+mod)%mod;
}
unordered_map<int,int> ts[2];
signed main() {
	ios::sync_with_stdio(false),cin.tie(0),cout.tie(0);
	cin>>T;
	ffor(tc,1,T) {
		cin>>S>>D,n=S.size(),S="&"+S;
		d1=1,d2=D;
		while(d2%2==0) d1*=2,d2/=2;
		while(d2%5==0) d1*=5,d2/=5;
		pre[0]=1;
		ffor(i,1,n) pre[i]=(pre[i-1]*10+S[i]-'0')%D;
		iv=get_inv(10,d2);
		ts[0].clear(),ts[1].clear();
		dp[0][1]=1; int lpos=-1,sum1=0;
		pw[0]=1; ffor(i,1,n) pw[i]=pw[i-1]*iv%d2;
		ffor(i,1,n) {
			dp[i][0]=dp[i][1]=0;
			int mul=1;
			roff(j,i-1,max(0ll,i-20)) {
				mul=mul*10%D;
				int sum=(pre[i]-pre[j]*mul)%D;
				if(sum==0) dp[i][1]=(dp[i][1]+dp[j][0]+dp[j][1])%MOD;
				else dp[i][0]=(dp[i][0]+dp[j][1])%MOD;
			}
			int lim=max(0ll,i-20)-1;
			if(lim>=0) {
				while(lpos+1<=lim) {
					lpos++;
					sum1=(sum1+dp[lpos][1])%MOD;
					ffor(o,0,1) ts[o][pre[lpos]*pw[lpos]%d2]+=dp[lpos][o];
				}
				if(pre[i]%d1) dp[i][0]=(dp[i][0]+sum1)%MOD;
				else {
					int lhs=pre[i]*pw[i]%d2;
					dp[i][1]=(dp[i][1]+ts[0][lhs]+ts[1][lhs])%MOD;
					dp[i][0]=(dp[i][0]+sum1-ts[1][lhs])%MOD;
				}
			}
		}
		int ans=(dp[n][0]+dp[n][1])%MOD;
		cout<<"Case #"<<tc<<": "<<(ans%MOD+MOD)%MOD<<'\n';
	}
	return 0;
}

```
