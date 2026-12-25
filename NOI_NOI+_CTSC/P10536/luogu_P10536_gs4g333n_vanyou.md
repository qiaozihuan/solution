一篇和标签完全不一样的做法。

先考虑一个简单的问题，如果 $p_i$ 都是 $1$ 即没有忽略的点，那么就是一个树形 DP。设 $dp_{i,j}$ 表示在以 $i$ 为根的子树上以第 $j$ 个小写字母为开头组成的不下降子序列的最大长度。那么 $dp_{i,j}$ 就可以从树上 $i$ 的子节点取最大值转移过来，只是要特判 $i$ 这个点是不是也可以放进那个子序列，可以的话就要额外加 $1$。

求出了这个，再把 $p$ 的限制加进来，发现求的就是以 $i$ 为根的子树里，所有 $dep(i) + p_i \le dep(j)$ 的点 $j$ 的 $dp_{j,k}$ 的最大值，同时特判 $i$ 可以放进去的情况，加个 $1$，其中 $dep(x)$ 表示 $x$ 在原树上的深度。用树上启发式合并就可以在 $O(n \log^2 n\  \Sigma)$ 的时间里解决，其中 $\Sigma$ 表示不同字符的数量。

这个 $\Sigma$ 实际上是比较小的，一般达不到 $26$，因为在树上启发式合并上修改时很难跑满。

不了解树上启发式合并的可以先做做[这个](https://www.luogu.com.cn/problem/CF600E)。

```c++
#include<bits/stdc++.h>
#define x first
#define y second
using namespace std;
const int N=1e5+10;
int n,p[N],cnt,dfn[N],si[N],dep[N],son[N],rev[N],ans[N];
string s;
vector<int> g[N];
vector<pair<int,int> > mx[N];

void pre(int u,int fa){
	dep[u]=dep[fa]+1,si[u]=1;
	dfn[u]=++cnt,rev[cnt]=u;
	for(auto i:g[u]){
		if(i==fa) continue;
		pre(i,u);
		si[u]+=si[i];
		if(si[i]>si[son[u]]) son[u]=i;
	}
}//树上启发式合并用的dfs序和重儿子

int dp[N][30];

void dfs(int u,int fa){
	dp[u][s[u]-'a'+1]=1;
	mx[u].push_back({1,s[u]-'a'+1});
	for(auto i:g[u]){
		if(i==fa) continue;
		dfs(i,u);
		for(int j=1;j<27;j++){
			dp[u][j]=max(dp[u][j],dp[i][j]);
			if(dp[i][j]&&s[u]-'a'+1<=j) dp[u][s[u]-'a'+1]=max(dp[u][s[u]-'a'+1],dp[i][j]+1);
		}
	}
	for(int i=1;i<27;i++){
		if(mx[u][0].x<dp[u][i]) mx[u].clear(),mx[u].push_back({dp[u][i],i});
		else if(mx[u][0].x==dp[u][i]) mx[u].push_back({dp[u][i],i});
	}
}//树形DP，mx是该点dp最大值的序列开头字符（可能有多个）

int c[N][30];

int lowbit(int x){return x&-x;}

void update(int x,int v,int z){for(int i=x;i;i-=lowbit(i)) c[i][z]=max(c[i][z],v);}

void clear(int x,int z){for(int i=x;i;i-=lowbit(i)) c[i][z]=0;}

int sum(int x,int z){
	int ans=0;
	for(int i=x;i<=n;i+=lowbit(i)) ans=max(ans,c[i][z]);
	return ans;
}

void add(int x){
	for(auto i:mx[x])
		update(dep[x],i.x,i.y);
}

void del(int x){
	for(auto i:mx[x])
		clear(dep[x],i.y);
}

void get(int u,int fa,bool cl){
	for(auto i:g[u]){
		if(i==fa||i==son[u]) continue;
		get(i,u,1);
	}
	if(son[u]) get(son[u],u,0);
	add(u);
	for(auto i:g[u]){
		if(i==fa||i==son[u]) continue;
		for(int j=dfn[i];j<=dfn[i]+si[i]-1;j++) add(rev[j]);
	}
	ans[u]=1;
	for(int i=1;i<27;i++){
		int x=sum(dep[u]+p[u],i);
		ans[u]=max(ans[u],x+(x&&s[u]-'a'+1<=i));
	}
	if(cl)
		for(int i=dfn[u];i<=dfn[u]+si[u]-1;i++) del(rev[i]);
}//树上启发式合并

signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	cin>>n;
	for(int i=1;i<=n;i++) cin>>p[i];
	cin>>s;s=" "+s;
	for(int i=1,u,v;i<n;i++){
		cin>>u>>v;
		g[u].push_back(v);
		g[v].push_back(u);
	}
	pre(1,0);
	dfs(1,0);
	get(1,0,0);
	for(int i=1;i<=n;i++) cout<<ans[i]<<"\n";
	return 0;
}
```
