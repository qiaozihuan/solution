[自己的最小割树讲解。](https://www.luogu.com.cn/article/6rtcnvid)

此题求的是不同的最小割数，拿个桶或者 $\text{map}$ 统计即可。

时间复杂度 $O(n^3m+n^2\log n)$，由于跑不满，所以可以通过。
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
	if(l>=r) return;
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
map<int,int> mp;
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0); cout.tie(0);
	cin>>n>>m;
	for(int i=1;i<=n;i++) id[i]=i;
	for(int i=0;i<20;i++) st[0][i]=1e18;
	for(int i=1;i<=m;i++){
		int u,v,w;
		cin>>u>>v>>w;
		add(u,v,w); add(v,u,0);
		add(v,u,w); add(u,v,0);
	}
	solve(1,n);
	deep[1]=1; fa[1][0]=0; st[1][0]=1e18;
	dfs_tree(1,0);
	int cnt=0;
	for(int i=1;i<=n;i++){
		for(int j=i+1;j<=n;j++){
			int cut=query(i,j);
			if(!mp[cut]){
				cnt++; mp[cut]=1; 
			}
		}
	}
	cout<<cnt;
	return 0;
} 
```
:::
