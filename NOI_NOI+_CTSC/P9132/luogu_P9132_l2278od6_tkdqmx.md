因为最开始就想到了虚树，所以最后还是写的虚树做法，而没有使用更大众的根号分治。

一个必须观察到的地方是如果两个关键点的距离不超过 $k$，那么合并起来一定不劣。

所以我们考虑随时合并距离不超过 $k$ 的关键点，那任意时刻关键点数不超过 $\frac{n}{k}$。

容易根据调和级数得出这样做的时间复杂度是 $O(n\log n)$。

考虑过程怎么处理，发现当一个点相连的所有边都被同一个连通块包含时这个点就没用了。

所以我们考虑预处理每个点什么时候会变成没有用的点，再动态删除就可以了。

直接做不方便，考虑把每条边的信息拆到它对应的儿子节点上。

用 $tim_i$ 表示一个点的父亲边被合并进某个关键点连通块的最快时间。

此时有：点 $i$ 无用时 $k\geq \max(tim_i,\max_{x\in son_i}tim_x)$。

然后 $tim_i$ 是通过平凡树形 DP 好维护的，有用点的动态维护用 set 即可，具体细节看代码。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define N 200005
#define mp make_pair
#define int long long
#define INF 0x3f3f3f3f3f3f3f3f
#define chkmin(x,y) (x)=min((x),(y))
#define chkmax(x,y) (x)=max((x),(y))
string s;
vector<int> v[N],vc[N],er[N];
int n,k,rt,tot,dep[N],dfn[N];
int mnt[N],mxt[N],tim[N],dis[N],sis[N];
int sud,sue,ans[N],dot[N],edg[N],dp[N][2];
int cnt,a[N],key[N],vis[N],fa[N],st[N],val[N];
struct Lowest_common_ancestor{
	int sz[N],pre[N],son[N],top[N];
	void dfs1(int x,int fa){
		sz[x]=1,pre[x]=fa,dep[x]=dep[fa]+1;
		for(auto y:v[x]){
			if(y==fa)  continue;
			dfs1(y,x),sz[x]+=sz[y];
			if(sz[y]>sz[son[x]]) son[x]=y;
		}
	}
	void dfs2(int x,int fa){
		dfn[x]=++cnt;
		if(son[x])  top[son[x]]=top[x],dfs2(son[x],x);
		for(auto y:v[x])
			if(y!=fa&&y!=son[x])
				top[y]=y,dfs2(y,x);
	}
	void init(){dfs1(rt,0),top[rt]=rt,dfs2(rt,0);}
	int query(int x,int y){
		while(top[x]!=top[y]){
			if(dep[top[x]]>dep[top[y]]) swap(x,y);
			y=pre[top[y]];
		}
		return dep[x]<dep[y]?x:y;
	}
}LCA;
void add(int x,int y){
	fa[y]=x,vis[x]=vis[y]=1;
	vc[x].push_back(y),val[y]=dep[y]-dep[x];
}
void dfs1(int x){
	dis[x]=sis[x]=(!key[x])*INF;
	for(auto y:vc[x]){
		dfs1(y);int tmp=dis[y]+val[y];
		if(tmp<dis[x])  sis[x]=dis[x],dis[x]=tmp;
		else  sis[x]=min(sis[x],tmp);
	}
}
void dfs2(int x,int fds){
	tim[x]=dis[x]+fds;
	for(auto y:vc[x]){
		int tmp=(dis[y]+val[y]==dis[x])?sis[x]:dis[x];
		dfs2(y,min(fds,tmp)+val[y]);
	}
}
struct Node{
	int x;
	friend bool operator<(Node a,Node b){
		return mp(dep[a.x],a.x)>mp(dep[b.x],b.x);
	}
};
set<Node> lst;
signed main(){
	ios::sync_with_stdio(false),cin.tie(nullptr),cout.tie(nullptr);
	cin>>n>>s,s=' '+s;
	for(int i=1,x,y;i<n;i++){
		cin>>x>>y;
		v[x].push_back(y),v[y].push_back(x);
	}
	for(int i=1;i<=n;i++)  if(s[i]=='1')  key[i]=1,a[++k]=i,rt=i;
	LCA.init(),sort(a+1,a+k+1,[&](int x,int y){return dfn[x]<dfn[y];});
	st[++tot]=a[1];
	for(int i=2;i<=k;i++){
		int lca=LCA.query(a[i],st[tot]);  
		while(tot>1&&dep[st[tot-1]]>=dep[lca])
			add(st[tot-1],st[tot]),tot--;
		if(lca!=st[tot])  add(lca,st[tot]),st[tot]=lca;
		st[++tot]=a[i];
	}
	while(tot>1)  add(st[tot-1],st[tot]),tot--;
	dfs1(rt),dfs2(rt,0);
	for(int i=1;i<=n;i++)  if(vis[i]){
		lst.insert({i}),mnt[i]=(!key[i])*tim[i],mxt[i]=tim[i];
		for(auto x:vc[i])  chkmin(mnt[i],tim[x]),chkmax(mxt[i],tim[x]);
		er[mxt[i]].push_back(i),dot[mnt[i]]++;
		if(i!=rt)  dot[tim[i]]+=val[i]-1,edg[tim[i]]+=val[i];
	}
	sud=dot[0],sue=0;
	for(int k=1;k<=n;k++){
		for(auto x:er[k])  lst.erase({x});
		sud+=dot[k],sue+=edg[k],ans[k]=k*(sud-sue)+sud;
		for(auto it:lst){
			int y=it.x,x=fa[y];
			if(mnt[y]<=k)  dp[y][0]=INF;
			else  dp[y][1]+=k+1;
			if(tim[y]<=k)  ans[k]+=dp[y][1];
			else{
				dp[x][0]+=min(dp[y][0],dp[y][1]);
				dp[x][1]+=min(dp[y][0],dp[y][1]+min(val[y]-k-1,0ll));
			}
			dp[y][0]=dp[y][1]=0;
		}
	}
	for(int i=1;i<=n;i++)  cout<<ans[i]<<"\n";
}
```
