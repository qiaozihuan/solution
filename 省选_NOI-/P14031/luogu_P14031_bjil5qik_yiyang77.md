赛时暴砍 $0$ 分。

---

先交换求和顺序：$\sum\limits_{T\subseteq S}\sum\limits_{p\in P}f_{T}(p)=\sum\limits_{p\in P}\sum\limits_{T\subseteq S}f_{T}(p)$，然后设 $w(p)=\prod\limits_{i\lt j,p_i\gt p_j}a_j$，表示一个排列对应的边权积，$d(p)$ 表示 $S$ 中包含的点数。因为 $T$ 有 $2^{d(p)}$ 种，所以答案变为 $\sum\limits_{p\in P}w(p)\times2^{d(p)}$。

考虑 $S$ 为空时的答案。首先，一个连通块一定是一段连续区间。设 $c_i$ 表示对于一个排列所有 $j\lt i$ 且 $p_j\gt p_i$ 的 $j$ 的个数，即以 $a_i$ 为边权的边数。所以 $w(p)=\prod\limits_{i=1}^{n}a_i^{c_i}$。因为 $i$ 前面 $p$ 比 $i$ 大的位置的个数至少为 $0$，最多为 $i-1$。所以，$c_i\in [0,i-1]$。若没有其他限制，那么设 $cnt_{i,k}=\sum\limits_{j=0}^{k}a_i^j$，用乘法分配律把答案变为 $\prod\limits_{i=1}^{n}cnt_{i,i-1}$。

现在加上限制。定义 $dp_i$ 表示考虑前 $i$ 个点，$[1,i]$ 为一个连通块时，所有方案的权值之和，要乘上每一个在 $S$ 中的点的 $2$ 因子贡献。考虑转移。设加入点 $i$ 之前第一段连通块为 $[1,j]$，那么对于 $k\in [j+1,i-1]$，$[1,j]$ 的数一定小于它，而它前面另外的数可以任意大于或不大于它，所以大于它的个数 $\in [0,k-j-1]$，位置 $k$ 的贡献为 $cnt_{k,k-j-1}$。定义 $mul_{i,j}=\prod\limits_{t=i}^{j}cnt_{t,t-i}$, 则 $[j+1,i-1]$ 中所有点的贡献为 $mul_{j+1,i-1}$。对于点 $i$，因为它会向 $[1,j]$ 中的一个点连边，而 $[j+1,i-1]$ 中的 $p$ 均小于 $[1,j]$ 中的点，所以 $i$ 一定会向 $[j+1,i-1]$ 中的所有点连边。$i$ 前面 $p$ 比 $i$ 大的有 $[i-j,i-1]$ 个。所以，$dp_i=\sum\limits_{j=1}^{i-1} dp_j\times mul_{j+1,i-1}\times (cnt_{i,i-1}-cnt_{i,i-j-1})$。求答案。考虑第一个连通块为 $[1,i]$，那么 $[i+1,n]$ 的点的 $p$ 必须大于 $[1,i]$ 中的点，$k$ 前面 $p$ 大于 $p_k$ 的点的个数为 $[0,k-i-1]$。所以，$ans=\sum\limits_{i=1}^{n}dp_i\times mul_{i+1,n}$。

```
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
const int N=5010,mod=998244353;
int n,a[N],cnt[N][N],mul[N][N],dp[N],ans;
bool in[N];
inline int add(int x,int y){
	x+=y;
	if(x>=mod)x-=mod;
	if(x<0)x+=mod;
	return x;
}
inline void work(){
	cin>>n;
	for(int i=1;i<=n;i++){
		cin>>a[i],cnt[i][0]=1;
		for(int k=1;k<=i;k++)cnt[i][k]=1ll*cnt[i][k-1]*a[i]%mod;
		for(int k=1;k<=i;k++)cnt[i][k]=add(cnt[i][k-1],cnt[i][k]);
	}
	for(int i=1;i<=n;i++){
		mul[i][i-1]=1;
		for(int k=i;k<=n;k++)mul[i][k]=1ll*mul[i][k-1]*cnt[k][k-i]%mod;
	}mul[n+1][n]=1;
	char c;
	for(int i=1;i<=n;i++)cin>>c,in[i]=c-'0';
	if(in[1])dp[1]=2;
	else dp[1]=1;
	for(int i=2;i<=n;i++){
		dp[i]=0;
		for(int j=1;j<=i-1;j++) dp[i]=add(dp[i],1ll*dp[j]*mul[j+1][i-1]%mod*add(cnt[i][i-1],mod-cnt[i][i-j-1])%mod);
		if(in[i])dp[i]=1ll*dp[i]*2%mod;
	}ans=0;
	for(int i=1;i<=n;i++)ans=add(ans,1ll*dp[i]*mul[i+1][n]%mod);
	cout<<ans<<'\n';
	return ;
}
int main(){
	ios::sync_with_stdio(false);
	cin.tie(nullptr);cout.tie(nullptr);
	int T;cin>>T;
	while(T--)work();
	return 0;
}
```
