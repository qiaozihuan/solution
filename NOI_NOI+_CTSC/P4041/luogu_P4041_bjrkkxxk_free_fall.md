一共有 $n$ 次操作，要求输出 $q$ 个数经过这些操作后的值分别是多少。

容易想到将这 $q$ 个数作为叶子结点建立一颗线段树，这样这些操作就变成了全局区间修改的操作。

如果对于这四种操作以及区间取最大最小值都记录标记的话太繁琐容易出错，所以我们利用三种标记维护这 6 种操作：mul，tag，add，其中 tag 记录的是操作 4 的标记，用函数 push_tag 来下传这三种标记，那么前四种操作就变成了：

1. ```push_tag(1,1,1,a[i])```。

2. ```push_tag(1,1,1,-a[i])```。

3. ```push_tag(1,a[i],0,0)```。

4. ```push_tag(1,1,a[i],0)```。

对于区间取最大最小值的操作也可以利用这个函数下传标记来进行修改，首先我们对这 $q$ 个数进行排序，容易发现不管怎样操作，这些数之间的大小关系是不会变化的（准确地说一个数如果本来比另一个数要小的话，不管怎样操作都不会变得比它大）。

那么求区间最大值的操作就变成了在树上二分查找从左到右最后一个小于它的数，将这个数和它左边所有的数都修改为 $ll$，标记这样下传：```push_tag(p,0,0,ll)```。

区间取最小同理。

代码如下，时间复杂度为 $O(n \log^2 n)$：
```
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int N=1e5+5,inf=0x3f3f3f3f3f3f3f3f;
int n,ll,rr,q,a[N],op[N],ans[N];
struct kk{
	int val,id;
	bool operator<(const kk &x)const{
		return val<x.val;
	}
}b[N];
struct seg_tree{
	#define ls p<<1
	#define rs p<<1|1
	int t[N<<2],mul[N<<2],tag[N<<2],add[N<<2];
	void push_tag(int p,int a,int b,int c){
		mul[p]*=a;
		tag[p]=tag[p]*a+b;
		add[p]=add[p]*a+c;
		return;
	}
	void push_down(int p){
		push_tag(ls,mul[p],tag[p],add[p]);
		push_tag(rs,mul[p],tag[p],add[p]);
		tag[p]=add[p]=0;
		mul[p]=1;
		return;
	}
	void build(int p,int l,int r){
		add[p]=tag[p]=0;
		mul[p]=1;
		if(l==r){
			t[p]=b[l].val;
			return;
		}
		int mid=l+r>>1;
		build(ls,l,mid);
		build(rs,mid+1,r);
		return;
	}
	int query(int p,int l,int r,int x){
		if(l==r)return t[p]*mul[p]+tag[p]*t[p]+add[p];
		push_down(p);
		int mid=l+r>>1;
		if(x<=mid)return query(ls,l,mid,x);
		return query(rs,mid+1,r,x);
	}
	void change_max(int p,int l,int r){
		if(l==r){
			if(query(1,1,q,l)<ll)push_tag(p,0,0,ll);
			return;
		}
		push_down(p);
		int mid=l+r>>1,tmp=query(1,1,q,mid);
		if(tmp>=ll){
			change_max(ls,l,mid);
			return;
		}
		push_tag(ls,0,0,ll);
		change_max(rs,mid+1,r);
		return;
	}
	void change_min(int p,int l,int r){
		if(l==r){
			if(query(1,1,q,l)>rr)push_tag(p,0,0,rr);
			return;
		}
		push_down(p);
		int mid=l+r>>1,tmp=query(1,1,q,mid);
		if(tmp<=rr){
			change_min(rs,mid+1,r);
			return;
		}
		push_tag(rs,0,0,rr);
		change_min(ls,l,mid);
		return;
	}
	#undef ls
	#undef rs
}seg;
signed main(){
	scanf("%lld%lld%lld",&n,&ll,&rr);
	for(int i=1;i<=n;i++){
		char s[3];
		scanf("%s%lld",s,&a[i]);
		if(s[0]=='+')op[i]=1;
		if(s[0]=='-')op[i]=2;
		if(s[0]=='*')op[i]=3;
		if(s[0]=='@')op[i]=4;
	}
	scanf("%lld",&q);
	for(int i=1;i<=q;i++){
		scanf("%lld",&b[i].val);
		b[i].id=i;
	}
	sort(b+1,b+q+1);
	seg.build(1,1,q);
	for(int i=1;i<=n;i++){
		if(op[i]==1)seg.push_tag(1,1,0,a[i]);
		if(op[i]==2)seg.push_tag(1,1,0,-a[i]);
		if(op[i]==3)seg.push_tag(1,a[i],0,0);
		if(op[i]==4)seg.push_tag(1,1,a[i],0);
		seg.change_max(1,1,q);
		seg.change_min(1,1,q);
	}
	for(int i=1;i<=q;i++){
		ans[b[i].id]=seg.query(1,1,q,i);
	}
	for(int i=1;i<=q;i++){
		printf("%lld\n",ans[i]);
	}
	return 0;
}
```
