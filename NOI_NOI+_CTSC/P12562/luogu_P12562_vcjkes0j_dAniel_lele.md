首先考虑 $2$ 操作求距离一条链最近的黑点怎么算。取出链 LCA 设为 $l$，对于每个点维护向下最近的黑点距离 $dis_x$，那么距离链最近的黑点距离就是 $\min(\min_{x\in u\to l}dis_x,\min_{x\in v\to l}dis_x,\min_{x\in l\to 1}(dis_x+dep_l-dep_x))$，最后一项也就是 $\min_{x\in l\to 1}(dis_x-dep_x)+dep_l$。

于是我们实际上要维护 $dis_x$ 和 $dis_x-dep_x$，查询一条链所有点这两个值的 $\min$。考虑重链剖分，并改为维护 $dis_x$ 为轻子树中最近的黑点。假设我们要查询的链被剖成的重链上的一段是 $x\to y$（$x$ 较深），那么 $x\to y$ 中的 $dis_x$ 或 $dis_x-dep_x$ 可以直接统计。设重链底部为 $p$，考察 $p\to x$ 的答案，其中一个点 $q$ 带来的贡献是 $dis_q+dep_q-dep_x$（或 $dis_q-dep_x$）。于是我们额外维护 $dis_x+dep_x$ 即可。

接下来考虑修改，我们只需要在每次跳轻链的时候将 $dep_v-dep_x$ 贡献给 $dis_x$ 即可，可删堆维护之。总复杂度 $O(n\log^2n)$。

```cpp
#include <bits/stdc++.h>
#define int long long
#define double long double
#define mid ((l+r)>>1)
using namespace std;
vector<int> vc[200005];
int siz[200005],hson[200005],ff[200005],dep[200005],n;
void dfs0(int now,int fa){
	ff[now]=fa,dep[now]=dep[fa]+1,siz[now]=1;
	for(auto v:vc[now]){
		if(v==fa) continue;
		dfs0(v,now);
		if(siz[v]>siz[hson[now]]) hson[now]=v;
		siz[now]+=siz[v];
	}
}
int top[200005],dfn[200005],ord[200005],cnt,ed[200005];
void dfs1(int now,int fa){
	dep[now]=dep[fa]+1;
	if(!top[now]) top[now]=now;
	dfn[now]=++cnt; ord[cnt]=now; ed[top[now]]=cnt;
	if(hson[now]) top[hson[now]]=top[now],dfs1(hson[now],now);
	for(auto v:vc[now]){
		if(v==fa||v==hson[now]) continue;
		dfs1(v,now);
	}
}
struct deletable_heap{
	priority_queue<int,vector<int>,greater<int>> add,del;
	void push(int i){
		add.push(i);
	}
	void pull(int i){
		del.push(i);
	}
	int top(){
		while(!del.empty()&&add.top()==del.top()) add.pop(),del.pop();
		if(!add.empty()) return add.top();
		return 1e9;
	}
}pq[200005];
struct sgt{
	int f[1000005],g[1000005],h[1000005];
	void pushup(int i){
		f[i]=min(f[i<<1],f[i<<1|1]);
		g[i]=min(g[i<<1],g[i<<1|1]);
		h[i]=min(h[i<<1],h[i<<1|1]);
	}
	void build(int i,int l,int r){
		if(l==r){
			f[i]=pq[ord[l]].top();
			g[i]=pq[ord[l]].top()-dep[ord[l]];
			h[i]=pq[ord[l]].top()+dep[ord[l]];
//			cout<<l<<" "<<ord[l]<<" "<<h[i]<<"add\n";
			return ;
		}
		build(i<<1,l,mid),build(i<<1|1,mid+1,r);
		pushup(i);
	}
	void change(int i,int l,int r,int pos){
		if(l==r){
			f[i]=pq[ord[l]].top();
			g[i]=pq[ord[l]].top()-dep[ord[l]];
			h[i]=pq[ord[l]].top()+dep[ord[l]];
//			cout<<l<<" "<<ord[l]<<" "<<h[i]<<"add\n";
			return ;
		}
		if(pos<=mid) change(i<<1,l,mid,pos);
		else change(i<<1|1,mid+1,r,pos);
		pushup(i);
	}
	int qryf(int i,int l,int r,int ql,int qr){
		if(ql>qr) return 1e9;
		if(ql<=l&&r<=qr) return f[i];
		if(qr<=mid) return qryf(i<<1,l,mid,ql,qr);
		if(ql>mid) return qryf(i<<1|1,mid+1,r,ql,qr);
		return min(qryf(i<<1,l,mid,ql,qr),qryf(i<<1|1,mid+1,r,ql,qr)); 
	}
	int qryg(int i,int l,int r,int ql,int qr){
		if(ql>qr) return 1e9;
		if(ql<=l&&r<=qr) return g[i];
		if(qr<=mid) return qryg(i<<1,l,mid,ql,qr);
		if(ql>mid) return qryg(i<<1|1,mid+1,r,ql,qr);
		return min(qryg(i<<1,l,mid,ql,qr),qryg(i<<1|1,mid+1,r,ql,qr)); 
	}
	int qryh(int i,int l,int r,int ql,int qr){
		if(ql>qr) return 1e9;
		if(ql<=l&&r<=qr) return h[i];
		if(qr<=mid) return qryh(i<<1,l,mid,ql,qr);
		if(ql>mid) return qryh(i<<1|1,mid+1,r,ql,qr);
		return min(qryh(i<<1,l,mid,ql,qr),qryh(i<<1|1,mid+1,r,ql,qr)); 
	}
}tree;
int sta[200005];
void add(int pos){
	int len=0;
	while(pos!=0){
		pq[pos].push(len);
		tree.change(1,1,n,dfn[pos]);
		len+=dep[pos]-dep[ff[top[pos]]];
		pos=ff[top[pos]];
	}
}
void del(int pos){
	int len=0;
	while(pos!=0){
		pq[pos].pull(len);
		tree.change(1,1,n,dfn[pos]);
		len+=dep[pos]-dep[ff[top[pos]]];
		pos=ff[top[pos]];
	}
}
int qry(int u,int v){
	int minv=1e18,qlen=0;
	//query u->v
	{
		while(top[u]!=top[v]){
			if(dep[top[u]]<dep[top[v]]) swap(u,v);
//			cout<<top[u]<<" "<<u<<" ";
			minv=min(minv,tree.qryf(1,1,n,dfn[top[u]],dfn[u]));
			minv=min(minv,tree.qryh(1,1,n,dfn[u],ed[top[u]])-dep[u]);
//			cout<<minv<<"\n";
			qlen+=dep[u]-dep[ff[top[u]]];
			u=ff[top[u]];
		}
		if(dep[u]>dep[v]) swap(u,v);
		qlen+=dep[v]-dep[u];
		minv=min(minv,tree.qryf(1,1,n,dfn[u],dfn[v]));
		minv=min(minv,tree.qryh(1,1,n,dfn[v],ed[top[u]])-dep[v]);
//		cout<<tree.qryf(1,1,n,dfn[v],ed[top[u]])<<" "<<tree.qryh(1,1,n,dfn[v],ed[top[u]])<<"  ";
//		cout<<minv<<"\n";
	}
	//query lca->1
	int len=0;
	while(u!=0){
		minv=min(minv,tree.qryg(1,1,n,dfn[top[u]],dfn[u])+dep[u]+len);
		minv=min(minv,tree.qryh(1,1,n,dfn[u],ed[top[u]])-dep[u]+len);
		len+=dep[u]-dep[ff[top[u]]];
		u=ff[top[u]];
	}
//	cout<<minv<<"\n";
	return minv*2+qlen;
}
signed main(){
	ios::sync_with_stdio(false);
	cin.tie(0),cout.tie(0);
	int q; cin>>n>>q;
	for(int i=1;i<n;i++){
		int u,v; cin>>u>>v;
		vc[u].push_back(v);
		vc[v].push_back(u);
	}
	dfs0(1,0); dfs1(1,0); tree.build(1,1,n);
	while(q--){
		int opt; cin>>opt;
		if(opt==1){
			int x; cin>>x;
			if(sta[x]^1) add(x);
			else del(x);
			sta[x]^=1;
		}
		else{
			int u,v; cin>>u>>v;
			int ret=qry(u,v);
			if(ret>n*2) cout<<-1<<"\n";
			else cout<<ret<<"\n";
		}
	}
	return 0;
}
```
