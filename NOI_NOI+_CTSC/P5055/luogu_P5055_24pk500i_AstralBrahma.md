## 1. 算法介绍
由于文艺平衡树的适用性是平衡树的变种中比较多的，所以说考虑对其进行持久化操作。

注意到 Treap 和 Splay 比较复杂，所以说下面的代码使用 FHQ 进行。

:::warning{open}
在 UOJ 上有大佬测过，FHQ 跑的是最慢的，而且在持久化的时候，时间复杂度无法证明，即无法保证 $\cal O(\log n)$ 的单次操作。

但是此问题只会出现于自我复制这种操作出现的时候，其余并不会有。因此可以放心使用。
:::

---

可持久化的一个关键点就是在于不动之间的数据。FHQ 给出了一个即为简单的路径复制的结构。

我们考虑对于每一次操作都分裂一个新的点来。举个例子，我们现在要做 split 操作，对于当前的节点 $rt$，我们直接开一个新的变量 $cur$ 节点把 $rt$ 的所有信息全部复制过来。然后接下来就在 $cur$ 上做操作。

这种操作其实就是最为经典的用空间换时间。每一次操作都会更新 $\log n$ 个点出来，换句话说整体的空间差不多会达到 $10^7$ 这个量级，很吓人啊，但是跑的确实是不慢。

---

## 2. 正确性证明

可持久化 FHQ 的时间复杂度分析非常稳定。由于它不依赖均摊分析，而是基于随机优先级保证的期望平衡，因此在可持久化后依然能保持优秀的性能。以下是详细的求证分析：

1. FHQ Treap 的所有基本操作（插入、删除、区间修改等）都是基于 split（分裂）和 merge（合并）这两个核心函数实现的。

   期望树高： FHQ Treap 通过为每个节点分配随机优先级，并满足堆性质，确保了在一棵含有 $n$ 个节点的树中，任何一个节点到根节点的路径长度（即树高）的期望值为 $O(\log n)$。

   Split 操作： 每次 split 过程实际上是沿着树的一条路径向下递归。由于期望树高为 $O(\log n)$，该操作的期望时间复杂度为 $O(\log n)$。

   Merge 操作： merge 操作同样是沿着树的路径进行，其递归深度取决于两棵子树的高度，期望时间复杂度同样为 $O(\log n)$。
2. 在可持久化实现中（通常使用路径复制技术），每当我们需要修改一个节点时，不直接修改原节点，而是新建一个节点并复制其信息。

   时间复杂度： 每次 split 或 merge 过程中涉及到的修改点仅限于递归路径上的节点。因为路径长度期望为 $O(\log n)$，所以每次操作新建的节点数量也是 $O(\log n)$ 级别。

结论： 可持久化 FHQ Treap 的单次操作（如 insert，delete，query）期望时间复杂度依然是 $O(\log n)$。
## 3. 代码实现

```cpp
#include<bits/stdc++.h>
#define ll long long
#define lson(x) tree[x].ls
#define rson(x) tree[x].rs
using namespace std;
const int MAXN=2e7+10;
const int LIM=1e8+251662;
mt19937 rnd(time(0));
inline int rand(){return rnd()&LIM;}
int n,nodek,root[MAXN];
ll last;
struct FHQ_Tree{
	int ls,rs;
	int siz,tag;
	ll val,sum;
	int dat;
}tree[MAXN];
namespace FHQ{
	inline int build(ll val){
		tree[++nodek].val=val;
		tree[nodek].sum=val;
		tree[nodek].siz=1;
		tree[nodek].dat=rand();
		return nodek;
	}
	inline int copy(int rt){
		tree[++nodek]=tree[rt];
		return nodek;
	}
	inline void push_up(int rt){
		tree[rt].siz=tree[lson(rt)].siz+tree[rson(rt)].siz+1;
		tree[rt].sum=tree[lson(rt)].sum+tree[rson(rt)].sum+tree[rt].val;
	}
	inline void push_down(int rt){
		if (tree[rt].tag){
			if (lson(rt))lson(rt)=copy(lson(rt));
			if (rson(rt))rson(rt)=copy(rson(rt));
			swap(lson(rt),rson(rt));
			if (lson(rt))tree[lson(rt)].tag^=1;
			if (rson(rt))tree[rson(rt)].tag^=1;
			tree[rt].tag=0;
		}
	}
	inline void split(int rt,int val,int &x,int &y){
		if (!rt)return x=y=0,void();
		push_down(rt);
		int cur=copy(rt);
		if (tree[lson(cur)].siz+1<=val)x=cur,split(rson(cur),val-tree[lson(cur)].siz-1,rson(cur),y);
		else y=cur,split(lson(cur),val,x,lson(cur));
		push_up(cur);
	}
	inline int merge(int x,int y){
		if (!x||!y)return x+y;
		if (tree[x].dat>tree[y].dat){
			push_down(x);
			int cur=copy(x);
			rson(cur)=merge(rson(cur),y);
			push_up(cur);
			return cur;
		}else {
			push_down(y);
			int cur=copy(y);
			lson(cur)=merge(x,lson(cur));
			push_up(cur);
			return cur;
		}
	}
	inline void insert(int &root,int p,int val){
		int x,y;
		split(root,p,x,y);
		root=merge(merge(x,build(val)),y);
	}
	inline void del(int &root,int p){
		int x,y,z;
		split(root,p-1,x,y),split(y,1,y,z);
		root=merge(x,z);
	}
	inline void reverse(int &root,int l,int r){
		int x,y,z;
		split(root,l-1,x,y),split(y,r-l+1,y,z);
		if (y)tree[y].tag^=1;
		root=merge(merge(x,y),z);
	}
	inline ll query_sum(int &root,int l,int r){
		int x,y,z;
		split(root,l-1,x,y),split(y,r-l+1,y,z);
		ll res=tree[y].sum;
		root=merge(merge(x,y),z);
		return res;
	}
}
namespace yixing{
	inline void Main(){
		cin>>n;
		root[0]=0;
		for (int i=1;i<=n;i++){
			int v,op;cin>>v>>op;
			root[i]=root[v];
			if (op==1){
				ll p,x;cin>>p>>x;
				p^=last,x^=last;
				FHQ::insert(root[i],p,x);
			}else if (op==2){
				ll p;cin>>p;
				p^=last;
				FHQ::del(root[i],p);
			}else if (op==3){
				ll l,r;cin>>l>>r;
				l^=last,r^=last;
				FHQ::reverse(root[i],l,r);
			}else if (op==4){
				ll l,r;cin>>l>>r;
				l^=last,r^=last;
				last=FHQ::query_sum(root[i],l,r);
				cout<<last<<"\n";
			}
		}
	}
}
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	yixing::Main();
	return 0;
}
```
