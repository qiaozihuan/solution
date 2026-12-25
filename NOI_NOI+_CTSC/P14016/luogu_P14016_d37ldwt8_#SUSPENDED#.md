## 思路
题意简单，思路难。

首先需要知道一个结论：树的拓扑排序的个数为 $\frac{n!}{\prod siz_i}$。

定义 $f_u$ 表示子树的拓扑序个数，可以在预处理 size 的时候同时求出来。

设 $dp_{i,j}$ 表示 $i$ 在第 $j$ 位时的个数，已经将子树 $v$ 之外的点全部排好的方案。

有 $dp_{u,x} \to dp_{v,y}$，设除了子树 $v$ 外的 $u$ 子树的拓扑序为 $tmp$，则需要在 $n-x-siz_v$ 个空位放置 $siz_u-siz_v-1$ 个点，贡献为 $tmp \cdot C_{n-x-siz_v}^{siz_u-siz_v-1}$。

直接枚举 $x,y$ 会超时，发现选择什么 $x$ 并不重要，因此可以用前缀和优化，得到以下式子：$dp_{v,i}=dp_{u,i-1}\cdot tmp \cdot C_{n-i-siz_v+1}^{siz_u-siz_v-1},dp_{v,i}=dp_{v,i}+dp_{v,i+1}$。

现在对于每个 $dp_{i,i}$ 要算上子树 $i$ 的贡献，首先是拓扑序个数 $f_i$，其次是选择位置，需要在 $n-i$ 个位置里面选 $siz_i-1$ 个，因此答案为 $dp_{i,i} \cdot f_i \cdot C_{n-i}^{siz_i-1}$。
## 代码
```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
typedef pair<int,int> PII;
const int N=5010,M=4e5+10;
const int INF=1e18;
const int mod=998244353;
int n,fac[N],invfac[N],siz[N],mul[N],f[N],dp[N][N];
vector<int> adj[N];
int qpow(int a,int b){
	int ans=1;
	for(;b;b>>=1){
		if(b&1)ans=ans*a%mod;
		a=a*a%mod;
	}
	return ans;
}
void init(){
	fac[0]=1;
	for(int i=1;i<=n;i++)fac[i]=fac[i-1]*i%mod;
	invfac[n]=qpow(fac[n],mod-2);
	for(int i=n-1;i>=0;i--)invfac[i]=invfac[i+1]*(i+1)%mod;
}
int C(int n,int m){
	if(n<m)return 0;
	return fac[n]*invfac[m]%mod*invfac[n-m]%mod;
}
void dfs(int u){
	siz[u]=f[u]=mul[u]=1;
	for(auto v:adj[u]){
		dfs(v);
		siz[u]+=siz[v];
		mul[u]=mul[u]*mul[v]%mod;
	}
	mul[u]=mul[u]*siz[u]%mod;
	f[u]=fac[siz[u]]*qpow(mul[u],mod-2)%mod;
}
void dfs1(int u){
	for(auto v:adj[u]){
		int tmp=f[u]*mul[v]%mod*siz[u]%mod*qpow(siz[u]-siz[v],mod-2)%mod*invfac[siz[u]]%mod*fac[siz[u]-siz[v]]%mod;
		for(int i=1;i<=n;i++){
			dp[v][i]=dp[u][i-1]*tmp%mod*C(n-i+1-siz[v],siz[u]-siz[v]-1)%mod;
			dp[v][i]+=dp[v][i-1];
			dp[v][i]%=mod;
		}
		dfs1(v);
	}
}
void solve(){
	cin>>n;init();
	for(int i=2;i<=n;i++){
		int x;
		cin>>x;
		adj[x].push_back(i);
	}
	dp[1][1]=1;
	dfs(1);dfs1(1);
	for(int i=1;i<=n;i++){
		dp[i][i]=dp[i][i]*f[i]%mod*C(n-i,siz[i]-1)%mod;
		cout<<dp[i][i]<<" \n"[i==n];
	}
}
signed main(){
    int T=1;
    while(T--)solve();
    return 0;
}
```
