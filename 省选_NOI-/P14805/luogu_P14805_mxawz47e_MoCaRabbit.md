这个题比较简单，我很快就切了。

考虑枚举每个 $-\dfrac{x_i}{v_j}$ 成为中位数时的方案数。

先对所以 $(i,j)$ 按 $-\dfrac{x_i}{v_j}$ 排序，你会发现每我们直接从小倒大往后扫，需要维护一个背包，背包每次的变化量是删除一个数和加入一个数。

那么可以直接回退背包就做完了。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long 
#define double long double 
const int mod=1e9+7;
inline int power(int x,int y){
	if(y==0) return 1;
	int tot=power(x,y>>1);
	if(y&1) return tot*tot%mod*x%mod;
	else return tot*tot%mod;
} 
int n,m,a[510],d[510],dp[510],f[510],B[510],inv[510],ans;
struct node{
	int i,j;
	double x;
}P[510*510];
inline bool operator < (node x,node y){
	return x.x<y.x;
}
signed main() {
	ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
	cin>>n>>m;
	for(int i=1;i<=n;i++) cin>>a[i],a[i]=-a[i],inv[i]=power(i,mod-2);
	for(int i=1;i<=m;i++) cin>>d[i],B[i]=n;
	dp[0]=power(n,m);
	for(int i=1;i<=n;i++) for(int j=1;j<=m;j++) P[(i-1)*m+j]=(node){i,j,(double)(a[i])/d[j]};
	sort(P+1,P+n*m+1);
	for(int k=1;k<=n*m;k++){
		int u=P[k].i,v=P[k].j;
		for(int j=0;j<=m;j++) f[j]=0;
		for(int j=0;j<=m;j++) f[j]=dp[j]*inv[B[v]]%mod,dp[j+1]=(dp[j+1]-dp[j]*inv[B[v]]%mod*(n-B[v])%mod+mod)%mod;
		for(int j=0;j<=m;j++) dp[j]=f[j];//回退 (n-B[v])x+B[v] 
		B[v]--;
		ans=(ans+a[u]*power(d[v],mod-2)%mod*dp[(m+1)/2-1])%mod;
		for(int j=0;j<=m;j++) f[j]=0;
		for(int j=0;j<=m;j++) f[j]=((j>0 ? dp[j-1]*(n-B[v])%mod : 0)+dp[j]*B[v]%mod)%mod;
		for(int j=0;j<=m;j++) dp[j]=f[j];//加入 (n-B[v])x+B[v] 
	}
	cout<<ans*power(inv[n],m)%mod;
	return 0;
}
```
