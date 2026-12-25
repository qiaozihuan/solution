当模板题来写。

首先，根据最大流最小割定理，我们把最大流转换成最小割。

然后，我们注意到一个定理：
:::info[定理]{open}
设 $G=(V,E)$ 是一个 $n$ 个顶点的无向连通图。对于任意两个不同顶点 $s,t\in V$，$s$ 与 $t$ 之间本质不同的最小割（即边集不同的最小割）的个数不超过 $n-1$。
:::
那么可以考虑构造一棵这样的树，满足以下性质：
1. 顶点集与原图 $G$ 完全相同，边数为 $|V|-1$。
2. 对于任意两点 $s,t$，它们在树上的唯一路径中最小边权等于原图中 $s$ 与 $t$ 之间的最小割。
3. 删除任意两点 $s,t$ 在树上唯一路径的最小边后树分裂成两个顶点集，这两个集合构成原图一个 $s-t$ 最小割的划分。

通过运用性质 $2$，我们可以倍增 $O(\log n)$ 求解图上任意两点 $s,t$ 的最小割（当然也可以预处理然后 $O(1)$ 查询）。

考虑分治构造这棵树。我们令当前处理的集合是 $[l,r]$。
+ 若 $l=r$，说明集合只剩下一个节点，直接返回。
+ 否则，任选两个节点，求出它们之间的最小割 $cut$，然后连这两个节点的边，边权为 $cut$。
+ 然后，根据最小割把节点分成两拨：在跑完网络流的残余网络中，从源点出发能到达的节点算一拨。否则算另一拨。
+ 重新排列当前集合里的节点，让前一部分是能到达的，后一部分是到不了的。
+ 取 $l,r$ 的中点 $\text{mid}$，递归处理集合 $[l,\text{mid}]$ 和 $[\text{mid}+1,r]$。

**恭喜你，发明了最小割树（Gomory-Hu Tree）！**

此题求的是最小割（最大流）之和，用倍增查询 $O(n^2)$ 遍即可。
:::success[Code]
```cpp
#include<bits/stdc++.h>
#define int long long
#define endl '\n'
using namespace std;
const int maxn=1e5+10;
int n,m;
struct node{
	int to,next,w;
}e[20*maxn];
struct GUT{
	int to,next,w;
}tree[2*maxn];
int head[maxn],tot=1;
int rw[maxn];
int tree_head[maxn],tree_tot;
int dep[maxn];
int deep[maxn],fa[maxn][20],st[maxn][20];
int id[maxn],idd[maxn];
int cur[maxn];
bitset<maxn> vis;
void add(int u,int v,int w){
	e[++tot].to=v;
	e[tot].w=w; rw[tot]=w;
	e[tot].next=head[u];
	head[u]=tot;
}
void add_tree(int u,int v,int w){
	tree[++tree_tot].to=v;
	tree[tree_tot].w=w;
	tree[tree_tot].next=tree_head[u];
	tree_head[u]=tree_tot;
}
bool bfs(int s,int t){
	memset(dep,-1,sizeof(dep));
	queue<int> q;
	q.push(s); dep[s]=0;
	while(!q.empty()){
		int u=q.front(); q.pop();
		for(int i=head[u];i;i=e[i].next){
			int v=e[i].to;
			if(e[i].w&&dep[v]==-1){
				dep[v]=dep[u]+1;
				q.push(v);
			}
		}
	}
	return dep[t]!=-1;
}
int dfs(int u,int t,int flow){
	if(u==t) return flow;
	int used=flow;
	for(int i=cur[u];i;i=e[i].next){
		cur[u]=i;
		int v=e[i].to;
		if(e[i].w&&dep[v]==dep[u]+1){
			int rlow=dfs(v,t,min(e[i].w,used));
			e[i].w-=rlow; e[i^1].w+=rlow;
			used-=rlow;
			if(used==0) break;
		}
	}
	return flow-used;
}
int dinic(int s,int t){
	for(int i=2;i<=tot;i++) e[i].w=rw[i];
	int ans=0;
	while(bfs(s,t)){
		memcpy(cur,head,sizeof(head));
		ans+=dfs(s,t,1e18);
	}
	return ans;
}
void solve(int l,int r){
	if(l==r) return;
	int s=id[l],t=id[l+1];
	int cut=dinic(s,t);
	add_tree(s,t,cut); add_tree(t,s,cut);
	int pos=l-1;
	for(int i=l;i<=r;i++) vis[id[i]]=1; 
	for(int i=l;i<=r;i++) if(dep[id[i]]!=-1) idd[++pos]=id[i];
	int mid=pos;
	for(int i=l;i<=r;i++) if(dep[id[i]]==-1) idd[++pos]=id[i];
	for(int i=l;i<=r;i++) id[i]=idd[i];
	for(int i=l;i<=r;i++) vis[id[i]]=0;
	solve(l,mid); solve(mid+1,r);
}
void dfs_tree(int u,int f){
	for(int i=1;i<20;i++){
		fa[u][i]=fa[fa[u][i-1]][i-1];
		st[u][i]=min(st[u][i-1],st[fa[u][i-1]][i-1]);
	}
	for(int i=tree_head[u];i;i=tree[i].next){
		int v=tree[i].to;
		if(v==f) continue;
		fa[v][0]=u; st[v][0]=tree[i].w;
		deep[v]=deep[u]+1;
		dfs_tree(v,u);
	}
}
int query(int u,int v){
	int ans=1e18;
	if(deep[u]<deep[v]) swap(u,v);
	int d=deep[u]-deep[v];
	for(int i=0;i<20;i++){
		if(d>>i&1){
			ans=min(ans,st[u][i]);
			u=fa[u][i];
		}
	}
	if(u==v) return ans;
	for(int i=19;i>=0;i--){
		if(fa[u][i]!=fa[v][i]){
			ans=min(ans,min(st[u][i],st[v][i]));
			u=fa[u][i]; v=fa[v][i];
		}
	}
	return min(ans,min(st[u][0],st[v][0]));
}
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0); cout.tie(0);
	cin>>n>>m;
	for(int i=1;i<=n;i++) id[i]=i;
	for(int i=0;i<20;i++) st[0][i]=1e18;
	for(int i=1;i<=m;i++){
		int u,v;
		cin>>u>>v;
		add(u,v,1); add(v,u,0);
		add(v,u,1); add(u,v,0);
	}
	solve(1,n);
	deep[1]=1; fa[1][0]=0; st[1][0]=1e18;
	dfs_tree(1,0);
	int ans=0;
	for(int i=1;i<=n;i++){
		for(int j=i+1;j<=n;j++) ans+=query(i,j);
		
	}
	cout<<ans;
	return 0;
} 
```
:::
此题比较特殊，边权为 $1$，所以时间复杂度 $O(nm+n^2\log n)$。
