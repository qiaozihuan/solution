# Solution

考虑 $f(x,S) = \prod_{u \in S} (x+a_u)$，它是一个关于 $x$ 的 $|S|$ 次多项式。

我们试图对于所有 $|S|=k$ 的连通块，求出 $g(x)$ 为对应 $f(x,S)$ 的和，这样带入计算 $g(|S|)$ 即可。

注意模数很小，将 $|S|$ 写成 $kU+r$ 的形式，则 $f(x,S) = \prod_{u \in S} (kU+r+a_u) = h(kU,S)$，其中 $h(x,S) = \prod_{u \in S} (x+r+a_u)$。

注意我们只需要知道 $h$ 的 $0$ 到 $V-1$ 次项的系数即可。$r$ 只有 $U$ 种取值，所以可以记录所有 $U$ 种多项式。

因此设计树形背包 $dp_{u,k,r}$ 表示以 $u$ 为根的大小为 $k$ 的连通块，以 $r$ 为偏移量的多项式的和。

考虑复杂度。注意偏移量这一维是独立的，可以最后乘上 $U$；单次多项式合并是 $O(V^2)$ 的，所以总复杂度为 $O(n^2UV^2)$。

模拟赛时候写了一个泰勒展开的方法，和它差不多，但是难理解一些。

这玩意是会被卡常的，要把取模放到循环的外面，这样常数小。

```cpp
#include<bits/stdc++.h>
#define ll long long
#define ffor(i,a,b) for(int i=(a);i<=(b);i++)
#define roff(i,a,b) for(int i=(a);i>=(b);i--)
using namespace std;
const int MAXN=2000+20;
int n,U,V,MOD,a[MAXN],sze[MAXN],fa;
struct POLY {
	ll f[6];
	ll g(ll x) {
		ll ans=0;
		roff(i,V-1,0) ans=(ans*x+f[i])%MOD;
		return ans;
	}
};
ll dp[MAXN][MAXN][6];
vector<int> G[MAXN];
POLY sum[MAXN];
void dfs(int u,int r) {
	ffor(i,1,sze[u]) ffor(j,0,V-1) dp[u][i][j]=0;
	sze[u]=1;
	dp[u][0][0]=1,dp[u][1][0]=r+a[u],dp[u][1][1]=1;
	for(auto v:G[u]) {
		dfs(v,r);
		roff(i,sze[u]+sze[v],1) {
			ffor(j,1,min(i-1,sze[v])) 
				ffor(t,0,V-1) ffor(p,0,V-1-t) dp[u][i][t+p]=(dp[u][i][t+p]+dp[u][i-j][t]*dp[v][j][p]);	
			ffor(t,0,V-1) dp[u][i][t]%=MOD;
		}
		sze[u]+=sze[v];
	}
	ffor(i,1,n) if(i%U==r) ffor(j,0,V-1) sum[i].f[j]=(sum[i].f[j]+dp[u][i][j])%MOD;
	return ;
}
signed main() {
	ios::sync_with_stdio(false),cin.tie(0),cout.tie(0);
	cin>>n>>U>>V,MOD=pow(U,V);
	ffor(i,2,n) {
		cin>>fa;
		G[fa].push_back(i);
	}
	ffor(i,1,n) cin>>a[i];
	ffor(r,0,U-1) dfs(1,r);
	int ans=0;
	ffor(i,1,n) ans=(ans+sum[i].g(i-i%U))%MOD;
	cout<<(ans%MOD+MOD)%MOD;
	return 0;
}
```
