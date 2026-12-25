首先跑一个完整的替换序列出来，假设 $u$ 在 $t_u$ 时刻被删除。

“拉黑”一个人等价于将其子树中所有人从序列中删除，所以一个点 $u$ 的最优策略是找到一个 $v$ 点使得 $v$ 不是 $u$ 的祖先并且 $v$ 子树中的点在 $1\sim t_u$ 中出现次数尽可能多。

按照 $t_u$ 从小到大的顺序做。维护出现次数可以用树链剖分，而树剖没有修改的点自然就是可以被选择的 $v$，用线段树维护即可。

时间复杂度 $O(n\log^2 n)$，使用 `LCT` 可以优化到 $O(n\log n)$ 但没必要。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long
#define lson (u<<1)
#define rson (u<<1|1)
const ll N=300007;
ll n,m,p[N],son[N],sz[N],dfn[N],timer,top[N],ans[N],val[N<<2],tag[N<<2],w[N],id[N];
vector<ll> to[N];
priority_queue<pair<ll,ll> > pq;
void add(int u,int v){val[u]+=v;tag[u]+=v;}
void pushdown(int u){
	if (tag[u]){
		add(lson,tag[u]);add(rson,tag[u]);tag[u]=0;
	}
}
void modify(int u,int l,int r,int L,int R,int v){
	if (L<=l&&r<=R){
		add(u,v);return;
	}
	int mid=l+r>>1;pushdown(u);
	if (L<=mid) modify(lson,l,mid,L,R,v);
	if (R>mid) modify(rson,mid+1,r,L,R,v);
	val[u]=max(val[lson],val[rson]);
}
ll query(int u,int l,int r,int L,int R){
	if (L<=l&&r<=R) return val[u];
	int mid=l+r>>1;pushdown(u);
	if (R<=mid) return query(lson,l,mid,L,R);
	if (L>mid) return query(rson,mid+1,r,L,R);
	return max(query(lson,l,mid,L,R),query(rson,mid+1,r,L,R));
}
void dfs(int u,int t){
	top[u]=t;dfn[u]=++timer;
	if (son[u]){
		dfs(son[u],t);
		for (auto v:to[u]) if (v!=son[u]) dfs(v,v);
	}
}
int main(){
	ios::sync_with_stdio(false);cin.tie(0);cout.tie(0);
	cin>>n>>m;
	for (int i=2;i<=n;++i){cin>>p[i];to[p[i]].emplace_back(i);}
	for (int i=1;i<=n;++i){sz[i]=1;cin>>w[i];}
	pq.push(make_pair(w[1],1));
	while(!pq.empty()){
		int u=pq.top().second;pq.pop();
		id[++timer]=u;
		for (auto v:to[u]) pq.push(make_pair(w[v],v));
	}
	timer=0;
	for (int i=n;i>1;--i){
		sz[p[i]]+=sz[i];
		if (sz[i]>sz[son[p[i]]]) son[p[i]]=i;
	}
	dfs(1,1);
	for (int i=1;i<=n;++i){
		int u=id[i],v=u,lst=n;
		while(u){
			int t=top[u];
			modify(1,1,n,dfn[t],dfn[u],1);
			if (dfn[u]<lst) ans[v]=max(ans[v],query(1,1,n,dfn[u]+1,lst));
			lst=dfn[t]-1;
			u=p[t];
		}
		ans[v]=i-1-ans[v];
	}
	while(m--){
		int x;cin>>x;cout<<ans[x]<<' ';
	}
	cout<<'\n';
	return 0;
}
```
