为方便表述，下记题述 $i$ 为 $k$。

首先 $\frac{Y!}{a!}=(Y-a)!{Y\choose a}$ ，连续运用可得：
$$
\frac{Y!}{\prod a_i!}=(Y-\sum a_i)!\prod_{i=1}^n{{Y-\sum_{j=1}^{i-1}a_j}\choose a_i}
$$
题目保证了 $Y\ge\sum a_i$，故 $\prod a_i!|Y!$，亦即题目一定有解。

根据小学奥数题结论，$x!$ 中含有 $\sum_{i=1}^{+\infty}\lfloor\dfrac{x}{p^i}\rfloor$ 个 $p$ 因子。

然后用 Pollard-Rho 给 $X$ 做质因数分解。对于 $X$ 的每一个质因数 $p$ 分别考虑，$X$ 含有 $u$ 个 $p$ 因子，$a_i$ 含有 $v_i$ 个 $p$ 因子，$Y$ 含有 $w$ 个 $p$ 因子，则
$$
uk+\sum v_i\le w \\
k\le \lfloor \frac{w-\sum v_i}{u} \rfloor
$$
每个 $p$ 对应算出来的 $k$ 上界取 $\min$ 即可得 $k$ 在整体约束下的上界。

时间复杂度：$O(TA^{0.25}+\dfrac{Tn\log^2 A}{(\log\log A)^2})$，其中 $A$ 为值域。

空间复杂度：$O(n)$。

代码：

```cpp
#include<bits/stdc++.h>
#define CSP2026 using
#define RP namespace
#define PLUSPLUS std
CSP2026 RP PLUSPLUS;
#define debug(x) cout<<"clock="<<clock()<<' '<<#x<<'='<<(x)<<'\n'
//#define getchar getchar_unlocked
using ull=unsigned long long;
using ui128=__uint128_t;
inline int rd(){int x=0,f=1;char ch=getchar();for(;!isdigit(ch);ch=getchar())if(ch=='-')f=-1;for(;isdigit(ch);ch=getchar())x=(x<<3)+(x<<1)+(ch^48);return x*f;}
constexpr int N=1e5+5,pr[]={2,3,5,7,11,13,17,19,23,29,31};
mt19937_64 rnd(time(0)^random_device{}());
unordered_map<ull,int>hbx;
ull a[N];
ull ksm(ull bas,ull pw,ull mod){
	ull ans=1;
	while(pw){
		if(pw&1)ans=ui128(ans)*bas%mod;
		bas=ui128(bas)*bas%mod;
		pw>>=1;
	}return ans;
}bool mr(ull x){
	if(x<3||!(x&1))return x==2;
	ull u=x-1;
	int t=0;
	while(!(u&1))u>>=1,++t;
	for(int i=0;i<=10;++i){
		ull p=pr[i];
		if(p==x)return 1;
		ull nw=ksm(p,u,x);
		if(nw==1||nw==x-1)continue;
		bool flag=0;
		for(int j=1;j<=t;++j){
			nw=ui128(nw)*nw%x;
			if(nw==x-1){flag=1;break;}
		}if(!flag)return 0;
	}return 1;
}ull prho(ull x){
	ull s=0,t=0,val=1,c=rnd()%(x-1)+1;
	for(int i=1;;i<<=1,s=t,val=1){
		for(int j=1;j<=i;++j){
			t=(ui128(t)*t+c)%x;
			val=ui128(val)*(t>s?t-s:s-t)%x;
			if(j%127==0){
				ull d=__gcd(val,x);
				if(d!=1)return d;
			}
		}ull d=__gcd(val,x);
		if(d!=1)return d;
	}return x;
}void fac(ull x,int t){
	if(x==1)return;
	if(mr(x))return hbx[x]+=t,void();
	for(int i=0;i<=10;++i)
		while(x%pr[i]==0)
			x/=pr[i],hbx[pr[i]]+=t;
	if(x==1)return;
	ull p=x;
	while(p==x)p=prho(x);
	int nt=0;
	while(x%p==0)x/=p,nt+=t;
	fac(p,nt);
	fac(x,t);
}ull count(ull p,ull x){
	ull res=0,nw=p;
	while(1){
		res+=x/nw;
		if(ui128(nw)*p>ui128(x))break;
		else nw*=p;
	}return res;
}void solve(){
	int n;ull X,Y;cin>>n>>X>>Y;
	ull ans=ULLONG_MAX;
	for(int i=1;i<=n;++i)cin>>a[i];
	hbx.clear();
	fac(X,1);
	for(auto u:hbx){
		ull p=u.first,xt=0,yt=count(p,Y);
		for(int i=1;i<=n;++i)xt+=count(p,a[i]);
		assert(xt<=yt);
		ans=min(ans,(yt-xt)/u.second);
	}cout<<ans<<'\n';
}signed main(){
	int T;cin>>T;
	while(T--)solve();
}
```
