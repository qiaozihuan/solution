# Solution

Reunite 推荐的题目。

注意到当 $|x|$ 一定时，$f(x)$ 是关于 $x$ 的不超过 $n$ 次多项式。

所以此时的 $\sum_{l \le x \le r,|x|=s} f(x)$ 就可以直接带入 $n$ 个点值拉格朗日插值求出。（但是这样实际上有 $\rm TLE$ 的风险。假设有 $c$ 个 $?$，那么最劣情况下是 $c$ 次多项式，所以需要 $c+2$ 个点值。这样常数就很小了 /tiao）

而 $f(x)$ 显然可以用前缀和优化 $O(n)$ 算。

复杂度为 $O(n^2 \log V)$。

```cpp
#include<bits/stdc++.h>
#define int long long
#define ffor(i,a,b) for(int i=(a);i<=(b);i++)
#define roff(i,a,b) for(int i=(a);i>=(b);i--)
using namespace std;
const int MAXN=2000+10,MOD=1e9+7;
string S;
int n,c;
int qpow(int base,int p) {
	int ans=1;
	while(p) {
		if(p&1) ans=ans*base%MOD;
		base=base*base%MOD,p>>=1;
	}
	return ans;
}
int lag(vector<int> pos,int n) {
	int ans=0;
	n%=MOD;
	ffor(i,0,pos.size()-1) {
		int mul=pos[i],div=1;
		ffor(j,0,pos.size()-1) if(j!=i) mul=mul*(n-j)%MOD,div=div*(i-j)%MOD;
		ans=(ans+mul*qpow(div,MOD-2))%MOD;
	}
	return ans;
}
int solve(int xmul,int x) {
	int pre1=0,pre2=1;
	ffor(i,1,n) {
		if(S[i-1]=='?') {
			int v=pre1;
			pre1=(pre1*xmul+x*pre2)%MOD,pre2=(pre2+v)%MOD;
		}
		else pre1=(pre1*10+1ll*(S[i-1]-'0')*pre2)%MOD;
	}
	return pre1;
}
int calc(int nn) {
	if(nn==0) return 0;
	int l=0,r=0,ans=0,mul=1;
	while(1) {
		l=r+1,r=l*10-1,mul=mul*10%MOD;
		if(l>nn) return ans;
		vector<int> pos;
		int pre=0;
		ffor(i,0,c) pre=(pre+solve(mul,i))%MOD,pos.push_back(pre);
		ans=(ans+lag(pos,min(r,nn))-lag(pos,l-1))%MOD;
	}
	return ans;
}
signed main() {
	ios::sync_with_stdio(false),cin.tie(0),cout.tie(0);
	cin>>S,n=S.size();
	for(auto id:S) if(id=='?') c++;
	int a,b;
	cin>>a>>b,cout<<((calc(b)-calc(a-1))%MOD+MOD)%MOD;
	return 0;
}
```
