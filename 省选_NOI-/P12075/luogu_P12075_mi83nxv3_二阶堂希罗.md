考虑我们模拟一遍流程，对于模拟过程中的每个点，在他之后成为根的结点一定对他没有影响（除非你把当前点变成 $0$，但没有任何意义不是吗）。

我们将一个点的值变成 $0$，那么其子树中每个点都只会在最后成为根节点，当前点成为根节点的时间会前移，前移的量等于变成 $0$ 的那个点其子树中先于当前点成为根节点的点的数量。

维护一个点子树中有几个点成为根节点过。每次一个点成为根节点会给他的所有祖先增加，考虑树剖加线段树。

查询维护值需要抛开当前点到 $1$ 这条路径上所有点（不能把祖先的值变成 $0$）这个用树剖也是好做的。

下附代码：

```cpp
#include<iostream>
#include<cstdio>
#include<vector>
#include<queue>
#define int long long
#define PII pair<int,int>
using namespace std;
int n,Q,f[300005],a[300005],ans[300005],dep[300005],dfn[300005],nfd[300005],tot,siz[300005],son[300005],top[300005];
vector<int>s[300005];
struct node{
	int mx,lz;
}tr[2400005];
void dfs(int x,int fa){
	siz[x]=1;dep[x]=dep[fa]+1;
	for(int i=0;i<s[x].size();i++){
		int y=s[x][i];
		if(y==fa) continue;
		dfs(y,x);siz[x]+=siz[y];
		if(siz[y]>siz[son[x]]) son[x]=y;
	}
}
void dfs2(int x,int fa,int tp){
	top[x]=tp;dfn[x]=++tot,nfd[tot]=x;
	if(son[x]) dfs2(son[x],x,tp);
	for(int i=0;i<s[x].size();i++){
		int y=s[x][i];
		if(y==fa||y==son[x]) continue;
		dfs2(y,x,y);
	}
}
void pushup(int k){
	tr[k].mx=max(tr[k*2].mx,tr[k*2+1].mx);
}
void pushdown(int k){
	if(tr[k].lz){
		tr[k*2].mx+=tr[k].lz;tr[k*2+1].mx+=tr[k].lz;
		tr[k*2].lz+=tr[k].lz,tr[k*2+1].lz+=tr[k].lz;
		tr[k].lz=0;
	}
}
void update(int k,int l,int r,int x,int y,int v){
	if(r<x||l>y) return;
	if(x<=l&&r<=y){
		tr[k].mx+=v;tr[k].lz+=v;
		return; 
	}
	int mid=(l+r)/2;
	pushdown(k);
	update(k*2,l,mid,x,y,v);update(k*2+1,mid+1,r,x,y,v);
	pushup(k);
}
int query(int k,int l,int r,int x,int y){
	if(y<x) return 0;
	if(r<x||l>y) return 0;
	if(x<=l&&r<=y) return tr[k].mx;
	int mid=(l+r)/2;
	pushdown(k);
	return max(query(k*2,l,mid,x,y),query(k*2+1,mid+1,r,x,y));
}
signed main(){
	ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);
	cin>>n>>Q;
	for(int i=2;i<=n;i++){
		cin>>f[i];
		s[f[i]].push_back(i);
		s[i].push_back(f[i]);
	}
	for(int i=1;i<=n;i++) cin>>a[i];
	dfs(1,0);dfs2(1,0,1);
	priority_queue<PII>q;q.push({a[1],1});
	int num=0;
	while(q.size()){
		int x=q.top().second;q.pop();
		int u=x,mx=0,lst=n;
		while(u){
			mx=max(mx,query(1,1,n,dfn[u]+1,lst));
			lst=dfn[top[u]]-1;
			u=f[top[u]];
		}
		ans[x]=num-mx;
		u=x;
		while(u){
			update(1,1,n,dfn[top[u]],dfn[u],1);
			u=f[top[u]];
		}
		for(int i=0;i<s[x].size();i++){
			int y=s[x][i];
			if(y==f[x]) continue;
			q.push({a[y],y});
		}
		num++;
	}
	while(Q--){
		int x;cin>>x;
		cout<<ans[x]<<' ';
	}
	cout<<'\n';
	return 0;
} 
```
