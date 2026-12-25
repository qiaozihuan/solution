### 前置知识：权值线段树、动态开点线段树。
---

对于每个可重集，都用动态开点权值线段树来存，操作 $2,3$ 就是普通线段树的单点修改区间查询，操作 $4$ 线段树二分。

## 操作 $1$：线段树合并
模版 [P4556](https://www.luogu.com.cn/problem/P4556)。

两个可重集合并，相当于每个位置的出现次数分别相加，也就是线段树对应点相加，如图（[图片来源](https://www.luogu.com.cn/article/dayz97gx)）。
![](https://cdn.luogu.com.cn/upload/image_hosting/lersbjt4.png)
暴力递归，每次记录对应两个子树根结点，如果一个为空树就返回另一个根结点，因为空树和啥合并就是啥。
```cpp
// 返回值就是合并后的根
int merge(int u,int v,int l,int r) {
	if(!u) return v;
	if(!v) return u;
	if(l==r) { // 合并根结点
		no[u].val+=no[v].val;
		return u;
	}
	int mid=(l+r)>>1;
	no[u].lc=merge(no[u].lc,no[v].lc,l,mid);
	no[u].rc=merge(no[u].rc,no[v].rc,mid+1,r);
	pushup(u);
	del(v); // 现在v没用了，删掉省空间（原因见下文）
	return u;
}
```
## 操作 $0$：线段树分裂
[OI Wiki](https://oi-wiki.org/ds/seg-merge-split/#%E8%BF%87%E7%A8%8B_1) 中介绍：
> 线段树分裂实质上是线段树合并的逆过程。线段树分裂只适用于有序的序列，无序的序列是没有意义的，常用在动态开点的权值线段树。
> 
> 注意当分裂和合并都存在时，我们在合并的时候必须回收节点，以避免分裂时会可能出现节点重复占用的问题。

递归。如果是空树，或者和题目中给定区间无交集，就返回，因为没得分裂。如果子树覆盖的区间**包含于**给定区间，就返回整颗子树，因为都是要分裂的。否则，左右两子树分别递归。

复杂度相当于是在查询，$O(\log n)$。

代码。
```cpp
// v是引用，相当于返回的树根
void split(int& u,int& v,int l,int r,int s,int t) {
	if(r<s||l>t||!u) return; // 没得分裂
	if(s<=l&&r<=t) { // 包含于给定区间
		v=u;
		u=0;
		return;
	}
	if(!v) v=newnode(); // 不要忘记新建结点
	int mid=(l+r)>>1;
	if(s<=mid) split(no[u].lc,no[v].lc,l,mid,s,t);
	if(t>mid) split(no[u].rc,no[v].rc,mid+1,r,s,t);
	pushup(u);
	pushup(v);
}
```
## 完整代码
```cpp
#include <iostream>
using namespace std;
using ll= long long; // 偷懒
using cll= const long long;
using cint= const int;
cint N=200005;
struct node {
	ll val;
	int lc,rc;
} no[N<<5]; // 线段树结点
int tot,top,rub[N<<5]; // rub为垃圾堆，回收删掉的结点
int newnode() { // 新结点
	return top?rub[top--]:++tot;
}
void del(int& u) { // 删结点
	rub[++top]=u;
	no[u].val=no[u].lc=no[u].rc=0;
	u=0;
}
void pushup(cint u) {
	no[u].val=no[no[u].lc].val+no[no[u].rc].val;
}
void upd(int& u,cint l,cint r,cint s,cll x) { // 单点加
	if(!x) return;
	if(!u) u=newnode();
	if(l==r) {
		no[u].val+=x;
		return;
	}
	cint mid=(l+r)>>1;
	if(s<=mid) upd(no[u].lc,l,mid,s,x);
	else upd(no[u].rc,mid+1,r,s,x);
	pushup(u);
}
ll query(cint u,cint l,cint r,cint s,cint t) { // 区间和
	if(!u) return 0;
	if(s<=l&&r<=t) return no[u].val;
	cint mid=(l+r)>>1;
	if(t<=mid) return query(no[u].lc,l,mid,s,t);
	if(s>mid) return query(no[u].rc,mid+1,r,s,t);
	return query(no[u].lc,l,mid,s,t)+query(no[u].rc,mid+1,r,s,t);
}
int merge(cint u,int& v,cint l,cint r) { // 合并
	if(!u) return v;
	if(!v) return u;
	if(l==r) {
		no[u].val+=no[v].val;
		return u;
	}
	cint mid=(l+r)>>1;
	no[u].lc=merge(no[u].lc,no[v].lc,l,mid);
	no[u].rc=merge(no[u].rc,no[v].rc,mid+1,r);
	pushup(u);
	del(v);
	return u;
}
void split(int& u,int& v,cint l,cint r,cint s,cint t) { // 分裂
	if(r<s||l>t||!u) return;
	if(s<=l&&r<=t) {
		v=u;
		u=0;
		return;
	}
	if(!v) v=newnode();
	cint mid=(l+r)>>1;
	if(s<=mid) split(no[u].lc,no[v].lc,l,mid,s,t);
	if(t>mid) split(no[u].rc,no[v].rc,mid+1,r,s,t);
	pushup(u);
	pushup(v);
}
int Kth(int& u,cint l,cint r,ll& k) { // 二分第k小
	if(!u) return -1;
	if(no[u].val<k) {
		k-=no[u].val;
		return -1;
	}
	if(l==r) return l;
	cint mid=(l+r)>>1;
	cint qwq=Kth(no[u].lc,l,mid,k);
	if(qwq>=0) return qwq;
	return Kth(no[u].rc,mid+1,r,k);
}
int n,m,clk,rt[N];
int main() {
	cin.tie(nullptr)->sync_with_stdio(false);
	cin>>n>>m;
	rt[++clk]=newnode();
	for(int a,i=1;i<=n;i++) {
		cin>>a;
		upd(rt[1],1,n,i,a);
	}
	for(int op,p,x,y;m--;) {
		cin>>op>>p;
		if(op==0) {
			cin>>x>>y;
			split(rt[p],rt[++clk],1,n,x,y);
		} else if(op==1) {
			cin>>x;
			merge(rt[p],rt[x],1,n);
		} else if(op==2) {
			cin>>x>>y;
			upd(rt[p],1,n,y,x);
		} else if(op==3) {
			cin>>x>>y;
			cout<<query(rt[p],1,n,x,y)<<'\n';
		} else if(op==4) {
			ll k;
			cin>>k;
			cout<<Kth(rt[p],1,n,k)<<'\n';
		}
	}
	return 0;
}
```
今天刚学线段树合并分裂，可能写得不好qwq
