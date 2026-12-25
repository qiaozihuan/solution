~~为什么暴力剪枝有 35 分。~~

期望转求和。

因为 $a_i \ge 1$ 且 $b_i \ge 2$，所以在往右走了 $\ge \log V$ 次后一定全是乘法。所以我们将原序列每 $B(B\ge 30)$ 个数分成一块在，这样一个数的加法就只在相邻两个块里。

询问时，我们对于边界的块暴力做，中间的暴力跳。修改时暴力重构相邻两个块即可。大概需要对于每一个块预处理系数和、答案和、乘积。

时间复杂度是 $O(\frac{nm}{B} + mB^2)$ 的，实测 $B \in [30,64]$ 都可以在 $700ms$ 内轻松通过。官方题解好像就是把中间暴力跳块改成用线段树。

代码极短：


```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=1e5+5,mod=1e9+7,B=64;
int n,m,a[N],b[N];
int mulk[N],ansk[N],sk[N],sumk[N],L[N],R[N];
inline void Mod(int &x){return (x>=mod)&&(x-=mod),void();}
int sufs[N],sufm[N];
inline pair<int,int> BL(int l,int mid,int r){
	int mul=1,ans=0,sum=0;
	sufs[r+1]=0,sufm[r+1]=1;
	for(int i=r;i>=l;--i) sufm[i]=1ll*sufm[i+1]*b[i]%mod,sufs[i]=1ll*(sufs[i+1]+1)*b[i]%mod;
	for(int i=l;i<=mid;++i){
		long long x=0;
		bool flag=1;
		for(int j=i;j<=r;++j){
			x=max(x+a[j],x*b[j]);
			if(x>=mod){
				Mod(ans+=x%mod*(1+sufs[j+1])%mod);
				Mod(sum+=x%mod*sufm[j+1]%mod);
				flag=0;break;
			}
			Mod(ans+=x);
		}
		if(flag) Mod(sum+=x);
	}
	return {ans,sum};
}
inline int query(int l,int r){
	const int kl=l>>5,kr=r>>5;
	if(kr-kl<=1) return BL(l,r,r).first;
	auto p=BL(l,R[kl],R[kl+1]);
	int ans=p.first,sum=p.second;
	for(int i=kl+2;i<kr;++i){
		ans=(1ll*sum*sk[i]+ans+ansk[i-1])%mod;
		sum=(1ll*sum*mulk[i]+sumk[i-1])%mod;
	}
	for(int i=L[kr];i<=r;++i) sum=1ll*sum*b[i]%mod,Mod(ans+=sum);
	return (ans+BL(L[kr-1],r,r).first)%mod;
}
inline void change(int i){
	auto p=BL(L[i],R[i],R[min(i+1,n>>5)]);
	ansk[i]=p.first,sumk[i]=p.second;
	mulk[i]=1,sk[i]=0;
	for(int j=R[i];j>=L[i];--j) mulk[i]=1ll*mulk[i]*b[j]%mod,sk[i]=1ll*(sk[i]+1)*b[j]%mod;
}
inline int Inv(int x){
	int ans=1;
	for(int y=mod-2;y;y>>=1,x=1ll*x*x%mod)
		if(y&1) ans=1ll*ans*x%mod;
	return ans;
}
int main(){
	ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
	cin>>n>>m;
	for(int i=1;i<=n;++i) cin>>a[i];
	for(int i=1;i<=n;++i) cin>>b[i];
	for(int i=1;i<=n;++i){
		if(!L[i>>5]) L[i>>5]=i;
		R[i>>5]=i;
	}
	for(int i=0;i<=(n>>5);++i) change(i);
	while(m--){
		int op;cin>>op;
		if(op==1){
			int x;
			cin>>x>>a[x]>>b[x];
			change(x>>5);
			if(x>>5) change((x>>5)-1);
		}else{
			int l,r;
			cin>>l>>r;
			cout<<1ll*query(l,r)*Inv(1ll*(1+r-l+1)*(r-l+1)/2%mod)%mod<<'\n';
		}
	}
	return 0;
}
```
