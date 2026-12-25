# Solution

考虑直接对每个 $u$ 计算使他排名为 $rnk$ 的拓扑序个数。

很容易发现，我们要考虑 $1 \to u$ 路径上所有点外挂的情况。

设 $dp_{u,i}$ 表示，不考虑 $u$ 子树以内的拓扑序的情况，$u$ 排在第 $i$ 位的方案数。

> 注意，我们这里维护的是所有不在 $u$ 子树内的节点的相对拓扑序。

当 $u$ 往 $u$ 的儿子 $v$ 转移时，考虑把 $v$ 的兄弟节点加在 $u$ 的拓扑序后面，并且考虑这些兄弟节点的顺序。

容易发现，假设 $v$ 的排名为 $r$，所有 $u$ 的排名 $<r$ 的状态都可以转移过来，而且系数都一样。所以可以使用后缀优化 DP 优化转移即可。

复杂度 $O(n^2)$。

```cpp
#include<bits/stdc++.h>
#define int long long
#define ffor(i,a,b) for(int i=(a);i<=(b);i++)
#define roff(i,a,b) for(int i=(a);i>=(b);i--)
using namespace std;
const int MAXN=5000+10,MOD=1e9+7;
int n,sze[MAXN],b[MAXN],frac[MAXN],inv[MAXN],tcnt[MAXN];
vector<int> G[MAXN];
int qpow(int base,int p) {
	int ans=1;
	while(p) {
		if(p&1) ans=ans*base%MOD;
		base=base*base%MOD,p>>=1;
	}
	return ans;
}
void dfs1(int u) {
	tcnt[u]=1,sze[u]=1;
	for(auto v:G[u]) dfs1(v),sze[u]+=sze[v],tcnt[u]=tcnt[u]*tcnt[v]%MOD*inv[sze[v]]%MOD;
	tcnt[u]=tcnt[u]*frac[sze[u]-1]%MOD;
	return ;
}
int dp[MAXN][MAXN];
int C(int u,int d) {
	return frac[d]*inv[u]%MOD*inv[d-u]%MOD;	
}
void dfs2(int u) {
	int mul=1;
	for(auto v:G[u]) mul=mul*tcnt[v]%MOD*inv[sze[v]]%MOD;
	for(auto v:G[u]) {
		int insv=qpow(tcnt[v]*inv[sze[v]]%MOD,MOD-2);
		ffor(r,1,n-sze[u]+1) dp[v][r+1]=(dp[v][r+1]+dp[u][r]*mul%MOD*insv%MOD*frac[sze[u]-sze[v]-1]%MOD*C(sze[u]-sze[v]-1,n-sze[u]+1-r+sze[u]-sze[v]-1))%MOD;	
	}
	for(auto v:G[u]) ffor(r,1,n-sze[v]+1) dp[v][r]=(dp[v][r]+dp[v][r-1])%MOD;
	for(auto v:G[u]) dfs2(v);
	return ;
}
signed main() {
	ios::sync_with_stdio(false),cin.tie(0),cout.tie(0);
	cin>>n,frac[0]=1;
	ffor(i,1,n) frac[i]=frac[i-1]*i%MOD;
	inv[n]=qpow(frac[n],MOD-2);
	roff(i,n-1,0) inv[i]=inv[i+1]*(i+1)%MOD;
	ffor(i,2,n) {int f;cin>>f,G[f].push_back(i);}
	ffor(i,1,n) cin>>b[i];
	dfs1(1);
	dp[1][1]=1;
	dfs2(1);
	ffor(i,1,n) {
		int ans=0;
		ffor(j,1,n-sze[i]+1) {
			int cnt=dp[i][j]*tcnt[i]%MOD*C(sze[i]-1,n-j)%MOD;
			ans=(ans+cnt*b[j])%MOD;
		}
		cout<<ans<<' ';
	}
	return 0;
}
```
