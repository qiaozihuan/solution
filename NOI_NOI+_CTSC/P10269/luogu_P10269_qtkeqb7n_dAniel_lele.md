设 $V$ 为 $a_i$ 的值域。

考虑容斥，对于每个 $i$ 计算出实力值 $j$ 满足 $i\mid j$ 的选出方案数。对于每个 $j$ 均有其对应的给答案的贡献，预处理一下。

考虑如何对于每个 $i$ 计算方案数，该条件等价于所有选出的 $a_x$ 都是 $i$ 的倍数。也就是说我们要计算有多少 $a_x$ 是 $i$ 的倍数，记为 $cnt_i$，于是可以 $O(V\ln V)$ 求出符合要求的人数。

注意到我们要多测，不可能对于每个 $k_i$ 都 $O(V)$ 统计答案。然而，注意到 $\sum cnt_i=nd(V)$ 级别的，其中 $d(V)$ 为小于等于 $V$ 的所有数因子个数的最大值。也就是说我们可以 $O(nd(V))$ 预处理出每个 $k_i$ 的答案。

总复杂度 $O(v\ln v+nd(V))$，轻微卡常。

```cpp
#include <bits/stdc++.h>
#define int long long
#define add(i,j) ((i+j>=mod)?i+j-mod:i+j)
using namespace std;
int mod;
int qp(int a,int b){
	int ans=1;
	while(b){
		if(b&1) (ans*=a)%=mod;
		(a*=a)%=mod;
		b>>=1;
	}
	return ans;
}
int fac[1000005],inv[1000005];
void init(){
	fac[0]=1; for(int i=1;i<=1000000;i++) fac[i]=fac[i-1]*i%mod;
	inv[1000000]=qp(fac[1000000],mod-2); for(int i=999999;i>=0;i--) inv[i]=inv[i+1]*(i+1)%mod;
}
int C(int i,int j){
	if(i<j||i<0||j<0) return 0;
	return inv[j]*inv[i-j];
}
int f[1000005],g[1000005],cnt[1000005],ans1[1000005],ans2[1000005];
int pf[1000005],pg[1000005],tag[1000005];
signed main(){
	ios::sync_with_stdio(false);
	int n,m; cin>>n>>m>>mod;
	const int p=mod;
	f[1]=1;
	for(int i=1;i<=1000000;i++) g[i]=i;
	for(int i=1;i<=1000000;i++) for(int j=i*2;j<=1000000;j+=i) f[j]=add(f[j],p-f[i]),g[j]=add(g[j],p-g[i]);
	init();
	for(int i=1;i<=n;i++){
		int a; cin>>a; cnt[a]++;
	}
	for(int i=1;i<=1000000;i++) for(int j=i*2;j<=1000000;j+=i) cnt[i]+=cnt[j]; 
	for(int i=1;i<=1000000;i++){
		(pf[cnt[i]]+=f[i])%=p;
		(pg[cnt[i]]+=g[i])%=p;
		tag[cnt[i]]=1;
	}
	for(int i=1;i<=1000000;i++){
		if(tag[i]){
			(pf[i]*=fac[i])%=p;
			(pg[i]*=fac[i])%=p;
			for(int j=1;j<=i;j++){
				(ans1[j]+=C(i,j)%p*pf[i])%=p;
				(ans2[j]+=C(i,j)%p*pg[i])%=p;
			}
		}
	}
	while(m--){
		int t; cin>>t;
		cout<<ans1[t]<<" "<<ans2[t]<<"\n";
	}
	return 0;
}
```
