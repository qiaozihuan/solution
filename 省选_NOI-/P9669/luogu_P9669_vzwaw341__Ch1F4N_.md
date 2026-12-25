谢邀，人在考场，转移写反，老师不给大样例，顺利爆炸。

考虑这样一个状态 $dp_{u,k}$ 表示点 $u$ 的 DFS 序为 $k$ 并且 **不考虑其子树内的 DFS 序** 的方案数。

有转移方程 $dp_{u,k} = \sum dp_{fa_u,k-l} \times w_l$。

其中 $w_l$ 表示是一个以子树大小为物品大小的计数背包，但是注意到求关于点 $v$ 的背包时需要把其自己的贡献减去，一个小小的问题是这么做是 $O(n^4)$ 的，过不去，怎么办？

不难发现我们其实只要先把所有物品拿进来做背包再分别把某个物品删除或者拿回来即可，回退背包可以胜任，复杂度是 $O(n^3)$ 的，可以通过。

注意预处理阶乘和逆元，记得取模。

```cpp
/*
dp[u][k] 点 u 是第 k 个被访问到的方案数
count[u] 遍历以 u 为根的整个子树的方案数 
*/ 
#include<bits/stdc++.h>
#define int long long
#define mod 998244353
using namespace std;
const int maxn = 510;
int qpow(int a,int b){
	if(b==0) return 1;
	if(b==1) return a%mod;
	int res=qpow(a,b/2);
	res=(res*res)%mod;
	if(b%2==1) res=(res*a)%mod;
	return res;
}
int dp[maxn][maxn],sz[maxn],Cnt[maxn],fac[maxn],inv[maxn],n,Sum[maxn];
vector<int> edge[maxn];
inline void dfs(int u,int fa){
	sz[u]=Cnt[u]=1;
	int val=1,sum=1;
	for(int v:edge[u]){
		if(v==fa) continue;
		val=(val*sum)%mod;
		sum++;
		dfs(v,u);
		Cnt[u]=(Cnt[u]*Cnt[v])%mod;
		sz[u]+=sz[v];
	}  
	Cnt[u]=(Cnt[u]*val)%mod;
}
int cnt[maxn][maxn];
inline void DP(int u,int fa){
	memset(cnt,0,sizeof(cnt));
	cnt[1][0]=fac[edge[u].size()-2];
	for(int son:edge[u]){
		if(son==fa) continue;
		for(int i=sz[u]-sz[son];i>=0;i--){
			for(int j=1;j<edge[u].size();j++){
				cnt[i+sz[son]][j]=(cnt[i+sz[son]][j]+((cnt[i][j-1]*inv[edge[u].size()-1-j]%mod)*j%mod))%mod;	
			}	
		}		
	}
	for(int v:edge[u]){
		if(v==fa) continue;
		memset(Sum,0,sizeof(Sum));
		int d=1;
		for(int son:edge[u]){
			if(son==v||son==fa) continue;
			d=(d*Cnt[son])%mod;
		}
		int son=v;
		for(int i=0;i<=sz[u]-sz[son];i++){
			for(int j=1;j<=edge[u].size()-1;j++){
				cnt[i+sz[son]][j]=(cnt[i+sz[son]][j]+mod-((cnt[i][j-1]*inv[edge[u].size()-1-j]%mod)*j%mod))%mod;	
			}	
		}	
		for(int i=0;i<=n;i++){
			for(int j=0;j<=n;j++) Sum[i]=(Sum[i]+cnt[i][j])%mod;
		}
		for(int i=0;i<=n;i++){
			for(int j=0;j<=n;j++){
				if(i+j<=n){
					dp[v][i+j]=(dp[v][i+j]+(dp[u][i]*Sum[j])%mod)%mod;
				}
			}
		}
		for(int i=0;i<=n;i++) dp[v][i]=(dp[v][i]*d)%mod;
		for(int i=sz[u]-sz[son];i>=0;i--){
			for(int j=1;j<edge[u].size();j++){
				cnt[i+sz[son]][j]=(cnt[i+sz[son]][j]+((cnt[i][j-1]*inv[edge[u].size()-1-j]%mod)*j%mod))%mod;	
			}	
		}	
	}
	for(int v:edge[u]){
		if(v!=fa) DP(v,u);
	}
	return ;
}
signed main(){
	//freopen("T3.in","r",stdin);
	//freopen("T3.out","w",stdout);
	ios::sync_with_stdio(0);
	cin.tie(0);
	cout.tie(0);
	cin>>n;
	fac[0]=1;
	for(int i=1;i<=n;i++) inv[i]=qpow(i,mod-2),fac[i]=(fac[i-1]*i)%mod;
	for(int i=1;i<n;i++){
		int u,v;
		cin>>u>>v;
		edge[u].push_back(v);
		edge[v].push_back(u);
	}
	edge[1].push_back(0);
	dfs(1,0);
	dp[1][1]=1;
	DP(1,0);
	for(int i=1;i<=n;i++){
		for(int j=1;j<=n;j++){
			cout<<(dp[i][j]*Cnt[i])%mod<<' ';
		}
		cout<<'\n';
	}
	return 0;
}
/*
5 
1 2 
1 3 
3 4 
3 5
*/
```
