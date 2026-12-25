我们想想我们会怎么使用这个反转功能。

显然我们希望通过反转使得原先两个颜色相同的段合并到一起，使得段长变大。那么两个段成功合并时的情况如何呢？当两个段分别是区间的一个**前缀、后缀**时，在中间取某个点对两侧进行反转可以使其合并。

那么如果存在原先不相邻且不为前后缀的两段，我们想让他们合并，这能否做到呢？

考虑倒着操作，目前状态是前缀、后缀为颜色相同的段。如果选择这两段中的某个位置进行两侧反转，发现只是前后缀各自的长度变化，两段总长并不发生改变。如果选择不处于这两段中的某个位置进行操作，则会使得两段合并。因而我们不管怎么操作，都无法让不相邻且不为前后缀的两段合并到一起。

从而可以得出结论：**只有一开始就处于区间两侧的同色段可以合并**。

这为我们统计答案提供了很大的便利。最终的最长同色段只可能是原有的区间最长段长度，或者区间两端同色段合并的长度。

所以我们考虑使用线段树进行维护，维护区间左、右端点颜色及最长同色长度，区间的最长同色段长度。合并两个子区间是容易的。复杂度 $O(n\log n)$。
```cpp
#include<bits/stdc++.h>
#define mid (l+r>>1)
#define ls (k<<1)
#define rs (k<<1|1)
using namespace std;
typedef long long ll;
const int N=1e6+5;
int n,m,a[N];
struct node{
	int len,lc,rc,llen,rlen,siz,tag;
	node operator +(const node x)const{
		node ss;ss.len=max(len,x.len);
		ss.lc=lc;ss.rc=x.rc;ss.siz=siz+x.siz;
		if(rc==x.lc){
			ss.len=max(ss.len,rlen+x.llen);
			if(llen==siz)ss.llen=siz+x.llen;else ss.llen=llen;
			if(x.rlen==x.siz)ss.rlen=x.siz+rlen;else ss.rlen=x.rlen;
		}
		else{
			ss.llen=llen;
			ss.rlen=x.rlen;
		}
		ss.tag=0;
		return ss;
	}
}s[N];
void build(int k,int l,int r){
	s[k].siz=r-l+1;
	if(l==r){
		s[k]={1,a[l],a[l],1,1,1,0};
		return;
	}
	build(ls,l,mid);
	build(rs,mid+1,r);
	s[k]=s[ls]+s[rs];
}
void due(int k,int z){
	s[k].len=s[k].llen=s[k].rlen=s[k].siz;
	s[k].lc=s[k].rc=z;s[k].tag=z;
}
void pushdown(int k){
	if(!s[k].tag)return;
	due(ls,s[k].tag);
	due(rs,s[k].tag);s[k].tag=0;
}
void change(int k,int l,int r,int x,int y,int z){
	if(l>y||r<x)return;
	if(l>=x&&r<=y){
		due(k,z);
		return;
	}
	pushdown(k);
	change(ls,l,mid,x,y,z);
	change(rs,mid+1,r,x,y,z);
	s[k]=s[ls]+s[rs];
}
node query(int k,int l,int r,int x,int y){
	if(l>=x&&r<=y)return s[k];pushdown(k);
	if(y<=mid)return query(ls,l,mid,x,y);
	else if(x>mid)return query(rs,mid+1,r,x,y);
	else return query(ls,l,mid,x,y)+query(rs,mid+1,r,x,y);
}
int main(){
	scanf("%d%d",&n,&m);
	for(int i=1;i<=n;i++)scanf("%d",&a[i]);
	build(1,1,n);
	while(m--){
		char op;int l,r,kk;
		cin>>op;scanf("%d%d%d",&l,&r,&kk);
		if(op=='R')change(1,1,n,l,r,kk);
		else{
			node ss=query(1,1,n,l,r);
			if(!kk||ss.lc!=ss.rc)printf("%d\n",ss.len);
			else if(ss.lc==ss.rc)printf("%d\n",min(max(ss.len,ss.llen+ss.rlen),ss.siz));
		}
	}
	return 0;
}
```
