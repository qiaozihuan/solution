# Solution

所以背包问题怎么做？

有关“树上连通块”的背包问题有两种常见套路：树上背包 $\rm DP$，拍成 $\rm DFS$ 序之后 $\rm DP$。

具体的，如果我们点 $u$（$\rm DFS$ 序为 $t$）已经取了一个数，我们可以选择进入 $u$ 的子树，即 $t \leftarrow t+1$；如果我们打算跳过 $u$ 的子树，则 $t \leftarrow t+ \text{sze}_u$。本题在此基础上使用单调队列优化多重背包。

不过这个做法有一个前提：你得钦定根节点被选入。使用点分治即可。

```cpp
#include<bits/stdc++.h>
#define ffor(i,a,b) for(int i=(a);i<=(b);i++)
#define roff(i,a,b) for(int i=(a);i>=(b);i--)
using namespace std;
const int MAXN=500+10,MAXM=4000+10;
int T,n,m,w[MAXN],c[MAXN],d[MAXN];
vector<int> G[MAXN];
int ans,tot,flg[MAXN],sze[MAXN],mx[MAXN],dfn[MAXN],dp[MAXN][MAXM],f[MAXN][MAXM],rev[MAXN];
void dfs(int u,int f) {sze[u]=1,mx[u]=0;for(auto v:G[u]) if(v!=f&&!flg[v]) dfs(v,u),sze[u]+=sze[v],mx[u]=max(mx[u],sze[v]);return ;}
int find_core(int u,int f,int al) {
	if(max(mx[u],al-sze[u])<=al/2) return u;
	for(auto v:G[u]) if(v!=f&&!flg[v]) {
		int tans=find_core(v,u,al);
		if(tans!=-1) return tans;
	}
	return -1;
}
void build_t(int u,int f) {dfn[u]=++tot,rev[tot]=u;for(auto v:G[u]) if(v!=f&&!flg[v]) build_t(v,u);return ;}
void generate(int id) {
	ffor(i,0,c[rev[id]]-1) {
		deque<pair<int,int>> dq;
		dq.push_back({i,f[id][i]});
		int tval=i+c[rev[id]],rnk=1;
		while(tval<=m) {
			while(tval-dq.front().first>d[rev[id]]*c[rev[id]]) dq.pop_front();
			dp[id][tval]=dq.front().second+rnk*w[rev[id]];
			pair<int,int> pr={tval,f[id][tval]-rnk*w[rev[id]]};
			while(!dq.empty()&&pr.second>=dq.back().second) dq.pop_back();
			dq.push_back(pr);
			tval+=c[rev[id]],rnk++;
		}
	}
	return ;
}
void solve(int u) {
	tot=0,dfs(u,0),u=find_core(u,0,sze[u]),dfs(u,0),build_t(u,0);
	ffor(i,1,tot) memset(dp[i],-0x3f,sizeof(dp[i])),memset(f[i],-0x3f,sizeof(f[i]));
	f[1][0]=0;
	ffor(i,1,tot) {
		generate(i);
		ffor(j,0,m) f[i+1][j]=max(f[i+1][j],dp[i][j]);
		ffor(j,0,m) f[i+sze[rev[i]]][j]=max(f[i+sze[rev[i]]][j],dp[i][j]);
		ffor(j,0,m) f[i+sze[rev[i]]][j]=max(f[i+sze[rev[i]]][j],f[i][j]);
	}
	ffor(i,1,tot)ffor(j,0,m)ans=max(ans,dp[i][j]);
	flg[u]=1;for(auto v:G[u])if(!flg[v])solve(v);
	return ;
}
int main() {
	ios::sync_with_stdio(false),cin.tie(0),cout.tie(0);
	cin>>T;
	while(T--) {
		cin>>n>>m,ans=0;ffor(i,1,n)G[i].clear(),cin>>w[i];ffor(i,1,n)cin>>c[i];ffor(i,1,n)cin>>d[i];	
		memset(flg,0,sizeof(flg));ffor(i,1,n-1){int u,v;cin>>u>>v,G[u].push_back(v),G[v].push_back(u);}
		solve(1),cout<<ans<<'\n';
	}
	return 0;
}
//久未放晴的天空 依旧留着你的笑容 哭过 去无法忘记歉疚 
```
