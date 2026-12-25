### [P8528 [Ynoi2003] 铃原露露](https://www.luogu.com.cn/problem/P8528)

考虑对于 $(x,y,z=\text{lca}(x,y))$，如果 $a_x<a_z< a_y$ 那么不会对不合法区间造成贡献，否则：

* 若 $a_z<a_x<a_y$，则对于 $l\in(a_z,a_x],r\ge a_y$ 的区间不合法。
* 若 $a_x<a_y<a_z$，则对于 $l\le a_x,r\in[a_y,a_z)$ 的区间不合法。

可以想到一个树上启发式合并的过程，维护每个点子树内 $a$ 集合，当 $x,y$ 在 $z$ 处合并时，插入不合法的区间。

由于不合法的区间是包含 $x,y$ 而不包含 $z$，所以当 $x$ 合并到 $S$ 集合中时，只要查找 $a_x$ 在 $S$ 中的前驱与后继即可。

每次合并一个节点产生 $O(1)$ 个支配对，所以支配点对的数量是 $O(n\log n)$。

接下来的问题形如给一个矩形加，然后查询矩形内为 $0$ 的位置个数。

扫描线以后，就是区间加，差分后查询区间为 $0$ 的个数的历史和。使用线段树维护。

具体来说，我们维护维护区间最小值、最小值的个数、$0$ 的个数的历史和。

标记需要维护加标记、历史标记。历史标记表示区间内最小值会对历史和贡献多少次。

下传历史标记时需要知道哪些子区间是原先的最小值，因此上传时需要记录区间最值由哪些子区间转移而来。

每次如果全局的最小值为 $0$，则对树根的历史标记加 $1$。

时间复杂度 $O(n\log ^2n+q\log n)$。

代码：

```cpp
int n,m,a[N],sz[N],son[N];
vi g[N];

void dfs_1(int x) {
	sz[x]=1;
	for(int v:g[x]) {
		dfs_1(v);
		sz[x]+=sz[v];
		if(sz[v]>sz[son[x]]) son[x]=v;
	}
} 
vector<pair<pi,int> > upd[N];
void insert_2(int v1,int v2,int z) {
	if(v1<z&&z<v2) return;
	if(v2<z) upd[v2].pb({{1,v1},1}),upd[z].pb({{1,v1},-1});
	else upd[v2].pb({{z+1,v1},1});
}
void insert(set<int> &x,int y,int z) {
	auto p=x.lower_bound(y);
	if(p!=x.begin()) insert_2(*prev(p),y,z);
	if(p!=x.end()) insert_2(y,*p,z);
}
void dfs_2(int x,set<int> &y) {
	if(son[x]) dfs_2(son[x],y);
	for(int v:g[x]) if(v!=son[x]) {
		set<int> z;
		dfs_2(v,z);
		for(int i:z) insert(y,i,a[x]);
		for(int i:z) y.insert(i);
	}
	y.insert(a[x]);
	return;
}
#define ls (x<<1)
#define rs (ls|1)
#define mid ((l+r)>>1)
int mn[N*4],cnt[N*4],tag[N*4],from[N*4],his[N*4];
ll s[N*4];
void pushup(int x) {
	mn[x]=min(mn[ls],mn[rs]);
	if(mn[ls]<mn[rs]) from[x]=ls;
	else if(mn[rs]<mn[ls]) from[x]=rs;
	else from[x]=0;
	cnt[x]=(mn[x]==mn[ls]?cnt[ls]:0)+(mn[x]==mn[rs]?cnt[rs]:0);
	s[x]=s[ls]+s[rs];
}
void pushdown(int x,int l,int r) {
	mn[x]+=tag[x];
	s[x]+=(ll)his[x]*cnt[x];
	if(l<r) {
		tag[ls]+=tag[x],tag[rs]+=tag[x];
		if(!from[x]||from[x]==ls) his[ls]+=his[x];
		if(!from[x]||from[x]==rs) his[rs]+=his[x];
	}
	tag[x]=his[x]=0;
}
void make(int x,int l,int r) {
	if(l==r) {
		cnt[x]=1;
		return;
	}
	make(ls,l,mid),make(rs,mid+1,r);
	pushup(x);
}
void update(int x,int l,int r,int L,int R,int y) {
	if(L<=l&&r<=R) {
		tag[x]+=y;
		pushdown(x,l,r);
		return;	
	}
	pushdown(x,l,r);
	if(R<l||r<L) return;
	update(ls,l,mid,L,R,y),update(rs,mid+1,r,L,R,y);
	pushup(x);
}
ll query(int x,int l,int r,int L,int R) {
	if(R<l||r<L) return 0;
	pushdown(x,l,r);
	if(L<=l&&r<=R) return s[x];
	return query(ls,l,mid,L,R)+query(rs,mid+1,r,L,R);
}
ll ans[N];
vector<pair<pi,pi> > q[N];
signed main(){
	read(n,m);
	fo(i,1,n) read(a[i]);
	fo(i,2,n) {
		int x; read(x);
		g[x].pb(i);
	}
	dfs_1(1);
	set<int> y;
	dfs_2(1,y);
	fo(i,1,m) {
		int l,r; read(l,r);
		q[l-1].pb({{l,r},{i,-1}});
		q[r].pb({{l,r},{i,1}});
		ans[i]-=(ll)(r-l+1)*(r-l)/2;
	}
	make(1,1,n);
	fo(i,1,n) {
		for(auto j:upd[i]) update(1,1,n,j.fi.fi,j.fi.se,j.se);
		if(mn[1]==0) his[1]++;
		for(auto j:q[i]) ans[j.se.fi]+=j.se.se*query(1,1,n,j.fi.fi,j.fi.se);
	}
	fo(i,1,m) write(ans[i],'\n');
	return 0;
}
```
