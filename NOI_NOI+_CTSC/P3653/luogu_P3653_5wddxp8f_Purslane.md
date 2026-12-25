# Solution

区间筛积性函数板子题。

数据范围显然不支持我们使用筛子。但是要充分利用 $r-l \le 10^5$ 的特性。

具体而言，如果我们预处理了 $10^6$ 以内的质数，就可以模仿埃氏筛，把范围内的数的因子给除掉。

那么剩下的质因子都 $>10^6$，在值域内只有 $p$、$pq$、$p^2$ 三种可能。

前者可以用 Miller-Rabin 判断，后者可以开根号判断，中间的就是剩余情况，但是具体 $pq$ 是多少并不重要——根据积性函数的性质，不影响 $\mu$ 的取值。

```cpp
#include<bits/stdc++.h>
#define int long long
#define ffor(i,a,b) for(int i=(a);i<=(b);i++)
#define roff(i,a,b) for(int i=(a);i>=(b);i--)
using namespace std;
const int MAXN=1000000+10,P[10]={0,2,3,5,7,11,13,17,19,23};
int n,l,r,flg[MAXN],mu[MAXN],rst[MAXN];
vector<int> pr;
void init(int mx) {
	ffor(i,2,mx) {
		if(!flg[i]) pr.push_back(i);
		for(auto v:pr) {
			if(i*v>mx) break ;
			flg[i*v]=1;
			if(i%v==0) break ;
		}
	}
	return ;
}
int qpow(__int128 base,int p,int mod) {
	__int128 ans=1;
	while(p) {
		if(p&1) ans=ans*base%mod;
		base=base*base%mod,p>>=1;	
	}
	return ans;
}
int check(int v,int mod) {
	int p=mod-1;
	if(qpow(v,p,mod)!=1) return 0;
	while(p%2==0) {
		p/=2;
		int tval=qpow(v,p,mod);
		if(tval!=1&&tval!=mod-1) return 0;
		if(tval==mod-1) break ;
	}
	return 1;
}
int miller_rabin(int u) {
	ffor(j,1,9) if(P[j]==u) return 1;
	ffor(j,1,9) if(!check(P[j],u)) return 0;
	return 1;
}
signed main() {
	ios::sync_with_stdio(false),cin.tie(0),cout.tie(0);
	cin>>l>>r;
	init(1000000);
	ffor(i,1,r-l+1) mu[i]=1,rst[i]=i+l-1;
	for(auto v:pr) {
		int L=(l/v+!!(l%v))*v,R=r/v*v;
		for(int i=L;i<=R;i+=v) {
			if((i/v)%v==0) mu[i-l+1]=0;
			else mu[i-l+1]=-mu[i-l+1];
			while(rst[i-l+1]%v==0) rst[i-l+1]/=v;	
		}
	}
	ffor(i,1,r-l+1) if(rst[i]!=1) {
		if(miller_rabin(rst[i])) mu[i]=-mu[i];
		else {
			int sq=sqrt(rst[i]);
			while((sq+1)*(sq+1)<=rst[i]) sq++;
			while((sq-1)*(sq-1)>=rst[i]) sq--;
			if(sq*sq==rst[i]&&miller_rabin(sq)) mu[i]=0;
		}
	}
	int ans=0;
	ffor(i,1,r-l+1) ans+=mu[i];
	cout<<ans;
	return 0;
}
```
