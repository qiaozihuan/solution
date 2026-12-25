# Solution

首先发现，“从边缘出发”这件事情本身没啥价值，因为可以空手走到任何地方。类似 ARC098D 的套路，我们考虑将操作倒过来看。

假设最终手上有 $t$ 个硬币。则一定有一枚硬币来自脚下面这块冰，否则随便调整一下更优。这时候可以把硬币放下来，$t \leftarrow t-1$。

接下来，可以走到其他相邻的、未被探访过的 $d \ge t$ 的位置，每个这样的位置都执行 $t \leftarrow t-1$。最终查看是否有 $t \le 0$。

这种结构容易让人联想到 Kruskal 重构树。

每个节点现在自己子树内放，放完之后往父亲跳就行了。

转为判定问题，二分答案即可。

```cpp
#include<bits/stdc++.h>
#define ffor(i,a,b) for(int i=(a);i<=(b);i++)
#define roff(i,a,b) for(int i=(a);i>=(b);i--)
using namespace std;
const int MAXN=2e5+10,dx[5]={1,-1,0,0},dy[5]={0,0,1,-1};
int n,m,rt,fa[MAXN],dp[MAXN],flg[MAXN],sze[MAXN],dd[MAXN];
vector<int> d[MAXN],id[MAXN],G[MAXN],T[MAXN];
int find(int k) {return (fa[k]==k)?k:(fa[k]=find(fa[k]));}
void init(int u) {sze[u]=1;for(auto v:T[u]) init(v),sze[u]+=sze[v];return ;}
void dfs(int u) {
	for(auto v:T[u]) {
		dfs(v);	
		if(dp[v]<=dd[u]) dp[u]=min(dp[u],dp[v]-sze[u]+sze[v]);
	}
	return ;
}
int check(int D) {
	memset(dp,0x3f,sizeof(dp));
	ffor(i,1,m) if(D<=d[1][i]) dp[id[1][i]]=D-sze[id[1][i]];
	ffor(i,1,m) if(D<=d[n][i]) dp[id[n][i]]=D-sze[id[n][i]];
	ffor(i,1,n) if(D<=d[i][1]) dp[id[i][1]]=D-sze[id[i][1]];
	ffor(i,1,n) if(D<=d[i][m]) dp[id[i][m]]=D-sze[id[i][m]];
	dfs(rt);
	return dp[rt]<=0;
}
int bfind(int l,int r) {
	int ans=-1;
	while(l<=r) {
		int mid=l+r>>1;
		if(check(mid)) ans=mid,l=mid+1;
		else r=mid-1;	
	}
	return ans;
}
signed main() {
	ios::sync_with_stdio(false),cin.tie(0),cout.tie(0);
	cin>>n>>m;
	ffor(i,1,n*m) fa[i]=i;
	ffor(i,1,n) d[i].resize(m+1),id[i].resize(m+1);
	ffor(i,1,n) ffor(j,1,m) cin>>d[i][j],id[i][j]=(i-1)*m+j,dd[id[i][j]]=d[i][j];
	ffor(i,1,n) ffor(j,1,m) ffor(d,0,3) {int ii=i+dx[d],jj=j+dy[d];if(ii>=1&&ii<=n&&jj>=1&&jj<=m) G[id[i][j]].push_back(id[ii][jj]);}
	vector<pair<int,int>> vc;
	ffor(i,1,n*m) vc.push_back({-dd[i],i});
	sort(vc.begin(),vc.end());
	for(auto pr:vc) {
		int u=pr.second;
		rt=u,flg[u]=1;
		for(auto v:G[u]) if(flg[v]&&find(v)!=u) T[u].push_back(find(v)),fa[find(v)]=u;
	}
	init(rt);
	cout<<bfind(1,n*m);
	return 0;
}
```

不过看一看你的转移式子，发现可以设 $dp_{u}$ 为，使得 $dp_{1} \le 0$ 的最大的 $dp_u$ 值（从 $u$ 开始向上转移）。再把排序换成桶排，就做到了线性 $O(nm)$。

```cpp
#include<bits/stdc++.h>
#define ffor(i,a,b) for(int i=(a);i<=(b);i++)
#define roff(i,a,b) for(int i=(a);i>=(b);i--)
using namespace std;
const int MAXN=2e5+10,dx[5]={1,-1,0,0},dy[5]={0,0,1,-1};
int n,m,rt,fa[MAXN],dp[MAXN],flg[MAXN],sze[MAXN],dd[MAXN];
vector<int> d[MAXN],id[MAXN],G[MAXN],T[MAXN],st[MAXN];
int find(int k) {return (fa[k]==k)?k:(fa[k]=find(fa[k]));}
void init(int u) {sze[u]=1;for(auto v:T[u]) init(v),sze[u]+=sze[v];return ;}
void dfs(int u) {
	for(auto v:T[u]) dp[v]=min(dd[u],dp[u]+sze[u]-sze[v]),dfs(v);
	return ;
}
signed main() {
	ios::sync_with_stdio(false),cin.tie(0),cout.tie(0);
	cin>>n>>m;
	ffor(i,1,n*m) fa[i]=i;
	ffor(i,1,n) d[i].resize(m+1),id[i].resize(m+1);
	ffor(i,1,n) ffor(j,1,m) cin>>d[i][j],id[i][j]=(i-1)*m+j,dd[id[i][j]]=d[i][j];
	ffor(i,1,n) ffor(j,1,m) ffor(d,0,3) {int ii=i+dx[d],jj=j+dy[d];if(ii>=1&&ii<=n&&jj>=1&&jj<=m) G[id[i][j]].push_back(id[ii][jj]);}
	vector<pair<int,int>> vc;
	ffor(i,1,n) ffor(j,1,m) st[d[i][j]].push_back(id[i][j]);
	roff(v,200000,1) for(auto u:st[v]) {
		rt=u,flg[u]=1;
		for(auto v:G[u]) if(flg[v]&&find(v)!=u) T[u].push_back(find(v)),fa[find(v)]=u;
	}
	init(rt),dfs(rt);
	int ans=0;
	ffor(i,1,n) ffor(j,1,m) if(i==1||i==n||j==1||j==m) ans=max(ans,min(d[i][j],dp[id[i][j]]+sze[id[i][j]]));
	cout<<ans;
	return 0;
}
```
