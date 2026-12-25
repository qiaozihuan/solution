考虑什么情况下是符合要求的匹配。记 $x$ 为最小没地方睡觉的奶牛，$y$ 为最大空的牛棚。显然要求 $y<x$。

将奶牛大小和牛棚大小序列合并。

考虑 $dp_{i,j,0/1}$，表示看到第 $i$ 大的位置，目前有 $j$ 只奶牛待匹配，目前属于空牛棚阶段/属于跳过奶牛阶段。

考虑转移，将连续相同大小的牛棚合并成一个，如果是牛棚枚举选了 $k$ 个，从待匹配奶牛中选出 $k$ 个，然后一对一匹配。如果 $k$ 不是总相同牛棚数则 $dp$ 可以从 $0\to 1$。只有 $k$ 是总相同牛棚数才能转移 $dp_{i,j,1}$。

对于相同的奶牛转移类似。

总复杂度平方，注意开 long long 会 MLE。

```cpp
#include <bits/stdc++.h>
#define int long long
#define double long double
using namespace std;
const int mod=1e9+7;
int qp(int a,int b){
	if(b<0){
		return qp(qp(a,mod-2),-b);
	}
	int ans=1;
	while(b){
		if(b&1) (ans*=a)%=mod;
		(a*=a)%=mod;
		b>>=1;
	}
	return ans;
}
int fac[3000005],inv[3000005];
void init(){
	fac[0]=1; for(int i=1;i<=3000000;i++) fac[i]=fac[i-1]*i%mod;
	inv[3000000]=qp(fac[3000000],mod-2); for(int i=2999999;i>=0;i--) inv[i]=inv[i+1]*(i+1)%mod;
}
int C(int i,int j){
	if(i<0||j<0||i<j) return 0;
	return fac[i]*inv[j]%mod*inv[i-j]%mod;
}
struct node{
	int pos,tp;
}f[6005];
bool cmp(node x,node y){
	if(x.pos!=y.pos) return x.pos<y.pos;
	return x.tp<y.tp;
}
signed dp[6005][3005][2];
signed main(){
	init();
	int n; cin>>n;
	for(int i=1;i<=n;i++){
		int a; cin>>a;
		f[i].pos=a,f[i].tp=1;
	}
	for(int i=1;i<=n;i++){
		int a; cin>>a;
		f[i+n].pos=a,f[i+n].tp=2;
	}
	sort(f+1,f+2*n+1,cmp);
	dp[0][0][0]=dp[0][0][1]=1;
	for(int i=1;i<=2*n;i++){
		int j=i;
		while(f[j+1].pos==f[i].pos&&f[j+1].tp==f[i].tp) j++;
		if(f[i].tp==2){
			for(int k=0;k<=n;k++){
				for(int l=0;l<min(j-i+1,k+1);l++){
					(dp[j][k-l][0]+=1ll*dp[i-1][k][0]*C(j-i+1,l)%mod*C(k,l)%mod*fac[l]%mod)%=mod;
					(dp[j][k-l][1]+=1ll*dp[i-1][k][0]*C(j-i+1,l)%mod*C(k,l)%mod*fac[l]%mod)%=mod;
				}
				if(k>=(j-i+1)){
					(dp[j][k-(j-i+1)][0]+=1ll*dp[i-1][k][0]*C(k,j-i+1)%mod*fac[j-i+1]%mod)%=mod;
					(dp[j][k-(j-i+1)][1]+=1ll*dp[i-1][k][1]*C(k,j-i+1)%mod*fac[j-i+1]%mod)%=mod;
				}
			}
		}
		else{
			for(int k=0;k<=n;k++){
				for(int l=0;l<j-i+1;l++){
					(dp[j][k+l][1]+=1ll*dp[i-1][k][1]*C(j-i+1,l)%mod)%=mod;
				}
				(dp[j][k+j-i+1][0]+=1ll*dp[i-1][k][0])%=mod;
				(dp[j][k+j-i+1][1]+=1ll*dp[i-1][k][1])%=mod;
			}
		}
		i=j;
	}
	cout<<dp[2*n][0][1];
	return 0;
}
```
