这题粗略的思路就是，把这棵树以重心为根，看什么情况下它仍是重心。考虑重心的性质：以树的重心为根时，所有子树的大小都不超过整棵树大小的一半。发现我们只关心 **整棵树的大小** 和 **最大子树的大小**，于是将他们写进状态里，用 dp 统计。

$dp_{i,j}$ 表示整棵树大小为 $i$，最大子树大小为 $j$ 的方案数。因为我们只关心子树大小，其内部形态结构不关心，所以还得设 $f_{u,i}$ 表示以 $u$ 为根，子树大小为 $i$ 的方案数，转移显然。再想想另一个怎么转移。转移是不断添加子树的过程，枚举当前添加的以 $v$ 为根子树大小为 $k$，转移就是 $dp_{i,\max(j,k)}$ 得到 $dp_{i-k,j}\times f_{v,k}$ 的贡献。类似背包，因为我们要压维，所以还要倒序枚举 $i$。不理解就不压维写个滚动数组正常转移也行。

最后思考如何统计答案。先思考什么时候重心不唯一？假设此时树大小为 $n$，一个重心是 $u$，$u$ 的子节点是 $v$。当 $n$ 为偶数，有一个 $v$ 使得 $size_v=\frac{n}{2}$。此时 $u$ 和 $v$ 就是相邻的两个重心。 当只有一个重心时，我们在统计时避开这种情况就行了，就是 $\sum_{i=1}^n \sum_{j=1}^{\lfloor \frac{(i-1)}{2}\rfloor}$。

当有两个重心时，我们要求 $n$ 为偶数，且强制要求第二个重心子树大小为 $\frac{n}{2}$ 就行了，具体见代码。

一个小细节是，当有两个重心时，因为我们已经钦定了另一个重心的子树大小，所以转移dp数组时要忽略它。

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=205,mod=10007;
vector<int> e[N];
int T,n,sz[N],f[N][N],dp[N][N],cen[2];
void dfs(int u,int fa){
	sz[u]=1;
	int mwt=0;
	for(int v:e[u]) if(v!=fa){
		dfs(v,u);
		sz[u]+=sz[v];
		mwt=max(mwt,sz[v]);
	} mwt=max(mwt,n-sz[u]);
	if(mwt<=n/2) cen[!!cen[0]]=u;
}
void dfs1(int u,int fa){
	f[u][1]=1,sz[u]=1;
	for(int v:e[u]) if(v!=fa){
		dfs1(v,u); sz[u]+=sz[v];
		if(u==cen[0]) continue;
		for(int i=sz[u];i;i--) for(int j=1;j<i;j++)
			f[u][i]+=f[u][i-j]*f[v][j]%mod,f[u][i]%=mod;
	}
}
inline void add(int &x,int y){x+=y,x%=mod;}
void solve(){
	cin>>n; cen[0]=cen[1]=0;
	memset(f,0,sizeof(f[0])*(n+1));
	memset(dp,0,sizeof(dp[0])*(n+1));
	for(int i=1;i<=n;i++) e[i].clear();
	for(int i=1,u,v;i<n;i++){
		cin>>u>>v;
		e[u].push_back(v),e[v].push_back(u);
	} dfs(1,0),dfs1(cen[0],0);
	dp[1][0]=1;
	int now=1,mx=0;
	for(int v:e[cen[0]]){
		if(cen[1]==v) continue;
		now+=sz[v],mx=max(mx,sz[v]);
		for(int i=now;i;i--)
			for(int k=min(i-1,sz[v]);k;k--)
			for(int j=min(i-1,mx);~j;j--)
				add(dp[i][max(j,k)],dp[i-k][j]*f[v][k]%mod);
	} int ans=0;
	if(!cen[1]){
		for(int i=1;i<=n;i++){
			int lim=i-1>>1;
			for(int j=0;j<=lim;j++)
				add(ans,dp[i][j]);
		}
	}else{
		for(int i=2;i<=n;i+=2){
			int sum=0;
			for(int j=0;j<i/2;j++) 
				add(sum,dp[i/2][j]);
			add(ans,f[cen[1]][i/2]*sum%mod);
		}
	}
	cout<<ans<<'\n';
}
int main(){
    ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
    cin>>T;
  	for(int i=1;i<=T;i++) cout<<"Case "<<i<<": ",solve();
	return 0;
}
```
