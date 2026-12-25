这个题竟然还能写题解 /jy。

来学习一下吉司机线段树。

首先这个操作 2 非常扯，我们显然把他变成区间加和区间 chkmax，操作 1 也可以变成区间加 $-\inf$ 和区间和 $c$ chkmax，操作 3 相当于求区间 min 的个数，也就是我们需要做：

1. 区间加
2. 区间 chkmax
3. 查询区间 min 信息

这是裸的吉司机线段树板子。

吉司机线段树大致是说，我维护节点的最小值 $mn$ 和严格次小值 $se$，然后我每次对区间做 $a_i=\max(a_i,v)$ 的时候，我们进行一个分讨：

- $v\le mn$，无事发生
- $mn<v<se$，显然只会影响到 $mn$ 的取值，我们更新 $mn$ 即可。
- $se\le v$，无法直接更新，递归处理。

然后这个东西复杂度是 $O(q\log^2n)$ 的，证明很麻烦，在此略去。

然后就结束了。
```
#define int long long
const int N=3e5+5,inf=1e17;
int n,m,T;
int a[N];
struct Node{int c,v,se;}tr[N<<2];
struct Tag{int v,sv;}lazy[N<<2];
#define mid ((l+r)>>1)
#define lson u<<1,l,mid
#define rson u<<1|1,mid+1,r
#define root 1,1,n
Node operator+(Node x,Node y){
	Node z; z.c=0;
	z.v=min(x.v,y.v);
	if(z.v==x.v)z.c+=x.c;
	if(z.v==y.v)z.c+=y.c;
	z.se=inf;
	if(x.v !=z.v)chkmin(z.se,x.v );
	if(x.se!=z.v)chkmin(z.se,x.se);
	if(y.v !=z.v)chkmin(z.se,y.v );
	if(y.se!=z.v)chkmin(z.se,y.se);
	return z;
}
void pushup(int u){
	tr[u]=tr[u<<1]+tr[u<<1|1];
}
void cover(int u,Tag v){
	tr[u].v+=v.v,tr[u].se+=(tr[u].se!=inf)*v.sv;
	lazy[u].v+=v.v,lazy[u].sv+=v.sv;
}
void pushdown(int u){
	int mn=min(tr[u<<1].v,tr[u<<1|1].v),tmp=lazy[u].sv;
	Tag lv=lazy[u],rv=lazy[u];
	if(tr[u<<1  ].v!=mn)lv.v=tmp;
	if(tr[u<<1|1].v!=mn)rv.v=tmp;
	cover(u<<1,lv),cover(u<<1|1,rv);
	lazy[u].sv=lazy[u].v=0;
}
void add(int u,int l,int r,int x,int y,int v){
	if(x<=l&&r<=y)return cover(u,Tag{v,v});
	pushdown(u);
	if(x<=mid)add(lson,x,y,v);
	if(y> mid)add(rson,x,y,v);
	pushup(u);
}
void modify(int u,int l,int r,int x,int y,int v){
	if(tr[u].v>=v)return ;
	if(x<=l&&r<=y){
		if(tr[u].se>v)return cover(u,Tag{v-tr[u].v,0});
		pushdown(u);
		modify(lson,x,y,v);
		modify(rson,x,y,v);
		return pushup(u);
	}
	pushdown(u);
	if(x<=mid)modify(lson,x,y,v);
	if(y> mid)modify(rson,x,y,v);
	pushup(u);
}
Node query(int u,int l,int r,int x,int y){
	if(x<=l&&r<=y)return tr[u];
	pushdown(u);
	if(y<=mid)return query(lson,x,y);
	if(x> mid)return query(rson,x,y);
	return query(lson,x,y)+query(rson,x,y);
}
void build(int u,int l,int r){
	if(l==r)return (void)(tr[u]={1,a[l],inf});
	build(lson),build(rson);
	pushup(u);
}
signed main(){
	n=read(),m=read();
	for(int i=1;i<=n;i++)a[i]=read();
	build(root);
	while(m--){
		int o=read(),l=read(),r=read(); Node res;
		if(o==1)add(root,l,r,-inf),modify(root,l,r,read());
		if(o==2)add(root,l,r,read()),modify(root,l,r,0);
		if(o==3)res=query(root,l,r),printf("%lld\n",res.v?0:res.c);
	}
}
```
