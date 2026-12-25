考虑 dp。

首先将 $r_i$ 从小到大排序，便于后续处理。

考虑一个二维的状态定义：$f_{i,j}$ 表示当前看到第 $i$ 个磁铁，总共使用了 $j$ 个空位。

贪心地，我们认为两个相邻的磁铁越靠近越优。

考虑转移。向左、向右添加下一个磁铁都很好处理。但是我们不方便把这个状态一分为二在中间添加磁铁。

考虑加一维 $k$。令 $f_{i,j,k}$ 表示当前看到第 $i$ 个磁铁，有 $j$ 个连通块（即磁铁紧挨着尽可能靠近）使用了 $j$ 个空位。

转移：

产生一个新的连通块：$f_{i,j,k}\gets f_{i-1,j-1,k-1}$

与上一个连通块有一个端点相连：$f_{i,j,k}\gets f_{i-1,j,k-r_i}\times 2\times j(k\geq r_i)$

有两个端点相连：$f_{i,j,k}\gets f_{i-1,j+1,k-r_i\times2+1}\times (j+1)\times j(k\geq r_i\times2-1)$

```cpp
#include<bits/stdc++.h>
#define int long long
#define mod 1000000007 
using namespace std;
int n,l,ans,r[55],f[55][55][10005];
int jc[10005],inv[10005]; 
int qpow(int a,int n){
	int ans=1;
	while(n){
		if(n&1) ans*=a,ans%=mod;
		a*=a,a%=mod,n>>=1; 
	}
	return ans;
}
void init(){
	jc[0]=1;
	for(int i=1;i<=10000;i++) jc[i]=jc[i-1]*i%mod;
	for(int i=1;i<=10000;i++) inv[i]=qpow(jc[i],mod-2);
}
int C(int n,int m){
	if(n<m) return 0;
	if(n==m) return 1;
	return jc[n]*inv[m]%mod*inv[n-m]%mod;
}
signed main(){
	cin>>n>>l;
	init();
	for(int i=1;i<=n;i++) cin>>r[i];
	sort(r+1,r+n+1);
	f[0][0][0]=1;
	for(int i=1;i<=n;i++){
		for(int j=1;j<=i;j++){
			for(int k=1;k<=l;k++){
				f[i][j][k]=f[i-1][j-1][k-1];
				if(k>=r[i]) f[i][j][k]+=f[i-1][j][k-r[i]]*j%mod*2%mod,f[i][j][k]%=mod;
                if(k>=r[i]*2-1) f[i][j][k]+=f[i-1][j+1][k-r[i]*2+1]*(j+1)%mod*j%mod,f[i][j][k]%=mod;
			}
		}
	}
	for(int i=1;i<=l;i++) ans+=f[n][1][i]*C(l+n-i,n)%mod,ans%=mod;
	cout<<ans;
}
```
