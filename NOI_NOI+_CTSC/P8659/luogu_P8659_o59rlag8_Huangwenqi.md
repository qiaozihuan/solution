如果这道题只有操作 1 和操作 3 那么这就是线段树板子了，但从操作 2 的区间复制可以看出这道题需要可持久化平衡树来做，~~因为本人太菜不会别的~~所以本题解使用无旋 Treap。

操作 1 和操作 3 可以通过简单的再平衡树上加懒惰标记来做，这里就不再过多赘述。

重点看操作 2，如果你做了 [P5586](/problem/P5586)，那么你可能会把区间切成 $5$ 块，但很可惜，这道题目并没有保证两端区间没有交集。

所以我们先把区间切成这样：
![取出源区间](https://cdn.luogu.com.cn/upload/image_hosting/ed5t9oi9.webp)
取出源区间 $B$。

再将其切成这样：
![替换区间](https://cdn.luogu.com.cn/upload/image_hosting/3weo5x36.webp)
扔掉目标区间 $E$ 换成 $B$ 就完成了。

如果就这么交上，那么大抵会是 [这样](https://www.luogu.com.cn/record/312326025)。

显然，我们的空间复杂度是错误的。

这时候，我们可以通过重构整棵树并去掉多余节点的方式来降低空间占用。

具体实现就是跑一遍中序遍历再用和线段树建树极其相似的树高 $\log n$ 方式建树。

这样这道题就结束了。


:::info[代码]
```cpp
// 头文件及快读略
typedef long long ll;
typedef unsigned long long ull;
typedef pair<int,int> pii;
constexpr int N=1e5+10,mod=1e9+7;
mt19937 rnd(chrono::steady_clock::
	now().time_since_epoch().count());
class FHQ_Treap{
private:
	struct Node{
		int l,r,siz;
		ll val,sum;
		ll tag,pri;
	}tr[N<<4];
	int rt,tot;
	int st[N],tp;
	inline int clone(int id){
		tr[++tot]=tr[id];
		return tot;
	}
	inline int newNode(ll x){
		tr[++tot]={0,0,1,x,x,0,rnd()};
		return tot;
	}
	inline void pushup(int id){
		tr[id].siz=tr[tr[id].l].siz+tr[tr[id].r].siz+1;
		tr[id].sum=tr[tr[id].l].sum+tr[tr[id].r].sum+tr[id].val;
	}
	inline void mark(int id,ll tag){
		tr[id].sum+=tr[id].siz*tag,
		tr[id].val+=tag,tr[id].tag+=tag;
	}
	inline void pushdown(int id){
		if(!tr[id].tag) return;
		if(tr[id].l) tr[id].l=clone(tr[id].l),
			mark(tr[id].l,tr[id].tag);
		if(tr[id].r) tr[id].r=clone(tr[id].r),
			mark(tr[id].r,tr[id].tag);
		tr[id].tag=0;
	}
	void split(int id,int& l,int& r,int k){
		if(!id) return l=r=0,void();
		id=clone(id),pushdown(id);
		if(tr[tr[id].l].siz+1<=k)
			l=id,split(tr[id].r,tr[id].r,r,
				k-tr[tr[id].l].siz-1); 
		else r=id,split(tr[id].l,l,tr[id].l,k);
		pushup(id);
	}
	int merge(int l,int r){
		if(!l||!r) return l^r;
		pushdown(l),pushdown(r);
		if(tr[l].pri>tr[r].pri)
			return l=clone(l),tr[l].r=merge(tr[l].r,r),
				pushup(l),l;
		else return r=clone(r),tr[r].l=merge(l,tr[r].l),
			pushup(r),r;
	}
	void dfs(int id){
		if(!id) return;
		pushdown(id);
		dfs(tr[id].l);
		st[++tp]=tr[id].val;
		dfs(tr[id].r);
	}
	int _build(int l,int r,int* a){
		if(l>r) return 0;
		int mid=l+r>>1;
		int nd=newNode(a[mid]);
		tr[nd].l=_build(l,mid-1,a);
		tr[nd].r=_build(mid+1,r,a);
		return pushup(nd),nd;
	}
public:
	inline int size(){return tot;}
	inline void build(int l,int r,int* a){
		rt=_build(l,r,a);
	}
	inline ll query(int L,int R){
		int l,mid,r;
		split(rt,l,r,R);
		split(l,l,mid,L-1);
		ll res=tr[mid].sum;
		rt=merge(merge(l,mid),r);
		return res;
	}
	inline void add(int L,int R,int k){
		int l,mid,r;
		split(rt,l,r,R);
		split(l,l,mid,L-1);
		mark(mid,k);
		rt=merge(merge(l,mid),r);
	}
	inline void copyRange(int l1,int r1,int l2,int r2){
		int len=r1-l1+1;
		if(l1==l2) return;
		int A,B,C,D,E,F,src;
		split(rt,A,B,l2-1);
		split(B,B,C,len);
		int org=merge(merge(A,B),C);
		split(org,D,E,l1-1);
		split(E,E,F,len);
		rt=merge(merge(D,B),F);
	}
	inline void rebuild(){
		tp=0,dfs(rt),tot=rt=0;
		rt=_build(1,tp,st);
	}
	inline void print(){
		tp=0,dfs(rt);
		for(int i=1;i<=tp;i++)
			cerr<<st[i]<<' ';
		cerr<<'\n';
	}
};
FHQ_Treap tree;
int n,m;
int a[N];
signed main(){
	read(n,n,m);
	for(int i=1;i<=n;i++) read(a[i]);
	tree.build(1,n,a);
	for(int i=1,opt,x,y,z,w;i<=m;i++){
		read(opt);
		switch(opt){
			case 1:
				read(x,y,z);
				tree.add(x,y,z);
				break;
			case 2:
				read(x,y,z,w);
				tree.copyRange(x,y,z,w);
				break;
			case 3:
				read(x,y);
				write(tree.query(x,y),'\n');
				break;
		}
		if(tree.size()>9e5) tree.rebuild();
	}
	return 0;
}
```

:::
