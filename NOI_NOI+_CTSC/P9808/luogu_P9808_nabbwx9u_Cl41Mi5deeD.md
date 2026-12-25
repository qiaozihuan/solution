提供一个不太一样的做法。

把城堡称作关键点，一次修改对答案的新增贡献为两倍的该点与先前所有关键点的距离之和。

为查询这个距离和考虑一个换根状物，关键点到根的距离 $sum$ 是好求的，对于询问点 $u$ 到所有关键点的距离和可以认为是经过了它根链上的 $dep_u$ 次换根实现的。具体地，设节点 $u$ 子树内的关键点个数为 $cnt_u$，则从点 $u$ 到它的一个儿子 $v$ 的换根为（设连接着它俩的边权为 $w$）：

$$
Ans_v=Ans_u-w*cnt_v+(cnt_1-cnt_v)*w\\
=Ans_u+w*cnt_1-2*w*cnt_v
$$

一次询问用 $sum$ 从根跑到 $u$ 统计边上的贡献即可，考虑如何动态维护每个边的式子。

一次修改会影响树上所有边的式子，但是发现式子可以按照树上点的类型分别处理，比如说现在把点 $u$ 变成关键点，那么：
- $cnt_1$ 增 1。
- 点 $u$ 包括自身的根链上所有点 $v$ 的 $cnt_v$ 增 1，进而每条边的贡献净扣一个边权。
- 除了这些点以外的其他点 $v$ 的 $cnt_v$ 不变，相当于它们对应边的贡献净增一个边权。

考虑对原树进行树链剖分，线段树维护 $dfn_u$ 区间的边权和与答案，对于根链上的需要减贡献的点会，其 $dfn_u$ 形成 $O(\log n)$ 个不相交的连续段，进而剩余的点应该是 $[1,n]$ 对那些段的补集，个数也是 $O(\log n)$ 级别的，直接把扣的区间按左端点排序然后修改即可，复杂度 $O(n\log^2n)$。


放一下核心部分。

```cpp
struct Segment_Tree{
	#define ls(p) p<<1
	#define rs(p) p<<1|1
	struct TREE{
		int l,r;
		int dsum,ans,tag;
	}tree[MAXN<<2];
	inline void push_up(int p){
		tree[p].dsum=tree[ls(p)].dsum+tree[rs(p)].dsum;
		tree[p].ans=tree[ls(p)].ans+tree[rs(p)].ans;
	}
	inline void build(int l,int r,int p){
		tree[p].l=l,tree[p].r=r;
		if(l==r){
			int u=rk[l];
			tree[p].dsum=Val[u];//这个就是点父亲到它的边权。
			return ;
		}
		int mid=l+r>>1;
		build(l,mid,ls(p));
		build(mid+1,r,rs(p));
		push_up(p);
	}
	inline void spread(int p){
		if(tree[p].tag){
			tree[ls(p)].ans+=tree[p].tag*tree[ls(p)].dsum;
			tree[rs(p)].ans+=tree[p].tag*tree[rs(p)].dsum;
			tree[ls(p)].tag+=tree[p].tag;
			tree[rs(p)].tag+=tree[p].tag;
			tree[p].tag=0;
		}
	}
	inline void modify(int l,int r,int k,int p){
		if(l>r)return ;
		if(tree[p].l>=l&&tree[p].r<=r){
			tree[p].ans+=k*tree[p].dsum;
			tree[p].tag+=k;
			return ;
		}
		int mid=tree[p].l+tree[p].r>>1;
		spread(p);
		if(l<=mid)modify(l,r,k,ls(p));
		if(r>mid)modify(l,r,k,rs(p));
		push_up(p);
	}
	inline int query(int l,int r,int p){
		if(tree[p].l>=l&&tree[p].r<=r)return tree[p].ans;
		spread(p);
		int mid=tree[p].l+tree[p].r>>1;
		int res=0;
		if(l<=mid)res+=query(l,r,ls(p));
		if(r>mid)res+=query(l,r,rs(p));
		return res;
	}
}ST;
pii stac[MAXN];
int tot;
inline void update(int x){//把根链上减的区间存一下
	while(x){
		ST.modify(dfn[top[x]],dfn[x],-1,1);
		stac[++tot]=mp(dfn[top[x]],dfn[x]);
		x=father[top[x]];
	}
}
int BAS;
inline void modify(int u){
	BAS+=dis[u];
	++cnt;
	ST.modify(dfn[u]+1,dfn[u]+siz[u]-1,1,1);
	tot=0;
	if(dfn[u]+1<=dfn[u]+siz[u]-1)stac[tot=1]=mp(dfn[u]+1,dfn[u]+siz[u]-1);
	update(u);
	sort(stac+1,stac+1+tot);//剩下的排个序一加
	int L=1,R=0;
	for(int i=1;i<=tot;i++){
		R=stac[i].fi-1;
		if(R>=L)ST.modify(L,R,1,1);
		L=stac[i].se+1;
	}
	R=n;
	if(R>=L)ST.modify(L,R,1,1);
}
inline int getans(int x){
	int res=0;
	while(x){
		res+=ST.query(dfn[top[x]],dfn[x],1);
		x=father[top[x]];
	}
	return res+BAS;
}
signed main(){
	n=read(),q=read();
	for(int i=1,u,v,w;i<n;i++){
		u=read(),v=read(),w=read();
		add(u,v,w);
		add(v,u,w);
	}
	dfs1(1,0);
	dfs2(1,1);
	ST.build(1,n,1);
	modify(1ll);
	for(int i=1,x;i<=q;i++){
		x=read();
		modify(x);
		ans+=2*getans(x);
		writeln(ans);
	}
	return 0;
}
```
