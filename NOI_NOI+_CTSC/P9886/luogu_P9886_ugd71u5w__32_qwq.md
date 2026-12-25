首先对于每个连通块显然会选择出现次数最多的颜色。然后的话这个就是最基本的答案，显然断一条边只会让答案只增不减，所以考虑计算增加量。

容易发现只有断掉桥的时候答案才会变化，然后转化成了求子树内和排掉子树的出现最多的颜色次数，直接用 DSU on Tree 即可。

然后注意缩点之后每个点的大小不一定是 $1$，所以找的是带权的重儿子。

```cpp
#include<bits/stdc++.h>
#define endl '\n'
using namespace std;
const int N=1e5+5;
int T,n,m,tot,fa[N],a[N],dfn[N],low[N],cnt,root[N],ans[N],res,ret,siz[N],son[N];
bool flg[N],vis[N];
vector<pair<int,int> > G1[N],G2[N];
vector<int> v[N];
int LINE;
struct SegmentTree{
	int t[N<<2];
	#define ls p<<1
	#define rs p<<1|1
	void update(int p,int l,int r,int pos,int val){
		if(l==r){
			t[p]+=val;
			return;
		}
		int mid=l+r>>1;
		if(pos<=mid) update(ls,l,mid,pos,val);
		else update(rs,mid+1,r,pos,val);
		t[p]=max(t[ls],t[rs]);
	}
}f,g;
int find(int x){ return fa[x]=(fa[x]==x?x:find(fa[x])); }
void tarjan(int u,int fa){
	low[u]=dfn[u]=++tot;
	for(auto H:G1[u]){
		int v=H.first,id=H.second;
		if(id==fa) continue;
		if(!dfn[v]){
			tarjan(v,id);
			low[u]=min(low[u],low[v]);
			if(dfn[u]<low[v]) flg[id]=1;
		} else low[u]=min(low[u],dfn[v]);
	}
}
void dfs(int u){
	vis[u]=1;
	for(auto p:v[u]) f.update(1,1,100000,p,1);
	siz[u]=v[u].size(),son[u]=0;
	for(auto H:G2[u]){
		if(vis[H.first]) continue;
		dfs(H.first);
		siz[u]+=siz[H.first];
		if(siz[H.first]>siz[son[u]]) son[u]=H.first;
	}
}
void clear(int u,int fa){
	for(auto p:v[u]) f.update(1,1,100000,p,-1);
	for(auto H:G2[u]){
		if(H.first==fa) continue;
		clear(H.first,u);
	}
}
void clean(int u,int fa){
	for(auto p:v[u]){
		g.update(1,1,100000,p,-1);
		f.update(1,1,100000,p,1);
	}
	for(auto H:G2[u]){
		if(H.first==fa) continue;
		clean(H.first,u);
	}
}
void work(int u,int fa){
	for(auto p:v[u]){
		g.update(1,1,100000,p,1);
		f.update(1,1,100000,p,-1);
	}
	for(auto H:G2[u]){
		if(H.first==fa) continue;
		work(H.first,u);
	}
}
void DSU(int u,int fa){
	if(son[u]){
		for(auto H:G2[u]){
			if(H.second==fa||H.first==son[u]) continue;
			DSU(H.first,H.second);
			clean(H.first,u);
		}
		for(auto H:G2[u]){
			if(H.second==fa||H.first!=son[u]) continue;
			DSU(H.first,H.second);
		}
		for(auto H:G2[u]){
			if(H.second==fa||H.first==son[u]) continue;
			work(H.first,u);
		}
	}
	for(auto p:v[u]){
		g.update(1,1,100000,p,1);
		f.update(1,1,100000,p,-1);
	}
	if(fa) ans[fa]=g.t[1]+f.t[1]-ret;
}
int main(){
	ios::sync_with_stdio(false);
	cin.tie(0),cout.tie(0);
	cin>>T;
	while(T--){
		cin>>n>>m;
		for(int i=1;i<=n;++i) cin>>a[i];
		for(int i=1,u,v;i<=m;++i){
			cin>>u>>v;
			G1[u].emplace_back(make_pair(v,i));
			G1[v].emplace_back(make_pair(u,i));
		}
		for(int i=1;i<=n;++i) if(!dfn[i]) tarjan(i,0);
		for(int i=1;i<=n;++i) fa[i]=i;
		for(int i=1;i<=n;++i) for(auto H:G1[i]) if(!flg[H.second]) fa[find(i)]=find(H.first);
		for(int i=1;i<=n;++i) root[i]=++cnt;
		for(int i=1;i<=n;++i) v[find(i)].emplace_back(a[i]);
		for(int i=1;i<=n;++i) for(auto H:G1[i]) if(flg[H.second]) G2[find(i)].emplace_back(make_pair(find(H.first),H.second));
		++LINE;
		for(int i=1;i<=n;++i) if(!vis[i]&&find(i)==i){
			dfs(i);
			ret=f.t[1];
			res+=ret;
			DSU(i,0);
			clean(i,0);
			clear(i,0);
		}
		for(int i=1;i<=m;++i){
			cout<<ans[i]+res;
			if(i!=m) cout<<' ';
		}
		cout<<endl;
		tot=cnt=res=0;
		for(int i=1;i<=m;++i) flg[i]=ans[i]=0;
		for(int i=1;i<=n;++i){
			low[i]=dfn[i]=vis[i]=0;
			G1[i].clear(),G1[i].shrink_to_fit();
			G2[i].clear(),G2[i].shrink_to_fit();
			v[i].clear(),v[i].shrink_to_fit();
		}
	}
	return 0;
}
```
