### 题意简述

定义一种数字。其中：

- $0$ 是这种数字。

- $(x,y)$ 是这种数字，其中 $x,y$ 都是这种数字。

然后定义数字的全序关系：

- $0$ 小于任何非 $0$ 的数字，$0 = 0$。

- $(x,y) < (a,b)$ 当且仅当 $x<a$ 或 $x=a,y<b$。

- $(x,y) \ge (a,b)$ 当且仅当 $(x,y) < (a,b)$ 不成立。

最后，有一个初始为 $0$ 的数组 $a$，维护两种操作：

- 执行 $a_k \gets (a_l,a_r)$。

- 查询区间 $[l,r]$ 中的最大值，相等取编号最小。

### 做法简析

这个题目的关系非常复杂，我们先从维护的操作入手。发现这些数字的全序关系涉及比大小和插入，需要用一个平衡树来维护；带单点更新的区间 RMQ 需要线段树来维护。

然后就是核心问题：用平衡树来维护全序关系。

由于预期需要一个 $O(\log N)$ 的插入和 $O(1)$ 的比大小，我们给每个节点映射一个权值。为了实现插入，这个权值是浮点数。

我们可以给每个数字分配一个平衡树节点。由于插入 $(x,y)$ 时 $x,y$ 的大小已知，可以实现 $O(1)$ 与其他节点比大小。之后，将插入的节点分配一个权值。这个权值大于其前驱，小于其后继（如有）。

然后是分配权值的精度问题。如果使用旋转平衡树等平衡树，就会因为连续在相邻节点中插入新权值导致精度快速丢失（表现为取得 $50$ pts 的高分），因此可以使用替罪羊树，并在重构操作时重新分配权值标签。

然后把序列中每个位置的数字对应平衡树节点存下来。最后，用一个线段树实现区间 RMQ 和单点修改。

整体的时间复杂度为 $O(m \log n)$。

### code

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=1e5+10;
const int M=5e5+10;
const double alpha=0.65;
const double delta=1.0;
struct node{
	int l,r;
	int nxt[2];
    int siz;
	double val,vl,vr;
}tr[M];
int rt=1,top=1,kpos,tpos=0;
int pos[N],tmp[M];
int s[4*N];
bool operator < (node a,node b){
	if(!a.l && b.l) return true;
	if(!b.l) return false;
	if(a.l == b.l){
		return tr[a.r].val < tr[b.r].val;
	} 
	return tr[a.l].val < tr[b.l].val;
}
void update(int p){
    tr[p].siz=tr[tr[p].nxt[0]].siz+1+tr[tr[p].nxt[1]].siz;
    tr[p].vl=tr[p].vr=tr[p].val;
    if(tr[p].nxt[0]) tr[p].vl=tr[tr[p].nxt[0]].vl;
    if(tr[p].nxt[1]) tr[p].vr=tr[tr[p].nxt[1]].vr;
    return;
}
void flatten(int p){
	if(!p) return;
    flatten(tr[p].nxt[0]);
    tmp[++tpos]=p;
    flatten(tr[p].nxt[1]);
    return;
}
int build(int l,int r,double x,double y){
    if(l>r) return 0;
    int mid=(l+r)>>1;
    double k=(x+y)/2.0;
    tr[tmp[mid]].nxt[0]=build(l,mid-1,x,k);
    tr[tmp[mid]].nxt[1]=build(mid+1,r,k,y);
    tr[tmp[mid]].val=k;
    update(tmp[mid]);
    return tmp[mid];
}
int prv(int rt,node x){
	int ans=-1;
	while(rt){
		if(tr[rt]<x){
			ans=rt;
			rt=tr[rt].nxt[1];
		}else{
			rt=tr[rt].nxt[0];
		}
	}
	return ans;
}
int nxt(int rt,node x){
	int ans=-1;
	while(rt){
		if(x<tr[rt]){
			ans=rt;
			rt=tr[rt].nxt[0];
		}else{
			rt=tr[rt].nxt[1];
		}
	}
	return ans;
}
int insert(int p,node k){
	if(!p){
		tr[kpos=++top]=k;
        int pr=prv(rt,k),nt=nxt(rt,k);
        if(nt>0){
            tr[kpos].val=(tr[pr].val+tr[nt].val)/2.0;
        }else{
            tr[kpos].val=tr[pr].val+delta;
        }
        tr[kpos].vl=tr[kpos].vr=tr[kpos].val;
		return kpos;
	}
	if(k<tr[p]){
		tr[p].nxt[0]=insert(tr[p].nxt[0],k);
	}else if(tr[p]<k){
		tr[p].nxt[1]=insert(tr[p].nxt[1],k);
	}else{
		return kpos=p;
	}
    update(p);
    if(max(tr[tr[p].nxt[0]].siz,tr[tr[p].nxt[1]].siz) > alpha * tr[p].siz){
        tpos=0;
        flatten(p);
        return build(1,tpos,tr[p].vl,tr[p].vr);
    }
	return p;
}
void build(int p,int l,int r){
	if(l==r){
		s[p]=l;
		return;
	}
	int mid=(l+r)>>1;
	build(p*2,l,mid);
	build(p*2+1,mid+1,r);
	s[p]=l;
	return;
}
void update(int p,int l,int r,int x){
	if(l==r) return;
	int mid=(l+r)>>1;
	if(x<=mid) update(p*2,l,mid,x);
	else update(p*2+1,mid+1,r,x);
	s[p]=tr[pos[s[p*2]]].val<tr[pos[s[p*2+1]]].val?s[p*2+1]:s[p*2];
	return;
}
int query(int p,int l,int r,int x,int y){
	if(x<= l&& r<=y) return s[p];
	int mid=(l+r)>>1;
	if(y<=mid) return query(p*2,l,mid,x,y);
	else if(x>mid) return query(p*2+1,mid+1,r,x,y);
	else{
		int a=query(p*2,l,mid,x,y);
		int b=query(p*2+1,mid+1,r,x,y);
		return tr[pos[a]].val<tr[pos[b]].val?b:a;
	}
}
int main(){
    ios::sync_with_stdio(0);cin.tie(0);
	int n,m;
	cin>>n>>m;
	build(1,1,n);
    for(int i=1;i<=n;i++) pos[i]=1;
    tr[1]={0,0,{0,0},1,0.0,0.0,0.0};
	for(int i=1;i<=m;i++){
		char op;
		cin>>op;
		if(op=='C'){
			int l,r,k;
			cin>>l>>r>>k;
			node kn={pos[l],pos[r],{0,0},1,0.0,0.0,0.0};
			rt=insert(rt,kn);
			pos[k]=kpos;
			update(1,1,n,k);
		}else{
			int l,r;
			cin>>l>>r;
			cout<<query(1,1,n,l,r)<<'\n';
		}
	}
}
```
