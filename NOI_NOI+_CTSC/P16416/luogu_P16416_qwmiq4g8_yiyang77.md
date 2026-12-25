学习了 zwyx 大佬的代码。

---

显然，最多填到 $n+1$，所以对于 $c_i\ge n+1$ 的人，我们可以当做它没有限制。大部分的 $t_i$ 都等于 $i$，考虑什么时候它不等于。显然，当连续一段的 $c$ 都等于 $i$ 时，它们的 $t$ 会往右移一位，而这一段后面那个数只要 $c$ 不等于 $i$ 就会填到 $i$。定义 $f_{i,j}$ 表示连续段为 $[i,j]$ 并且 $j+1$ 填到 $i$ 的贡献，所以$f_{i,j}=(a_{j+1}\times i+b_j)\times\prod\limits_{p=i}^{j}(a_p\times(p+1)+b_p)$，对于 $j=n$，没有前面哪一个乘数。

然后，考虑 dp。我们可以只填前面的连续段，其他变成空位。定义 $cnt_i$ 表示 $c=i$ 的个数，$dp_{i,j}$ 表示已经考虑到第 $i$ 个，有 $j$ 个空位的方案数。那么枚举下一个连续段的长度 $len$，$i+len$ 会成为一个空位，中间的连续段有 $A_{cnt_i}^{len}$ 个，所以 $dp_{i+len,j+1}=dp_{i+len,j+1}+dp_{i-1,j}\times f_{i,i+len}\times A_{cnt_i}^{len}$。求答案时剩余的空位随便填，即 $ans=\sum\limits_{j=0}^{n} dp_{n,j}$。

但是上面那种会算对，因为在填 $i+len$ 时我们没有排除掉 $c_{i+len}=i$ 的情况。所以，我们可以钦定 $c_{i+len}$ 填 $i$，对于 $i+len\le n$，$dp_{i+len,j}$ 需要减掉 $dp_{i-1,j}\times f_{i,i+len}\times A_{cnt_i}^{len+1}$（即把连续段长度增加 $1$）。

因为 $cnt$ 的总和为 $n$，所以复杂度为 $O(n^2)$。

```
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
const int mod=998244353,N=5010;
int n,c[N],a[N],b[N],cnt[N],fac[N],inv[N],f[N][N],dp[N][N];
inline int add(int x,int y){
	x+=y;
	if(x>=mod)x-=mod;
	if(x<0)x+=mod;
	return x;
}
inline int qpow(int x,int y){
	int res=1;
	while(y){
		if(y&1)res=1ll*res*x%mod;
		x=1ll*x*x%mod,y>>=1;
	}return res;
}
inline void init(){
	fac[0]=1;
	for(int i=1;i<=n;i++)fac[i]=1ll*fac[i-1]*i%mod;
	inv[n]=qpow(fac[n],mod-2);
	for(int i=n;i>=1;i--)inv[i-1]=1ll*inv[i]*i%mod;
}
inline int A(int x,int y){
	if(x<0||y<0||x<y)return 0;
	return 1ll*fac[x]*inv[x-y]%mod;
}
int main(){
	ios::sync_with_stdio(false);
	cin.tie(nullptr);cout.tie(nullptr);
	cin>>n;init();
	for(int i=1;i<=n;i++){
		cin>>c[i];
		if(c[i]<=n)cnt[c[i]]++;
	}
	for(int i=1;i<=n;i++)cin>>a[i];
	for(int i=1;i<=n;i++)cin>>b[i];
	for(int i=1,mul;i<=n;i++){
		mul=1;
		for(int j=i;j<=n;j++) f[i][j]=1ll*add(1ll*a[j]*i%mod,b[j])*mul%mod,mul=1ll*mul*add(1ll*a[j]*(j+1)%mod,b[j])%mod;
		f[i][n+1]=mul;
	}dp[0][0]=1;
	for(int i=1;i<=n;i++){
		for(int j=0;j<i;j++){
			for(int len=0;len<=cnt[i]&&i+len-1<=n;len++){
				if(i+len-1==n){
					dp[n][j]=add(dp[n][j],1ll*dp[i-1][j]*f[i][n+1]%mod*A(cnt[i],len)%mod);break;
				}
				dp[i+len][j]=add(dp[i+len][j],-1ll*dp[i-1][j]*f[i][i+len]%mod*A(cnt[i],len+1)%mod);
				dp[i+len][j+1]=add(dp[i+len][j+1],1ll*dp[i-1][j]*f[i][i+len]%mod*A(cnt[i],len)%mod);
			}
		}
	}
	int ans=0;
	for(int j=0;j<=n;j++)ans=add(ans,1ll*dp[n][j]*fac[j]%mod);
	cout<<ans;
	return 0;
}

```
