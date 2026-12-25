发现 
$$g_i=\sum_{[a_1,a_2\cdots a_k],\prod a=i}\prod_{j=1}^k f_{a_j}$$
也就是 $g_i$ 是将 $i$ 分成 $k$ 个乘起来为 $i$ 的数，并将对应位置的 $f$ 乘起来之和。

由于 $k$ 很大，会拆分出来大量无用的 $1$，考虑进行动态规划把 $1$ 去掉：
$$dp_{i,j}=\sum_{[a_1,a_2\cdots a_j],\prod a=i,\min a>1}\prod_{k=1}^j f_{a_k}$$

转移式是
$$dp_{i,j}=\sum_{k|i}dp_{\frac{i}{k},j-1}\cdot f_k$$
由于限制了 $\min a>1$，所以状态数为 $O(n\log n)$，复杂度为小常数的 $O(n\log^2 n)$。

再把 $1$ 补回去：
$$g_i=\sum_{j=1} dp_{i,j}\cdot C_k^j$$

因为 $dp_{i,1}=f_i$，所以：
$$g_i=kf_i+\sum_{j=2} dp_{i,j}\cdot C_k^j$$

所以
$$f_i=\frac{1}{k}(g_i-\sum_{j=2} dp_{i,j}\cdot C_k^j)$$

注意求出 $f_i$ 后还要更新 $dp_{i,1}$。

先预处理 $C_k^i$，再从 $1$ 到 $n$ 依次求解 $f_i$ 就完成了这道题。

代码：
```cpp
#include<bits/stdc++.h> 
#define ll long long
#define M 998244353
using namespace std;
int dp[100010][150];
ll g[100010],f[100010];
int yl[150];//存储所有因数 
ll zh[150];//组合数
int n,k;
int yc;
ll ksm(ll x,ll y){//快速幂 
	ll res=1;
	while(y){
		if(y&1){
			res=res*x%M;
		}
		x=x*x%M;
		y>>=1;
	}
	return res;
}
ll inv(ll x){//逆元 
	return ksm(x,M-2);
}
int main(){
	scanf("%d%d",&n,&k); 
	for(int i=1;i<=n;i++) scanf("%lld",&g[i]);
	for(int i=0;i<=130&&i<=k;i++){//预处理组合数 
		zh[i]=1;
		for(int j=0;j<i;j++) zh[i]=zh[i]*(k-j)%M;
		for(int j=1;j<=i;j++) zh[i]=zh[i]*inv(j)%M;
	}
	f[1]=1;
	ll invk=inv(k);
	for(int i=2;i<=n;i++){
		yc=0;
		for(int j=2;j*j<=i;j++){//求出i的所有因数 
			if(i%j==0){
				yl[++yc]=j;
				if(j*j!=i) yl[++yc]=i/j;
			}
		}
		for(int j=2;;j++){//由于没有求出f[i]，所以不用求dp[i][1] 
			for(int k=1;k<=yc;k++) dp[i][j]=(dp[i][j]+f[yl[k]]*dp[i/yl[k]][j-1])%M;
			if(dp[i][j]==0) break;//小优化 
		}
		ll tmp=0;
		for(int j=2;;j++){
			tmp=(tmp+dp[i][j]*zh[j])%M;
			if(dp[i][j]==0) break;
		}
		f[i]=(g[i]+M-tmp)*invk%M;
		dp[i][1]=(dp[i][1]+f[i])%M;
	}
	for(int i=1;i<=n;i++) printf("%lld ",f[i]);
	printf("\n");
	return 0;
}
```

记录：https://www.luogu.com.cn/record/261286918
