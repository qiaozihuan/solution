### 题意

给定一棵树，求出从每一个点出发的所有路径中路径权值和模 $Mod$ 的最长路径。

## Solution 

考虑点分治，设当前根节点为 $u$，一条经过 $u$ 的路径 $s\to t$ 显然可以被分成 $s \to u$ 和 $u \to t$ 两段，然后我们求出以 $u$ 为根时的所有点到 $u$ 的权值和（取模意义下），不难发现两条路径权值和加起来不会超过 $2 \times Mod$。

此时可以分成三种情况讨论：

1. 路径起点就是 $u$，直接取所有路径权值最大值即可。

2. 两条路径长度加起来不超过 $Mod$。设当前节点是 $v$，最优策略是在其他路径中找到路径权值小于等于 $Mod-dis_v-1$ 的最大权值，用 `set` 维护每个点的路径权值，然后二分查询即可。

3. 两条路径长度加起来超过 $Mod$。设当前节点是 $v$，最优策略则是其他路径中权值最大的，直接取 `set` 的结尾元素即可。

一个子树内的节点不可以分成两条路径，注意去重。

为了防止 RE，可以先在 `set` 中插入一个哨兵。时间复杂度 $O(n \log^2n)$。

```cpp
#include<bits/stdc++.h> 
#define ll long long 
#define x first 
#define y second 
#define il inline 
#define debug() puts("-----") 
using namespace std; 
typedef pair<int,int> pii; 
il int read(){ 
	int x=0,f=1; char ch=getchar(); 
	while(ch<'0'||ch>'9'){ if(ch=='-') f=-1; ch=getchar(); } 
	while(ch>='0'&&ch<='9') x=(x<<1)+(x<<3)+(ch^48),ch=getchar(); 
	return x*f; 
} 
const int N=1e5+10; 
const int INF=1e9+7; 
int n,Mod; 
int dis[N]; 
bool st[N]; 
int h[N],idx=0; 
int Max[N],rt=0; 
int siz[N],sum=0; 
struct Edge{ 
	int w; 
	int to,ne; 
}e[N<<1]; 
il void add(int u,int v,int w){ 
	e[idx].w=w,e[idx].to=v,e[idx].ne=h[u],h[u]=idx++; 
} 
il void dfs1(int u,int fa){ 
	siz[u]=1,Max[u]=0; 
	for(int i=h[u];i!=-1;i=e[i].ne){
		int to=e[i].to; 
		if(to==fa||st[to]) continue; 
		dfs1(to,u); siz[u]+=siz[to]; 
		Max[u]=max(Max[u],siz[to]); 
	} Max[u]=max(Max[u],sum-siz[u]); 
	if(Max[rt]>Max[u]) rt=u; 
} 
int t[N],id=0; 
il void dfs2(int u,int fa){ 
	t[++id]=u; 
	for(int i=h[u];i!=-1;i=e[i].ne){ 
		int to=e[i].to; 
		if(to==fa||st[to]) continue; 
		dis[to]=(dis[u]+e[i].w)%Mod; dfs2(to,u); 
	} 
} 
int ans[N]; 
il void calc(int u){ 
	set<pii> s; s.insert({0,0}); 
	for(int i=h[u];i!=-1;i=e[i].ne){ 
		int to=e[i].to; 
		if(st[to]) continue; 
		id=0,dis[to]=e[i].w%Mod,dfs2(to,u); 
		for(int j=1;j<=id;j++) s.insert({dis[t[j]],t[j]}); 
	} for(int i=h[u];i!=-1;i=e[i].ne){ 
		int to=e[i].to; 
		if(st[to]) continue; 
		id=0,dis[to]=e[i].w%Mod,dfs2(to,u); 
		for(int j=1;j<=id;j++) s.erase(s.find({dis[t[j]],t[j]})); 
		for(int j=1;j<=id;j++){ 
			int dist=dis[t[j]]; 
			ans[u]=max(ans[u],dist); 
			ans[t[j]]=max(ans[t[j]],dist); 
			pii p={Mod-dist,0}; 
			auto it=s.lower_bound(p); it--;  
			ans[t[j]]=max(ans[t[j]],dist+(*it).x); 
			auto It=s.rbegin(); 
			ans[t[j]]=max(ans[t[j]],(dist+(*It).x)%Mod); 
		} for(int j=1;j<=id;j++) s.insert({dis[t[j]],t[j]}); 
	} 
} 
il void solve(int u){ 
	st[u]=true,calc(u); 
	for(int i=h[u];i!=-1;i=e[i].ne){
		int to=e[i].to; 
		if(st[to]) continue; 
		sum=Max[rt=0]=siz[to]; 
		dfs1(to,0); solve(rt); 
	} 
} 
signed main(){ 
	memset(h,-1,sizeof h); 
	n=read(),Mod=read(); 
	for(int i=1,u,v,w;i<n;i++) u=read(),v=read(),w=read(),add(u,v,w),add(v,u,w); 
	sum=Max[rt=0]=n,dfs1(1,0); solve(rt); 
	for(int i=1;i<=n;i++) printf("%d\n",ans[i]); 
	return 0; 
} 
```
