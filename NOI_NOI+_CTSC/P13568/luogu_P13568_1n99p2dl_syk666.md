考虑 $\varphi(x) $ 的计算方式：

$$\varphi(x)=x\prod_{p_i \in Prime}(1-\frac{1}{p_i})$$

那么一个数**新添加**进来，考虑它的影响：

如果它有前面集合未出现过的质因子，那么显然连乘后面那一段要新增加东西；否则只需要修改前面的 $x$ 部分即可。

记录 $dp[s]$ 为当前质因数出现过为 $s$ 的答案，那么把 $3000$ 以内的质因数全部状压？答案是否定的。

注意到一个数 $>\sqrt n$ 的质因子只有一个，我们把那一段集中考虑。即就像在 $S$ 后多加了一位，那么集中考虑这段数即可。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long 
const int mod=998244353;
const int N=6005;
int n;
int a[N],b[N],c[N];
int p[N]={2,3,5,7,11,13,17,19,23,29,31,37,41,43,47,53};

int dp0[1<<17],dp1[1<<17];
int MUL[N];
int fpow(int a,int b){
	int res=1;
	while(b){
		if(b&1) res=res*a%mod;
		b>>=1;
		a=a*a%mod;
	}
	return res;
}
int mul(int p){
	if(p==1) return 1;
	return (p-1)*fpow(p,mod-2)%mod;
}
void solve(){
	scanf("%lld",&n);
	for(int i=1;i<=n;i++){
		scanf("%lld",&a[i]);
		b[i]=a[i];
		for(int j=0;j<16;j++){
			while((b[i]%p[j])==0) b[i]/=p[j],c[i]|=(1<<j);
		}
	}
	for(int i=1;i<=3000;i++) MUL[i]=mul(i);
	
	for(int i=1;i<=n;i++)
		for(int j=1;j<n;j++)
			if(b[j]>b[j+1])	
				swap(b[j],b[j+1]),swap(a[j],a[j+1]),swap(c[j],c[j+1]);
	
	dp0[0]=1;
	for(int i=1;i<=n;i++){
		if(b[i]!=b[i-1]){
			for(int s=0;s<(1<<16);s++) dp0[s]=(dp0[s]+dp1[s])%mod,dp1[s]=0;
		}
		for(int s=(1<<16)-1;s>=0;s--){
			dp1[s|c[i]]=(dp1[s|c[i]]+(dp0[s]*MUL[b[i]]%mod+dp1[s])%mod*a[i]%mod)%mod;
		}
	}
	
	int res=0;
	for(int s=0;s<(1<<16);s++){
		dp0[s]=(dp0[s]+dp1[s])%mod;
//		cout<<"s="<<s<<"  f="<<dp0[s]<<endl;
		for(int j=0;j<16;j++){
			if(s&(1<<j)) dp0[s]=dp0[s]*MUL[p[j]]%mod;
		}
		res=(res+dp0[s])%mod;
	}
	cout<<res<<endl;
}
signed main(){
	solve();
	return 0;
}

```
