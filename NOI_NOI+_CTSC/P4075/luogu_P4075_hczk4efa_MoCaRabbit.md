一道水黑。

先考虑暴力，对于一个子树的根节点作为路径上的那个 LCA，尝试遍历它的子树统计。

贡献就只有这两种。

![](https://cdn.luogu.com.cn/upload/image_hosting/v4q6135r.png)

此时不同子树的“正”路径和“倒”路径长度之和模 $m$ 等于 $0$ 就可以统计进答案。

可以遍历每个子树，先统计前面的子树的“正”路径和“倒”路径与它对答案的贡献，再把这个子树的“正”路径和“倒”路径添加进答案。

可以用两个桶来统计“正”路径和“倒”路径的长度模 $m$ 的值，然后就可以直接查询统计了。

如何判断一条路径是否是“正”路径或者是“倒”路径呢？

对于子树里每个点，都可以用统计它到子树的根的路径所构成的字符串的 hash 值。

然后可以将模式串重复很多遍，记录前缀的 hash 值就可以直接来统计“正”路径。

再把这个串翻转过来就可以统计“倒”路径了。

对于每个根，都要遍历整个子树，此时时间复杂度是 $O(n^2)$ 的。

套个点分治就可以做到 $O(n\log n)$ 了。

点分治的思想是：我们每次可以找到这个子树的重心，这个分割出来的每个子树大小都不超过整个子树的一半。

而每个子树的贡献又可以重新找根来统计，相当于每次分治的子问题大小都不超过原来的一半，所以时间复杂度是 $O(n\log n)$ 了。

代码就很简单了。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
int n,m,M;
vector<int>e[1000010];
char a[1000010];
string s,t,ps;
const int bs=131,mod=1e9+7;
int h[2000010],ph[2000010],p[2000010];
bool vis[1000010];
int siz[1000010],H[1000010],rt,SZ;
inline void dfs_siz(int x,int fa){
	siz[x]=1,H[x]=0;
	for(int i=0;i<e[x].size();i++){
		if(e[x][i]==fa || vis[e[x][i]]) continue;
		dfs_siz(e[x][i],x);
		siz[x]+=siz[e[x][i]];
		H[x]=max(H[x],siz[e[x][i]]);
	}
	H[x]=max(H[x],SZ-siz[x]);
	if(H[x]<H[rt]) rt=x;
}
int cnt[1000010],tnc[1000010],ans;
int mxdep;
inline void dfs2(int x,int fa,int HH,int dep){
	HH=(HH+a[x]*p[dep])%mod,dep++;
	if(HH==h[dep]) ans+=tnc[(m-dep%m)%m];
	if(HH==ph[dep]) ans+=cnt[(m-dep%m)%m];
	for(int i=0;i<e[x].size();i++){
		if(e[x][i]==fa || vis[e[x][i]]) continue;
		dfs2(e[x][i],x,HH,dep);
	}
}
inline void dfs3(int x,int fa,int HH,int dep){
	HH=(HH+a[x]*p[dep])%mod,dep++;
	if(HH==h[dep]) cnt[dep%m]++;
	if(HH==ph[dep]) tnc[dep%m]++;
	mxdep=max(mxdep,dep);
	for(int i=0;i<e[x].size();i++){
		if(e[x][i]==fa || vis[e[x][i]]) continue;
		dfs3(e[x][i],x,HH,dep);
	}
}
inline void dfs(int x){//点分治 
	vis[x]=mxdep=cnt[0]=tnc[0]=1;
	for(int i=0;i<e[x].size();i++){
		if(vis[e[x][i]]) continue;
		dfs2(e[x][i],x,a[x],1);//计数 
		dfs3(e[x][i],x,0,0);//修改 
	}
	mxdep=min(mxdep,m);
	for(int i=0;i<=mxdep;i++) cnt[i]=tnc[i]=0;
	for(int i=0;i<e[x].size();i++){
		if(vis[e[x][i]]) continue;
		SZ=siz[e[x][i]],rt=0;
		dfs_siz(e[x][i],x);
		dfs(rt);
	} 
}
inline void solve(){
	cin>>n>>m,p[0]=1;
	for(int i=1;i<=n;i++) cin>>a[i],e[i].clear(),p[i]=p[i-1]*bs%mod,vis[i]=0;
	for(int i=1;i<n;i++){
		int u,v;
		cin>>u>>v;
		e[u].push_back(v),e[v].push_back(u);
	}
	cin>>t,s="";
	while(s.size()<=n) s+=t;
	ps=s,reverse(ps.begin(),ps.end());
	M=s.size(),s=" "+s,ps=" "+ps;
	for(int i=1;i<=M;i++) h[i]=(h[i-1]*bs+s[i])%mod;
	for(int i=1;i<=M;i++) ph[i]=(ph[i-1]*bs+ps[i])%mod;
	SZ=n,H[0]=2e9,rt=ans=0;
	dfs_siz(1,0);
	dfs(rt);
	cout<<ans<<"\n";
}
signed main() {
	ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
	int t;
	cin>>t;
	while(t--) solve();
	return 0;
}
```
