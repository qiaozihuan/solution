介绍一种比较劣的做法。

不妨将 $n$ 根木条上涂防水剂的连续段视作 $n$ 条线段。设 $dp_{i,j}$ 表示考虑前 $i$ 条线段，第 $i$ 条线段的右端点为 $j$ 的方案数。

考虑枚举第 $i$ 条线段的右端点 $j$ 和第 $i-1$ 条线段的右端点 $k$ 进行转移。

若 $k \leq j$，易得，转移式为 $dp_{i,j}=dp_{i,j}+dp_{i-1,k}\times k$，因为只需要当前线段的左端点 $l$ 满足 $1\leq l\leq k$，因此 $l$ 有 $k$ 种选择。可以设前缀和为 $sum1_{i,j}={\sum\limits_{k=1}^{j} dp_{i,k}\times k}$，则 $dp_{i,j}=dp_{i,j}+sum1_{i-1,j}$，即可实现 $O(1)$ 转移。

若 $k>j$，此种情况较为复杂，因为还要考虑第 $i-1$ 条线段的左端点要小于等于 $j$。不妨假设 $dp_{i-1,k}$ 是由 $dp_{i-2,g}$ 转移而来。

若 $g>k$，可知此时 $dp_{i-1,k}$ 的方案数为 $dp_{i-1,k}-sum1_{i-2,k}$ ，第 $i-1$ 条线段的左端点可以任选，有 $k$ 种选择。但是有左端点要小于等于 $j$ 的限制，方案数应该要为 $(dp_{i-1,k}-sum1_{i-2,k})\times inv_k\times j$，这里的 $inv_k$ 表示 $k$ 在模 $p$ 意义下的逆元。因此 $dp_{i,j}=dp_{i,j}+(dp_{i-1,k}-sum1_{i-2,k})\times inv_k\times j ^2$，这里还乘了一个 $j$，是因为当前线段的左端点可以任选。可以设前缀和数组 $sum2_{i,j}=\sum\limits_{k=1}^{j} (dp_{i,k}-sum1_{i-1,k})\times inv_k$，则 $dp_{i,j}=dp_{i,j}+(sum2_{i-1,m}-sum2_{i-1,j})\times j^2$，即可实现 $O(1)$ 转移。

若 $j<g\leq k$，可知此时 $dp_{i-1,k}$ 的方案数为 $\sum\limits_{g=j+1}^{k} dp_{i-2,g}\times g$，也就是 $sum1_{i-2,k}-sum1_{i-2,j}$。但是这样转移只保证了第 $i-1$ 条线段的左端点小于等于 $g$，而没有保证其小于等于 $j$，此时 $dp_{i-1,k}$ 的合法方案数应该是 $\sum\limits_{g=j+1}^{k} dp_{i-2,g}\times j$，所以 $dp_{i,j}=dp_{i,j}+\sum\limits_{g=j+1}^{k} dp_{i-2,g}\times j\times j$。设 $sum4_{i,j}=\sum\limits_{k=1}^{j}dp_{i,k}$，则 $dp_{i,j}=dp_{i,j}+(sum4_{i-2,k}-sum4_{i-2,j})\times j^2$。再设 $sum3_{i,j}=\sum\limits_{k=1}^{j}sum4_{i,k}$，则 $dp_{i,j}=dp_{i,j}+(sum3_{i-2,m}-sum3_{i-2,j}-(m-j)\times sum4_{i-2,j})\times j^2$，即可实现 $O(1)$ 转移。

若 $g\leq j$，可知此时 $dp_{i-1,k}$ 的方案数为 $sum1_{i-2,j}$，并且第 $i-1$ 条线段的左端点一定也小于等于 $j$，所以可以直接转移，$dp_{i,j}=dp_{i,j}+sum1_{i-2,j}\times j$，可以发现与 $k$ 无关。因此 $dp_{i,j}=dp_{i,j}+sum1_{i-2,j}\times j\times (m-j)$，$O(1)$。

到这里这道就做完了。这是我们今天模拟赛的 T1，然后我成功的从 $100$ 分 MLE 到了 $0$ 分。为了减少空间，我将 $sum4$ 去掉，直接在 $dp$ 上做前缀和，并全部使用滚动数组，且此种做法不能开 long long，开了会炸得很厉害，所以此种做法非常劣。

code：
```cpp
#include<bits/stdc++.h>
using namespace std;

const int inf=10000000;

int n,m,mod,ans;

int fac[inf+5],inv[inf+5];

int sum1[3][inf+5],sum2[3][inf+5],sum3[3][inf+5],dp[3][inf+5];

inline int id(int x){return (x%3+3)%3;}

inline int ksm(int base,int Rana){
	int res=1;
	while(Rana>0){
		if(Rana&1)res=res*1ll*base%mod;
		Rana>>=1,base=base*1ll*base%mod;
	}
	return res;
}

inline int read(){
	register int x(0),t(0);
	static char ch=getchar();
	while(!isdigit(ch)){t|=(ch=='-'),ch=getchar();}
	while(isdigit(ch)){x=(x<<1)+(x<<3)+(ch^48),ch=getchar();}
	return t?-x:x;
}

signed main(){
//	freopen("a.in","r",stdin);
//	freopen("a.out","w",stdout);
	
	n=read(),m=read(),mod=read();
	fac[0]=1;
	for(int i=1;i<=m;i++){
		fac[i]=1ll*fac[i-1]*i%mod;
	}
	inv[m]=ksm(fac[m],mod-2);
	for(int i=m-1;i>=0;i--){
		inv[i]=1ll*inv[i+1]*(i+1)%mod;
	}
	for(int i=1;i<=m;i++){
		inv[i]=1ll*inv[i]*fac[i-1]%mod;
	}
	for(int i=1;i<=m;i++){
		dp[id(1)][i]=i;
		sum1[id(1)][i]=(sum1[id(1)][i-1]+1ll*dp[id(1)][i]*i%mod)%mod;
		dp[id(1)][i]=(dp[id(1)][i-1]+dp[id(1)][i])%mod;
		sum3[id(1)][i]=(sum3[id(1)][i-1]+dp[id(1)][i])%mod;
	}
	for(int i=1;i<=m;i++){
		dp[id(2)][i]=(sum1[id(1)][i]+1ll*i*i%mod*(m-i))*1ll%mod;
		sum1[id(2)][i]=(sum1[id(2)][i-1]+1ll*dp[id(2)][i]*i%mod)%mod;
		sum2[id(2)][i]=(1ll*(dp[id(2)][i]+mod-sum1[id(1)][i])%mod*inv[i]%mod+sum2[id(2)][i-1])%mod;	
		dp[id(2)][i]=(dp[id(2)][i-1]+dp[id(2)][i])%mod;
		sum3[id(2)][i]=(sum3[id(2)][i-1]+dp[id(2)][i])%mod;
	}
	for(int i=3;i<=n;i++){
		for(int j=1;j<=m;j++){	
			(dp[id(i)][j]=sum1[id(i-1)][j])%=mod;
			(dp[id(i)][j]+=1ll*(sum2[id(i-1)][m]+mod-sum2[id(i-1)][j])%mod*j%mod*j%mod)%=mod;
			(dp[id(i)][j]+=1ll*sum1[id(i-2)][j]*(m-j)%mod*j%mod)%=mod;
			(dp[id(i)][j]+=1ll*((sum3[id(i-2)][m]+mod-sum3[id(i-2)][j])%mod+mod-1ll*dp[id(i-2)][j]*(m-j)%mod)%mod*j%mod*j%mod)%=mod;
			sum1[id(i)][j]=(1ll*dp[id(i)][j]*j%mod+1ll*sum1[id(i)][j-1])%mod;
			sum2[id(i)][j]=(1ll*(dp[id(i)][j]+mod-sum1[id(i-1)][j])%mod*inv[j]%mod+sum2[id(i)][j-1])%mod;	
			dp[id(i)][j]=(dp[id(i)][j]+dp[id(i)][j-1])%mod;	
			sum3[id(i)][j]=(dp[id(i)][j]+sum3[id(i)][j-1])%mod;
		}
	}
	cout<<dp[id(n)][m];
	
	return 0;
}
```
