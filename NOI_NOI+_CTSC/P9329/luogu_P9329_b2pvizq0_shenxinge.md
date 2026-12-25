一个比较套路的做法。

考虑贪心，你肯定只会取路径上银币从小到大排序后的一段前缀，所以直接主席树维护根到 $u$ 的所有检查点的银币的桶，然后树上差分得到 $u$ 和 $v$ 路径上的桶，主席树上二分查找最多能支付的银币个数，然后只需要考虑金币数量是否够用即可。

时间复杂度 $O(n \log{n})$，空间复杂度 $O(n \log{n})$。

```
#include<bits/stdc++.h>
#define int long long
using namespace std; constexpr int maxn(1e5+10),maxv(1e9);
int n,m,q,f[maxn]; vector<pair<int,int> > vec[maxn]; vector<int> cost[maxn];
int dep[maxn],sz[maxn],son[maxn],rt[maxn],segcnt,top[maxn],fa[maxn];
struct tree_node{ int ls,rs,cnt,sum; }tr[maxn<<5];
#define ls(x) tr[x].ls
#define rs(x) tr[x].rs
#define cnt(x) tr[x].cnt
#define sum(x) tr[x].sum
#define lson(x) l,mid,ls(x)
#define rson(x) mid+1,r,rs(x)
inline void push_up(int rt){
	cnt(rt)=cnt(ls(rt))+cnt(rs(rt)),
	sum(rt)=sum(ls(rt))+sum(rs(rt));
}
inline int new_node(int x){
	int rt=++segcnt; tr[rt]=tr[x]; return rt;
}
inline void insert(int p,int l,int r,int &rt){
	rt=new_node(rt); if(l==r) return cnt(rt)++,sum(rt)+=l,void();
	int mid=(l+r)>>1; if(p<=mid) insert(p,lson(rt)); else insert(p,rson(rt));
	push_up(rt);
}
inline int query(int k,int y,int z,int l,int r,int rt){
	int lcnt=cnt(ls(rt))+cnt(ls(y))-2*cnt(ls(z)),
		lsum=sum(ls(rt))+sum(ls(y))-2*sum(ls(z)),
		mid=(l+r)>>1;
	if(l==r) return min(k/l,cnt(rt)+cnt(y)-2*cnt(z));
	if(lsum<=k) return lcnt+query(k-lsum,rs(y),rs(z),rson(rt));
	else return query(k,ls(y),ls(z),lson(rt));
}
#define root(x) 1,maxv,rt[x]
inline void dfs(int u,int fa){ dep[u]=dep[fa]+1,::fa[u]=fa,sz[u]=1;
	for(auto E:vec[u]){ int v,id; tie(v,id)=E; if(v==fa) continue;
		rt[v]=rt[u],f[v]=f[u]; for(int x:cost[id]) insert(x,root(v)),f[v]++;
		dfs(v,u); sz[u]+=sz[v]; if(sz[son[u]]<sz[v]) son[u]=v;
	}
}
inline void get_top(int u,int top){ ::top[u]=top; if(son[u]) get_top(son[u],top);
	for(auto E:vec[u]){ int v,id; tie(v,id)=E; if(v==son[u]||v==fa[u]) continue;
		get_top(v,v);
	}
}
inline int LCA(int u,int v){
	while(top[u]^top[v]){
		if(dep[top[u]]<dep[top[v]]) swap(u,v);
		u=fa[top[u]];
	} if(dep[u]>dep[v]) swap(u,v);
	return u;
}
signed main(){
	ios::sync_with_stdio(false),cin.tie(nullptr),cout.tie(nullptr);
	cin >> n >> m >> q;
	for(int i=1,u,v;i<n;i++)
		cin >> u >> v,
		vec[u].emplace_back(v,i),
		vec[v].emplace_back(u,i);
	for(int i=1,p,c;i<=m;i++)
		cin >> p >> c,cost[p].push_back(c);
	dfs(1,0),get_top(1,1);
	for(int i=1,u,v,lca,x,y;i<=q;i++){
		cin >> u >> v >> x >> y,lca=LCA(u,v);
		int ack=f[u]+f[v]-2*f[lca]-query(y,rt[v],rt[lca],root(u));
		if(x<ack) cout << "-1\n"; else cout << x-ack << '\n';
	}
	return 0;
}
```
