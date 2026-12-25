![](https://cdn.luogu.com.cn/upload/image_hosting/qf4ruy1g.png)

首先先批评一下出题人。

考虑对 $x$ 的长度分类讨论。设长度为 $len$。

考虑将每个数拆位。考虑 $dp_{i,j,0/1}$ 表示考虑到前 $i$ 个位置，$x^j$ 的系数是多少，且从上个乘号到现在是否选了一个位置。

转移是朴素的，具体留给读者自行推倒。（也可以见代码 `solvedp` 一部分）

问题转化为对多个 $x^j$ 求 $\sum_{i=l}^rx^j$，可以使用插值解决。

总复杂度 $O(n^2\log^2n)$ 或 $O(n^2\log n)$。

```cpp
#include <bits/stdc++.h>
#define int long long
using namespace std;
const int mod=1e9+7;
int qp(int a,int b){
	int ans=1;
	while(b){
		if(b&1) (ans*=a)%=mod;
		(a*=a)%=mod;
		b>>=1;
	}
	return ans;
}
int pl[100005],pr[100005],fac[100005],inv[100005];
int prepw[2005][2005];
int solve(int n,int k){
	if(n<=k+5){
		int ans=0;
		for(int i=1;i<=n;i++){
			(ans+=prepw[i][k])%=mod;
		}
		return ans;
	}
	pl[0]=pr[k+3]=fac[0]=1;
	for(int i=1;i<=k+2;i++) pl[i]=pl[i-1]*((n-i)%mod)%mod;
	for(int i=k+2;i>=1;i--) pr[i]=pr[i+1]*((n-i)%mod)%mod;
	int y=0,ans=0;
	for(int i=1;i<=k+2;i++){
		(y+=prepw[i][k])%=mod;
		int a=pl[i-1]*pr[i+1]%mod;
		int b=inv[i-1]*(((k-i)&1)?(mod-1):1)%mod*inv[k+2-i]%mod;
		(ans+=y*a%mod*b%mod)%=mod;
	}
	return ans;
}
string s;
int n;
int dp[2005][2005][2],pw10[2005],totn=0;
void solvedp(int len){
	memset(dp,0,sizeof(dp));
	dp[0][0][0]=1;
	for(int i=1;i<=n;i++){
		for(int j=0;j<=min(i,totn);j++){
			if(s[i]=='?'){
				(dp[i][j][0]+=dp[i-1][j][0])%=mod;
				(dp[i][j][1]+=dp[i-1][j][1]*prepw[10][len])%=mod;
				(dp[i][j+1][1]+=dp[i-1][j][0])%=mod;
				(dp[i][j][0]+=dp[i-1][j][1])%=mod;
			}
			else{
				(dp[i][j][0]+=dp[i-1][j][0])%=mod;
				(dp[i][j][1]+=dp[i-1][j][0]*(s[i]-'0'))%=mod;
				(dp[i][j][1]+=dp[i-1][j][1]*10)%=mod;
			}
		}
	}
}
int calc(int t){
	int ans=0;
	for(int i=1;i<=18;i++){
		//10^{i-1}\sim10^i-1
		solvedp(i);
		int L=pw10[i-1],R=min(pw10[i]-1,t);
		if(L>R) break;
		for(int j=0;j<=totn;j++){
			int num=(solve(R,j)+mod-solve(L-1,j))%mod;
//			cout<<dp[n][j][1]<<" "<<num<<"   ";
			(ans+=num*dp[n][j][1])%=mod;
		}
//		cout<<"\n";
	}
//	cout<<"\n";
	return ans;
}
signed main(){
//	freopen("input.in","r",stdin);
	fac[0]=1; for(int i=1;i<=2005;i++) fac[i]=fac[i-1]*i%mod;
	inv[2005]=qp(fac[2005],mod-2); for(int i=2004;i>=0;i--) inv[i]=inv[i+1]*(i+1)%mod;
	pw10[0]=1; for(int i=1;i<=18;i++) pw10[i]=pw10[i-1]*10;
	for(int i=1;i<=2000;i++){
		prepw[i][0]=1;
		for(int j=1;j<=2000;j++) prepw[i][j]=prepw[i][j-1]*i%mod;
	}
	cin>>s; n=s.size(); s=" "+s;
	for(int i=1;i<=n;i++) totn+=(s[i]=='?');
	int L,R; cin>>L>>R;
//	cout<<calc(R);
//	return 0;
	L--;
	cout<<(calc(R)+mod-calc(L))%mod;
	return 0;
}
```
