一道还是比较简单的树形 dp。

#### 思路分析


发现 $f(u,v)$ 形如 $p$ 到 $v$ 中间边权和的最小值，要求 $p\mid d(u,v)$，考虑树形 dp。

具体地，我们设 $dp_{u,i}$ 为离 $u$ 距离模 $p$ 为 $i$ 的点 $f(u,v)$ 的最小值，但发现较难转移，考虑增加一个数组 $f$，其中 $f_{u,i}$ 表示 $u$ 到 离 $u$ 距离模 $p$ 为 $i$ 的点 $v$ 这段路程全不取边权和的最小值，容易发现其要么为 $0$ 要么为 $+\inf$。

考虑转移，$f$ 是易的，枚举所有子节点直接转移即可，方程如下：

$$f_{u,i}=\min(f_{v,(i+1) \bmod P})$$


考虑转移 $dp$，有朴素转移相似与 $f$，如下：

$$dp_{u,i}=\min(dp_{v,(i+1)\bmod P}+w(u,v))$$


还有一种情况即 $u$ 到模 $p$ 为 $0$ 的点不取其中边，转移如下：

$$dp_{u,0}=\min(dp_{u,0},f_{u,0})$$。

然后当 $u \isin S$ 时 $dp_{u,0}$ 和 $f_{u,0}$ 初始值为 $0$，否则均为 $+\inf$。

换根较简单，分为从父节点转移和从兄弟节点转移两种情况，其中从兄弟节点转移时 $i+1$ 变为 $i+2$，还要考虑兄弟节点到父节点这条边不取的情况，维护最小和次小即可。

时间复杂度为 $\mathcal{O}(np)$。

#### 完整代码

```cpp
#include<bits/stdc++.h>
using namespace std;
#define lli long long
#define db long double
#define ull unsigned long long
#define F(i,k,n) for (int i=k;i<=n;i++)
#define R(i,k,n) for (int i=k;i>=n;i--)
#define pu push_back
#define mpr make_pair
#define ins insert
#define lowb(x) (x&(-x))
#define ls(p) (p<<1)
#define rs(p) (p<<1|1)
#define mes(a,b) memset(a,b,sizeof a)
const int N=1e5+10;
const int M=110;
const int K=21;
const int inf=1e9;
struct edge{
	int to,w;
};
int dp[N][M],f[N][M];
int gdp[N][M],gf[N][M];
int fa[N][M],sw[N];
vector<edge>T[N],T2[N];
int n,m,P,a,b,c;
bool s[N];
void dfs(int u,int p){
	if (s[u]) dp[u][0]=f[u][0]=0;
	F(i,0,(int)T[u].size()-1){
		int v=T[u][i].to;
		if (v==p) continue;
		dfs(v,u);
	}
	F(i,0,(int)T[u].size()-1){
		int v=T[u][i].to;
		if (v==p) continue;
		F(j,0,P-1){
			f[u][j]=min(f[u][j],f[v][(j+1)%P]);
			dp[u][j]=min(dp[u][j],dp[v][(j+1)%P]+T[u][i].w);
		}
		dp[u][0]=min(dp[u][0],f[u][0]);
	}
}
void DP(int u,int p){  
	if (s[u]) gdp[u][0]=min(gdp[u][0],0),gf[u][0]=min(gf[u][0],0);
	int k1dp[M],k1f[M],k2dp[M],k2f[M];
	memset(k1dp,0x3f,sizeof k1dp);
	memset(k1f,0x3f,sizeof k1f);
	memset(k2dp,0x3f,sizeof k2dp);
	memset(k2f,0x3f,sizeof k2f);
	F(i,0,(int)T[u].size()-1){
		int v=T[u][i].to;
		if (v==p) continue;
		F(j,0,P-1){
			if (dp[v][(j+2)%P]+T[u][i].w<=k1dp[j]){
				k2dp[j]=k1dp[j];
				k1dp[j]=dp[v][(j+2)%P]+T[u][i].w;
			}
			else if (dp[v][(j+2)%P]+T[u][i].w<=k2dp[j]){
				k2dp[j]=dp[v][(j+2)%P]+T[u][i].w;
			}
			if (f[v][(j+2)%P]<=k1f[j]){
				k2f[j]=k1f[j];
				k1f[j]=f[v][(j+2)%P];
			}
			else if (f[v][(j+2)%P]<=k2f[j]){
				k2f[j]=f[v][(j+2)%P];
			}
		}
	}
	F(i,0,(int)T[u].size()-1){
		int v=T[u][i].to;
		if (v==p) continue;
		F(j,0,P-1){
			if (dp[v][(j+2)%P]+T[u][i].w==k1dp[j]){
				gdp[v][j]=k2dp[j]+T[u][i].w;
			}
			else gdp[v][j]=k1dp[j]+T[u][i].w;
			if (f[v][(j+2)%P]==k1f[j]){
				gf[v][j]=k2f[j];
				if (j==P-1) gdp[v][j]=min(gdp[v][j],k2f[j]+T[u][i].w);
			}
			else{
				gf[v][j]=k1f[j];
				if (j==P-1) gdp[v][j]=min(gdp[v][j],k1f[j]+T[u][i].w);
			} 
		}
		F(j,0,P-1){
			gf[v][j]=min(gf[v][j],gf[u][(j+1)%P]);
			gdp[v][j]=min(gdp[v][j],gdp[u][(j+1)%P]+T[u][i].w);
		}
		gdp[v][0]=min(gdp[v][0],gf[v][0]);
		DP(v,u);
	}
}
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0);
	cin>>n>>m>>P;
	F(i,1,n-1){
		cin>>a>>b>>c;
		T[a].pu({b,c});
		T[b].pu({a,c});
	}
	F(i,1,m) cin>>a,s[a]=1;
	memset(dp,0x3f,sizeof dp);
	memset(f,0x3f,sizeof f);
	memset(gdp,0x3f,sizeof gdp);
	memset(gf,0x3f,sizeof gf);
	int ans=0;
	dfs(1,0);
	DP(1,0);
	F(i,1,n){
		int res=inf;
		F(j,0,P-1){
//			cout<<dp[i][j]<<" "<<gdp[i][j]<<' '<<i<<' '<<j<<'\n';
			res=min(res,min(dp[i][j],gdp[i][j]));
		}
//		cout<<i<<' '<<res<<'\n';
		ans^=abs(res);
	}
	cout<<ans;
	return 0;
}
```
