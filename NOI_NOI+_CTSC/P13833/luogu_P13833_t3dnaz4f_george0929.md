异或的经典结论，$f(a)$ 实际上等于 $a$ 排序后相邻两项异或值的最小值，证明可以放 01-Trie 上说明。

考虑枚举 $x$ 并要求 $f(a)\geq x$，根据上述性质从大到小 DP，设 $dp_{i,j}$ 表示当前值为 $i$，已经填写了 $j$ 个数字，则 $dp_{i,j}=coef_{i,j}\times \sum\limits_{k>i,k\oplus i\geq x} dp_{k,j-1}$，$coef$ 可以通过 $l$ 简单得到，复杂度 $O(nV^2)$，加上外层枚举是 $O(n^2V^2)$。

进一步，容易发现 $n$ 大的时候 $a$ 会比较紧凑，因此 $n$ 大的时候答案不为 $0$ 的 $x$ 会比较小，可以猜测 $n \cdot \max x=O(V)$，证明考虑取 $2^k<n$，则根据抽屉原理高 $k$ 位必定存在相同，因此 $\max x\leq 2^{\lceil\log V\rceil-\lfloor\log n\rfloor}\leq \frac{4V}{n}$。

因此复杂度可将为 $O(nV^2)$，瓶颈在于 DP 的转移。

DP 转移可以通过拆位优化为 $O(nV\log V)$，因此总复杂度 $O(nV\log V)$，可能需要卡常。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll int
const ll mod=998244353;
inline void upd(ll &x,ll y){
	x+=y;
	if(x>=mod) x-=mod;
}
int n,l[8005];
ll f[8205];
ll dp[2][8205];
const int V=8191;
ll cnt[8205];
inline ll getdp(int idx,int l,int r){
	ll res=dp[idx][r];
	if(l) upd(res,mod-dp[idx][l-1]);
	return res;
}
ll calc(int x){
	memset(dp,0,sizeof(dp));
	for(int i=0;i<=V;i++) dp[1][i]=cnt[i];
	for(int i=2;i<=n;i++){
		int now=i&1,pre=!now;
		memset(dp[now],0,sizeof(dp[now]));
		for(int j=1;j<=V;j++){
			upd(dp[pre][j],dp[pre][j-1]);
		} 
		for(int j=0;j<=V;j++){
			if(cnt[j]-i+1<=0) break;
			ll coef=cnt[j]-i+1;
			upd(dp[now][j],getdp(pre,j,V));
			//j^k<=x-1
			if(x==0) continue;
			int pref=0,prefx,L,R,jb,xb;
			for(int b=12;b>=0;b--){
				jb=(j>>b)&1,xb=((x-1)>>b)&1;
				if(xb==1){
					prefx=(pref<<1)|jb;
					L=max(prefx<<b,j),R=min(((prefx+1)<<b)-1,V);
					if(L<=R) upd(dp[now][j],mod-getdp(pre,L,R));
					pref=(pref<<1)|(!jb);
				}else{
					pref=(pref<<1)|jb;
				}
			}
			if(pref>=j&&pref<=V) upd(dp[now][j],mod-getdp(pre,pref,pref));
			dp[now][j]=1ll*dp[now][j]*coef%mod;
		}
	}
	ll res=0;
	for(int i=0;i<=V;i++) upd(res,dp[n&1][i]);
	return res;
}
int main(){
	ios::sync_with_stdio(false);
	cin.tie(0);
	cout.tie(0);
	cin>>n;
	for(int i=1;i<=n;i++) cin>>l[i],cnt[l[i]]++;
	for(int i=V;i>=0;i--) cnt[i]+=cnt[i+1]; 
	for(int x=0;;x++){
		f[x]=calc(x);
		if(f[x]==0) break;
	}
	ll ans=0;
	for(int x=1;x<=8192;x++){
		upd(ans,1ll*(f[x]-f[x+1]+mod)*x%mod);
	}
	cout<<ans<<"\n";
	return 0;
}
```
