# 题意

给 $n$ 个可重集，进行 $m$ 次操作

- 操作 $1$ 向第 $l$ 到 $r$ 的每个集合插入 $k$ 元素。
- 操作 $2$ 查询 $l$ 到 $r$ 的所有元素中最大的元素 $k$，并在这些集合内删除 $k$。
- 操作 $3$ 查询 $l$ 到 $r$ 的所有元素中最大的一个 $k$ 并输出。

-----------

对比线段树模板，只是把单个元素替换成了一个对应的集合。所以考虑怎么把线段树模板魔改一下来解决这道题。

- 我们要求的是元素最大值，所以我用大根堆表示每个集合。
- 每个单点变成了集合，那对应每个节点的信息从数值变成大根堆。

```
struct NODE{
	int l,r,mx;
	priority_queue<int> pq;
}tr[N<<2];
```

- 建树操作基本不变。

```
void build(int p,int l,int r){
	tr[p].l=l, tr[p].r=r, tr[p].mx=-1;
	tr[p].pq.push(-1);
	if(l==r) return;
	int mid=(l+r)>>1;
	build(p<<1,l,mid);
	build(p<<1|1,mid+1,r);
}
```

- 向 $[l,r]$ 的每个集合插入 $k$，和普通线段树差别也不大。
- 注意：节点 $p$ 的集合推入 $k$ 表示 $p$ 包含的所有集合都推入了 $k$。如果 $p$ 内部分集合的 $k$ 被删除了，则需要下传。这个大根堆和懒标记有相似之处。
```
void f(int p,int k){
	tr[p].pq.push(k);
	tr[p].mx=max(tr[p].mx,k);
}
void push_up(int p){
	tr[p].mx=max(tr[p<<1].mx,tr[p<<1|1].mx);//两个字区间各自的最大值 
	tr[p].mx=max(tr[p].mx,tr[p].pq.top());//两个子区间共有元素中最大的 
}
void add(int p,int l,int r,int k){ 
	if(l<=tr[p].l&&tr[p].r<=r){
		f(p,k);	//这个节点所有集合都插入了k
		return;
	}
	int mid=(tr[p].l + tr[p].r)>>1;
	if(l<=mid) add(p<<1,l,r,k);
	if(mid<r) add(p<<1|1,l,r,k);
	push_up(p); //向下更新后pushup
}
```

- 删除操作。和板子线段树差别要大一些，具体看注释罢。

```
void del(int p,int l,int r,int k){
	if(l<=tr[p].l && tr[p].r<=r && tr[p].mx<k) return;//该节点都删不掉 
	if(tr[p].pq.top()==k){//这个节点要被删一部分 
		tr[p].pq.pop();//删除懒标记 
		push_down(p,l,r,k);
		//p节点内集合，可能都把k删了，可能只有部分集合删k 
		//给没被删的区段打上标记 ，下传懒标记 
		if(tr[p].l==tr[p].r) tr[p].mx=tr[p].pq.top();//叶子结点更新mx 
		push_up(p);//下传要更新 
		return;
	}
	int mid=(tr[p].l+tr[p].r)>>1;
	if(l<=mid) del(p<<1,l,r,k);
	if(mid<r) del(p<<1|1,l,r,k);
	push_up(p);
}
```
- push_down 操作

```
void push_down(int p,int l,int r,int k){
	//p节点的k下传 
	//[l,r]的k被删除了，给其他集合打标记 
	if(l<=tr[p].l&&tr[p].r<=r) return;//这个节点所有集合都要删k 
	int mid=(tr[p].l+tr[p].r)>>1;
	if(mid<l){//删除集合都在右侧 
		f(p<<1,k);//左边全部传k
		push_down(p<<1|1,l,r,k);//右边继续 
	}else if(r<=mid){//删除集合都在左侧 
		f(p<<1|1,k);
		push_down(p<<1,l,r,k);//同上 
	}else{//左右都有 
		push_down(p<<1,l,r,k);
		push_down(p<<1|1,l,r,k);
	}
	push_up(p);
}
```
- 查询操作。和普通线段树差不多。注意 $pq.top()$ 和 $mx$ 的区别：$mx$ 随时更新，表示**这些集合所有元素的最大值**，$pq.top()$ 表示**这些集合共有元素的最大值**。
```
int query(int p,int l,int r){
	if(l<=tr[p].l && tr[p].r<=r){
		return tr[p].mx;//p内所有集合都在查询区间内，用mx
	}
  int res=tr[p].pq.top();//p不一定都在查询区间内，mx可能取不到
	int mid=(tr[p].l+tr[p].r)>>1;
	if(l<=mid) res=max(res,query(p<<1,l,r));
	if(mid<r) res=max(res,query(p<<1|1,l,r));
	return res;
}
```

# CODE

```
#include<bits/stdc++.h>
using namespace std;
const int N=2e5+6;
int n,m;
struct NODE{
	int l,r,mx;
	priority_queue<int> pq;
}tr[N<<2];
void f(int p,int k){
	tr[p].pq.push(k);
	tr[p].mx=max(tr[p].mx,k);
}
void push_up(int p){
	tr[p].mx=max(max(tr[p<<1].mx,tr[p<<1|1].mx),tr[p].pq.top());
}
void push_down(int p,int l,int r,int k){
	//p节点的k下传 
	//[l,r]原本都有k，删除p内的k后，给p以外的点打上k 
	if(l<=tr[p].l&&tr[p].r<=r) return;//这个节点被删完了，传不下去 
	int mid=(tr[p].l+tr[p].r)>>1;
	if(mid<l){//删除都在右侧 
		f(p<<1,k);//左边全部传k
		push_down(p<<1|1,l,r,k);//右边继续 
	}else if(r<=mid){//删除都在左侧 
		f(p<<1|1,k);
		push_down(p<<1,l,r,k);//同上 
	}else{//左右都有 
		push_down(p<<1,l,r,k);
		push_down(p<<1|1,l,r,k);
	}
	push_up(p);
}
void build(int p,int l,int r){
	tr[p].l=l, tr[p].r=r, tr[p].mx=-1;
	tr[p].pq.push(-1);
	if(l==r) return;
	int mid=(l+r)>>1;
	build(p<<1,l,mid);
	build(p<<1|1,mid+1,r);
}
void add(int p,int l,int r,int k){ 
	if(l<=tr[p].l&&tr[p].r<=r){
		f(p,k);
		return;
	}
	int mid=(tr[p].l + tr[p].r)>>1;
	if(l<=mid) add(p<<1,l,r,k);
	if(mid<r) add(p<<1|1,l,r,k);
	push_up(p); 
}
void del(int p,int l,int r,int k){
	if(l<=tr[p].l && tr[p].r<=r && tr[p].mx<k) return;//该节点都删不掉 
	if(tr[p].pq.top()==k){//这个节点都可以删 
		tr[p].pq.pop();
		push_down(p,l,r,k);//给没被删的区段打上标记 
		if(tr[p].l==tr[p].r) tr[p].mx=tr[p].pq.top();//叶子结点更新mx 
		else push_up(p);
		return;
	}
	int mid=(tr[p].l+tr[p].r)>>1;
	if(l<=mid) del(p<<1,l,r,k);
	if(mid<r) del(p<<1|1,l,r,k);
	push_up(p);
}
int query(int p,int l,int r){
	if(l<=tr[p].l && tr[p].r<=r){
		return tr[p].mx;//p内所有集合都在查询区间内，用mx
	}
  	int res=tr[p].pq.top();//p不一定都在查询区间内，mx可能取不到
	int mid=(tr[p].l+tr[p].r)>>1;
	if(l<=mid) res=max(res,query(p<<1,l,r));
	if(mid<r) res=max(res,query(p<<1|1,l,r));
	return res;
}
signed main(){
	ios::sync_with_stdio(false);
	cin.tie(0);
	cin>>n>>m;
	build(1,1,n);
	for(int i=1;i<=m;i++){
		int op,x,y,z;
		cin>>op;
		if(op==1){
			cin>>x>>y>>z;
			add(1,x,y,z);
		}else if(op==2){
			cin>>x>>y;
			z=query(1,x,y);
			if(z==-1) continue;
			del(1,x,y,z);
		}else{
			cin>>x>>y;
			cout<<query(1,x,y)<<'\n';
		}
	}
	return 0;
}
```
