观察操作 4 可知本题无法用普通文艺平衡树做，所以我们需要可持久化文艺平衡树。

**注**：本题解默认读者会最普通的可持久化文艺平衡树，如果没有学过，可以先看 [【模板】可持久化文艺平衡树](https://www.luogu.com.cn/problem/P5055)。

先看操作：

1. **区间求和**：在平衡树的结点中多统计一个 $sum$ 表示这颗子树所表示的区间的和。
2. **区间推平**：加一个懒标记，在分裂和合并时下传，注意在下传时同步更新节点值和区间和。因为可能全赋 $0$，所以用 $-1$ 表示没有推平标记。
3. **区间加**：和上一个一样，没什么好说的。若区间推平前有区间加标记，就不用管了。
4. **区间复制**：把区间分为 5 段，把其中一个区间同时合并到两个位置，这也是我们需要可持久化的原因。
5. **区间交换**：和区间复制一样，分成五段，合并时交换即可。
6. **区间翻转**：没什么好说的，和文艺平衡树板子一样，加标记就行。推平前若有翻转标记也不用管了。
7. **输出整个序列**：由于这是一棵二叉搜索树，跑一边中序遍历即可。
8. **强制在线**：进行操作一是不要忘了更新 $last$。

:::info[代码]
其中 ```XXXa``` ```XXXm``` ```XXXr``` 分别表示加操作，推平操作和反转操作。

```rebuild``` 是卡空间用的。

本代码使用按字数大小随机合并，没有存固定的优先级。

```cpp
// 头文件及快读略
typedef long long ll;
typedef unsigned long long ull;
typedef pair<int,int> pii;
constexpr int N=3e5+10,mod=1e9+7;
mt19937 rnd(chrono::steady_clock::
	now().time_since_epoch().count());
int gen(int l,int r){
	return uniform_int_distribution<int>(l,r)(rnd);
}
class FHQ_Treap{
private:
	struct Node{
		int l,r,siz;
		int val,sum;
		int taga,tagm,tagr;
	}tr[N<<4];
	int rt,tot;
	int st[N],tp;
	inline int clone(int id){ // 克隆节点
		tr[++tot]=tr[id];
		return tot;
	}
	inline int newNode(int x){ // 新建节点
		tr[++tot]={0,0,1,x,x,0,-1,0};
		return tot;
	}
	inline void pushup(int id){ // 上传
		tr[id].siz=tr[tr[id].l].siz+tr[tr[id].r].siz+1;
		tr[id].sum=((tr[tr[id].l].sum+tr[tr[id].r].sum)%mod+
			tr[id].val)%mod;
	}
	inline void markm(int id,int tagm){
		tr[id].sum=1ll*tr[id].siz*tagm%mod,
		tr[id].val=tr[id].tagm=tagm,
		tr[id].taga=tr[id].tagr=0;
	}
	inline void marka(int id,int taga){
		tr[id].sum=(tr[id].sum+1ll*tr[id].siz*taga%mod)%mod,
		tr[id].val=(tr[id].val+taga)%mod,
		tr[id].taga=(tr[id].taga+taga)%mod;
	}
	inline void markr(int id){
		tr[id].tagr^=1;
	}
	inline void pushdown(int id){ // 下穿标记，记得判断子树是否存在
		if(!tr[id].taga&&tr[id].tagm==-1&&!tr[id].tagr)
			return;
		if(tr[id].l) tr[id].l=clone(tr[id].l);
		if(tr[id].r) tr[id].r=clone(tr[id].r);
		if(~tr[id].tagm){
			if(tr[id].l) markm(tr[id].l,tr[id].tagm);
			if(tr[id].r) markm(tr[id].r,tr[id].tagm);
			tr[id].tagm=-1;
		}
		if(tr[id].taga){
			if(tr[id].l) marka(tr[id].l,tr[id].taga);
			if(tr[id].r) marka(tr[id].r,tr[id].taga);
			tr[id].taga=0;
		}
		if(tr[id].tagr){
			swap(tr[id].l,tr[id].r);
			if(tr[id].l) markr(tr[id].l);
			if(tr[id].r) markr(tr[id].r);
			tr[id].tagr=0;
		}
	}
	void split(int id,int& l,int& r,int k){
		if(!id) return l=r=0,void();
		id=clone(id),pushdown(id); // 注意这里要克隆
		if(tr[tr[id].l].siz+1<=k)
			l=id,split(tr[id].r,tr[id].r,r,
				k-tr[tr[id].l].siz-1);
		else r=id,split(tr[id].l,l,tr[id].l,k);
		pushup(id);
	}
	int merge(int l,int r){
		if(!l||!r) return l^r;
		pushdown(l),pushdown(r);
 // 下面记得克隆
		if(gen(0,tr[l].siz+tr[r].siz-1)<tr[l].siz)
			return l=clone(l),tr[l].r=merge(tr[l].r,r),
				pushup(l),l;
		else return r=clone(r),tr[r].l=merge(l,tr[r].l),
			pushup(r),r;
	}
	void dfs(int id){ // 中序遍历
		if(!id) return;
		pushdown(id);
		dfs(tr[id].l);
		st[++tp]=tr[id].val;
		dfs(tr[id].r);
	}
	int _build(int l,int r,int* a){ // 把树建得平衡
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
	inline int query(int L,int R){
		int l,mid,r;
		split(rt,l,r,R);
		split(l,l,mid,L-1);
		int res=tr[mid].sum;
		rt=merge(merge(l,mid),r);
		return res;
	}
	inline void modify(int L,int R,int k){
		int l,mid,r;
		split(rt,l,r,R);
		split(l,l,mid,L-1);
		markm(mid,k);
		rt=merge(merge(l,mid),r);
	}
	inline void add(int L,int R,int k){
		int l,mid,r;
		split(rt,l,r,R);
		split(l,l,mid,L-1);
		marka(mid,k);
		rt=merge(merge(l,mid),r);
	}
	inline void copyRange(int l1,int r1,int l2,int r2){
		bool dir=(l1<l2);
		int la=l1,ra=r1,lb=l2,rb=r2;
		if(!dir) swap(la,lb),swap(ra,rb);
		int A,B,C,D,E;
		split(rt,A,E,rb);
		split(A,A,D,lb-1);
		split(A,A,C,ra);
		split(A,A,B,la-1);
		int S=dir?B:D;
		rt=merge(merge(A,merge(S,C)),merge(S,E));
	}
	inline void swapRange(int l1,int r1,int l2,int r2){
		int la=l1,ra=r1,lb=l2,rb=r2;
		if(la>lb) swap(la,lb),swap(ra,rb);
		int A,B,C,D,E;
		split(rt,A,E,rb);
		split(A,A,D,lb-1);
		split(A,A,C,ra);
		split(A,A,B,la-1);
		rt=merge(merge(A,merge(D,C)),merge(B,E));
	}
	inline void reverse(int L,int R){
		int l,mid,r;
		split(rt,l,r,R);
		split(l,l,mid,L-1);
		markr(mid);
		rt=merge(merge(l,mid),r);
	}
	inline void rebuild(){
		tp=0,dfs(rt),tot=rt=0;
		rt=_build(1,tp,st);
	}
	inline void print(){
		tp=0,dfs(rt),tot=rt=0;
		for(int i=1;i<=tp;i++)
			write(st[i],' ');
	}
};
FHQ_Treap tree;
int n,m,lans,a[N];
signed main(){
	read(n,m);
	for(int i=1;i<=n;i++) read(a[i]);
	tree.build(1,n,a);
	for(int i=1,opt,x,y,z,w;i<=m;i++){
		read(opt);
		switch(opt){
			case 1:
				read(x,y);
				x^=lans,y^=lans;
				write(lans=tree.query(x,y),'\n');
				break;
			case 2:
				read(x,y,z);
				x^=lans,y^=lans,z^=lans;
				tree.modify(x,y,z);
				break;
			case 3:
				read(x,y,z);
				x^=lans,y^=lans,z^=lans;
				tree.add(x,y,z);
				break;
			case 4:
				read(x,y,z,w);
				x^=lans,y^=lans,z^=lans,w^=lans;
				tree.copyRange(x,y,z,w);
				break;
			case 5:
				read(x,y,z,w);
				x^=lans,y^=lans,z^=lans,w^=lans;
				tree.swapRange(x,y,z,w);
				break;
			case 6:
				read(x,y);
				x^=lans,y^=lans;
				tree.reverse(x,y);
				break;
		}
		if(tree.size()>3e6) tree.rebuild();
	}
	tree.print();
	return 0;
}
```
:::
