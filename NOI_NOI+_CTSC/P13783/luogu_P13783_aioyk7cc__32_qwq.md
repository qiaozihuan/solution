做法讲得差不多了，来点不同的维护方法。

一共有两种操作：

- 查询树链最大值。

- 树链 chkmin。

重链剖分。

一操作很简单，直接用 ST 表查询就行了。

对于二操作，你直接 chkmax 是 $O(n\log^2n) $ 的，但是树剖之后注意到其实是 $O(n\log n)$ 次插入，$O(n)$ 次查询，所以对于没有删除的操作单独维护最小值就行了，剩下的 `multiset` 即可。

::::info[code]
```cpp
#include<bits/stdc++.h>
#define inf 0x3f3f3f3f
#define endl '\n'
using namespace std;
const int N=5e5+5;
int T,n,m,u[N],v[N],l[N],r[N],tot,siz[N],son[N],dep[N],fa[N],top[N],dfn[N],Log[N],st[20][N],id[N],ans[N];
vector<int> G[N],Son[N];
vector<pair<int,int> > p[N],vec[N];
multiset<int> s;
int qmax(int l,int r){
	int k=Log[r-l+1];
	return max(st[k][l],st[k][r-(1<<k)+1]);
}
void dfs1(int u){
	siz[u]=1,son[u]=0;
	for(auto v:G[u]){
		if(v==fa[u]) continue;
		fa[v]=u,dep[v]=dep[u]+1;
		dfs1(v);
		siz[u]+=siz[v];
		if(siz[v]>siz[son[u]]) son[u]=v;
	}
}
void dfs2(int u,int t){
	dfn[u]=++tot,top[u]=t;
	Son[t].emplace_back(u);
	if(son[u]) dfs2(son[u],t);
	for(auto v:G[u]){
		if(v==fa[u]||v==son[u]) continue;
		dfs2(v,v);
	}
}
int ask(int u,int v){
	int ans=0;
	while(top[u]!=top[v]){
		if(dep[top[u]]>dep[top[v]]) swap(u,v);
		ans=max(ans,qmax(dfn[top[v]],dfn[v]));
		v=fa[top[v]];
	}
	if(u==v) return ans;
	if(dep[u]>dep[v]) swap(u,v);
	return max(ans,qmax(dfn[u]+1,dfn[v]));
}
void update(int u,int v,int w){
	while(top[u]!=top[v]){
		if(dep[top[u]]>dep[top[v]]) swap(u,v);
		p[v].emplace_back(make_pair(w,0));
		v=fa[top[v]];
	}
	if(u==v) return;
	if(dep[u]>dep[v]) swap(u,v);
	p[u].emplace_back(make_pair(w,-1));
	p[v].emplace_back(make_pair(w,1));
}
int main(){
	ios::sync_with_stdio(false);
	cin.tie(0),cout.tie(0);
	cin>>T;
	for(int i=2;i<=5e5;++i) Log[i]=Log[i>>1]+1;
	while(T--){
		cin>>n>>m;
		for(int i=1;i<=m;++i){
			cin>>u[i]>>v[i]>>l[i]>>r[i];
			if(i<n){
				G[u[i]].emplace_back(v[i]);
				G[v[i]].emplace_back(u[i]);
			}
		}
		dfs1(1),dfs2(1,1);
		for(int i=1;i<n;++i){
			if(dep[u[i]]>dep[v[i]]) swap(u[i],v[i]);
			id[v[i]]=i,st[0][dfn[v[i]]]=l[i];
		}
		for(int i=1;i<=Log[n];++i) for(int j=1;j+(1<<i)-1<=n;++j) st[i][j]=max(st[i-1][j],st[i-1][j+(1<<i-1)]);
		for(int i=n;i<=m;++i){
			l[i]=max(l[i],ask(u[i],v[i]));
			update(u[i],v[i],r[i]);
		}
		for(int i=1;i<=n;++i){
			if(top[i]!=i) continue;
			s.clear();
			int minx=inf;
			reverse(Son[i].begin(),Son[i].end());
			for(auto u:Son[i]){
				for(auto pr:p[u])
					if(pr.second==1) s.emplace(pr.first);
					else if(pr.second==0) minx=min(minx,pr.first);
					else s.erase(s.lower_bound(pr.first));
				if(u!=1){
					r[id[u]]=min(r[id[u]],minx);
					if(!s.empty()) r[id[u]]=min(r[id[u]],*s.begin());
				}
			}
		}
		for(int i=1;i<=m;++i) vec[l[i]].emplace_back(r[i],i);
		priority_queue<pair<int,int>,vector<pair<int,int> >,greater<pair<int,int> > > q;
		bool flg=1;
		for(int i=1;i<=m;++i){
			for(auto p:vec[i]) q.emplace(p);
			if(q.empty()){
				cout<<"No"<<endl;
				flg=0;
				break;
			}
			if(q.top().first<i){
				cout<<"No"<<endl;
				flg=0;
				break;
			}
			ans[q.top().second]=i;
			q.pop();
		}
		if(flg){
			cout<<"Yes"<<endl;
			for(int i=1;i<=m;++i) cout<<ans[i]<<' ';
			cout<<endl;
		}
		tot=0;
		for(int i=1;i<=n;++i){
			G[i].clear(),G[i].shrink_to_fit();
			Son[i].clear(),Son[i].shrink_to_fit();
			p[i].clear(),p[i].shrink_to_fit();
			fa[i]=0;
		}
		for(int i=1;i<=m;++i) vec[i].clear(),vec[i].shrink_to_fit();
	}
	return 0;
}
```
