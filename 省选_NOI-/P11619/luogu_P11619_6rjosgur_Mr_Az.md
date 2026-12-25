# PumpkinOI Round 1 T4 种南瓜

验题人题解。

标签：**线段树分治**

### Solution:

考虑没有删除操作时如何维护答案，即每次加入一个区间 $[l,r]$。不合法的情况当且仅当加入的时候，之前存在有区间与当前 $[l,r]$ 有交且不包含，这是一个经典的**二维偏序**问题。只需要用两颗线段树分别维护以此处为右端点最大的左端点和以此处为左端点的最小右端点判断即可。支持区间取 $\max/\min$，单点查询即可。

考虑加入删除操作，我们会发现每一个加区间操作影响的是一段时间区间，考虑**线段树分治**。

我们对时间这一维建一颗线段树，树的每一个节点存储的信息是在**这个时间区间内的操作区间**。求答案只需要遍历整颗线段树，维护两颗线段树，每次进入一个节点的时候把所有区间全部加进去，直到叶子结点。这样我们就可以保证在走到叶子结点的时候，两颗线段树里全都是在这一段时间存在的操作区间的影响。

如果此时仍然没有出现矛盾，则在这个时间时刻是合法的。但如果在加区间的过程中出现了不合法的情况，那么这一个时间时刻是不合法的。对应的输出即可。

一个小优化，如果在走到一个节点（维护的时间区间是 $[l,r]$）时已经出现了矛盾，则说明 $[l,r]$ 这段时间内的所有操作**全部都是不合法的**。此时直接跳出即可。

对于离开这个节点的撤销操作，只需要维护一个栈存储线段树内**哪些点被修改了以及其原来的值**，离开的时候回溯成进入该节点时的状态即可。

#### 时间复杂度

遍历线段树复杂度 $O(n\log n)$，每一个节点内用线段树判断合法复杂度 $O(\log n)$，则总时间复杂度为 $O(n \log^2 n)$。

### Code:

```cpp
int n,m,q;
int pos[N];
struct node{int l,r,L,R;};
vector<node> a;
#define mid (l+r>>1)
namespace mx{//维护区间最大值 支持区间取 max，单点查询
	vector<pii> cl;
	struct tree{
		int val;
		#define val(p) t[p].val
	}t[N*4];
	inline void clear(int p){
		while(cl.size()>p){
			auto [x,y]=cl[cl.size()-1];cl.pop_back();
			val(x)=y;
		}
	}//撤销操作
	inline void cg(int p,int k){if(val(p)<k) cl.pb({p,val(p)}),val(p)=k;}
	inline void spread(int p){
		if(val(p)){
			cg(ls,val(p)),cg(rs,val(p));
			cl.pb({p,val(p)}),val(p)=0;
		}
	}
	void change(int p,int l,int r,int L,int R,int k){
		if(L<=l&&r<=R){cg(p,k);return ;}
		spread(p);
		if(L<=mid) change(ls,l,mid,L,R,k);
		if(R>mid)  change(rs,mid+1,r,L,R,k);
		return ;
	}
	int ask(int p,int l,int r,int pos){
		if(l==r&&l==pos) return val(p);
		int res=0;
		spread(p);
		if(pos<=mid) res=ask(ls,l,mid,pos);
		else res=max(res,ask(rs,mid+1,r,pos));
		return res;
	}
	#undef val
}
namespace mn{//维护区间最小值 支持区间取 min，单点查询
	vector<pii> cl;
	struct tree{
		int val;
		#define val(p) t[p].val
	}t[N*4];
	inline void build(int p,int l,int r){
		val(p)=INF;
		if(l==r) return ;
		build(ls,l,mid);build(rs,mid+1,r);
	}
	inline void clear(int p){
		while(cl.size()>p){
			auto [x,y]=cl[cl.size()-1];cl.pop_back();
			val(x)=y;
		}
	}//撤销操作
	inline void cg(int p,int k){if(val(p)>k) cl.pb({p,val(p)}),val(p)=k;}
	inline void spread(int p){
		if(val(p)!=INF){
			cg(ls,val(p)),cg(rs,val(p));
			cl.pb({p,val(p)}),val(p)=INF;
		}
	}
	void change(int p,int l,int r,int L,int R,int k){
		if(L<=l&&r<=R){cg(p,k);return ;}
		spread(p);
		if(L<=mid) change(ls,l,mid,L,R,k);
		if(R>mid)  change(rs,mid+1,r,L,R,k);
		return ;
	}
	int ask(int p,int l,int r,int pos){
		if(l==r&&l==pos) return val(p);
		int res=INF;
		spread(p);
		if(pos<=mid) res=ask(ls,l,mid,pos);
		else res=min(res,ask(rs,mid+1,r,pos));
		return res;
	}
	#undef val
}
struct tree{
	vector<pii> a;
	#define sq(p) t[p].a
}t[N*4];
void add(int p,int l,int r,int L,int R,pii a){
	if(L<=l&&r<=R){sq(p).pb(a);return ;}
	if(L<=mid) add(ls,l,mid,L,R,a);
	if(R>mid)  add(rs,mid+1,r,L,R,a);
	return ;
}	
void ask(int p,int l,int r){
	int mx1=mx::cl.size(),mn1=mn::cl.size();//初始栈的状态
	for(auto [ll,rr]:sq(p)){
		if(ll!=rr){
			int t1=mx::ask(1,1,n,rr),t2=mn::ask(1,1,n,ll);
			if(ll<t1||rr>t2){
				for(rint i=l;i<=r;i++) puts("No");
				goto clean;
			}//在其中某一处不合法的时候，直接对于 [l,r] 全部输出 No
			mx::change(1,1,n,ll,rr-1,ll);
			mn::change(1,1,n,ll+1,rr,rr);
		}
	}
	if(l==r) puts("Yes");//到叶子结点都合法，则输出 Yes
	else{
		ask(ls,l,mid);
		ask(rs,mid+1,r);
	}
	clean:
	mx::clear(mx1);mn::clear(mn1);//回溯
}
#undef sq
#undef mid
signed main(){
	read(n,q);
	for(rint i=1,op,l,r;i<=q;i++){
		read(op);
		if(op==1){
			read(l,r);
			a.pb({l,r,i,q});
			pos[i]=m;m++;
		}
		else{
			read(l);
			a[pos[l]].R=i-1;
		}
	}
	for(auto [l,r,L,R]:a) add(1,1,q,L,R,{l,r});//存在时间区间 [L,R]，操作区间 [l,r]
	mn::build(1,1,n);//最小值线段树初始化为 inf
	ask(1,1,q);
	return 0;
}
```
