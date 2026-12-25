数据结构大乱炖，这也太好玩了。

题目就是矩阵数颜色，一般数颜色的扫描线、莫队之类的不能直接上，考虑使用 bitset 来做。

我们对于行猫树分治，对于列用线段树维护区间 bitset，也就是说，当我们扫到区间 $[l,r]$ 的时候，处理所有跨过 $mid$ 的询问，把询问离线下来按照到 $mid$ 的距离排序，在向线段树里面加元素的过程中得到左右两边的 bitset，两边 bitset 的取或即可，在向线段树里面加元素的时候，直接修改比较不优，由于每个位置都有元素，我们直接暴力重构即可。

线段树重构的复杂度是 $O(\frac{n^3\log n}{w})$，查询的复杂度是 $O(\frac{qn\log n}w)$。

总复杂度 $O(\frac{n^3\log n}{w}+\frac{qn\log n}w)$，很暴力但是能过。
```
const int N=2e3+5,M=5e5+5,inf=1e9+7;
int n,m,T;
int a[N][N];
struct Query{int lx,rx,ly,ry;}q[M]; 
#define Bit bitset<N>
Bit tr[N<<2];
Bit ans[M];
#define mid ((l+r)>>1)
#define lson u<<1,l,mid
#define rson u<<1|1,mid+1,r
#define root 1,1,n
void pushup(int u){
	tr[u]=tr[u<<1]|tr[u<<1|1];
}
void clear(int u,int l,int r){
	if(l==r)return (void)(tr[u].reset());
	clear(lson),clear(rson);
	pushup(u);
}
void rebuild(int u,int l,int r,int pos){
	if(l==r)return (void)(tr[u][a[pos][l]]=1);
	rebuild(lson,pos),rebuild(rson,pos);
	pushup(u);
}
Bit query(int u,int l,int r,int x,int y){
	if(x<=l&&r<=y)return tr[u];
	if(x> mid)return query(rson,x,y);
	if(y<=mid)return query(lson,x,y);
	return query(lson,x,y)|query(rson,x,y);
}
vector<int> qq[N];
void solve(int l,int r,vector<int>& qry){
	if(l==r){
		rebuild(root,l);
		for(int v:qry)ans[v]|=query(root,q[v].ly,q[v].ry);
		clear(root);
		return ;
	}
	for(int v:qry)
		if(q[v].lx<=mid && q[v].rx>mid)
			qq[q[v].lx].pb(v),
			qq[q[v].rx].pb(v);
	for(int i=mid;i>=l;i--){
		rebuild(root,i);
		for(int v:qq[i])ans[v]|=query(root,q[v].ly,q[v].ry);
		qq[i].clear();
	}
	clear(root);
	for(int i=mid+1;i<=r;i++){
		rebuild(root,i);
		for(int v:qq[i])ans[v]|=query(root,q[v].ly,q[v].ry);
		qq[i].clear();
	}
	clear(root);
	vector<int> lq,rq;
	for(int v:qry)if(q[v].rx<=mid)lq.pb(v);
	for(int v:qry)if(q[v].lx> mid)rq.pb(v);
	solve(l,mid,lq);
	solve(mid+1,r,rq);
}
int main(){
	n=read();
	for(int i=1;i<=n;i++)for(int j=1;j<=n;j++)a[i][j]=read();
	m=read();
	for(int i=1;i<=m;i++)q[i].lx=read(),q[i].rx=read(),q[i].ly=read(),q[i].ry=read();
	vector<int> qry;
	for(int i=1;i<=m;i++)qry.pb(i);
	solve(1,n,qry);
	for(int i=1;i<=m;i++)printf("%d\n",(int)ans[i].count());
	return 0;
}
//  Think twice,code once
```
