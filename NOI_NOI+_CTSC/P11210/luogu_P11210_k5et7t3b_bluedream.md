将题意重述为给定 $n$ 个区间 $[l_i,r_i]$，支持修改某个区间或查询包含于询问区间 $[l,r]$ 的区间中长度的最小值，强制在线。

正如题目所说，我们不能直接数点，那么一个明显的方向为利用 $\min$ 的性质排除某些维度的限制。

研究所求答案的性质，我们可以排除所有包含了某个区间的区间，其必然不可能成为答案。

此时左右端点均单调不降，那么只需要找到第一个满足 $l\le l_p$ 的 $p$ 和最后一个 $r_q\le r$ 的 $q$，那么答案就是 $\min_{i=p}^q(r_i-l_i)$ 了。

实现上无需真正排除包含其它区间的区间，将区间维护于右端点处，只关注一个右端点对应的最大左端点即可。

使用 `multiset` 和线段树维护，时间复杂度 $O((n+q)\log n)$。

参考代码：
```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long
//read()
#define pii pair<int,int>
#define mpr make_pair
#define fir first
#define sec second
const int N=5e5+10,INF=1e9;
int n,q,x[N],y[N];
multiset<int>s[N];
struct Segment_Tree{
	#define ls (rt<<1)
	#define rs (rt<<1|1)
	int mx[N<<2],mn[N<<2];
	inline void pushup(int rt){
		mx[rt]=max(mx[ls],mx[rs]);
		mn[rt]=min(mn[ls],mn[rs]);
	}
	inline void build(int rt,int l,int r){
		if(l==r){
			if(!s[l].size()) mx[rt]=0,mn[rt]=INF;
			else mx[rt]=*--s[l].end(),mn[rt]=l-mx[rt];
			return ;
		}
		int mid=l+r>>1;
		build(ls,l,mid),build(rs,mid+1,r);
		pushup(rt);
	}
	inline void modify(int rt,int l,int r,int p){
		if(l==r){
			if(!s[l].size()) mx[rt]=0,mn[rt]=INF;
			else mx[rt]=*--s[l].end(),mn[rt]=l-mx[rt];
			return ;
		}
		int mid=l+r>>1;
		if(p<=mid) modify(ls,l,mid,p);
		else modify(rs,mid+1,r,p);
		pushup(rt);
	}
	inline int query(int rt,int l,int r,int L,int R){
		if(L<=l&&r<=R) return mn[rt];
		int mid=l+r>>1,mn=INF;
		if(L<=mid) mn=min(mn,query(ls,l,mid,L,R));
		if(R>mid) mn=min(mn,query(rs,mid+1,r,L,R));
		return mn;
	}
	inline int find(int rt,int l,int r,int L,int R,int v){
		if(r<L||l>R||mx[rt]<v) return -1;
		if(l==r) return l;
		int mid=l+r>>1,tp=find(ls,l,mid,L,R,v);
		if(tp==-1) tp=find(rs,mid+1,r,L,R,v);
		return tp;
	}
}T;
int las;
int main(){
	n=read(),q=read();
	for(int i=1;i<=n;i++)
		x[i]=read(),y[i]=read(),s[x[i]].insert(y[i]);
	T.build(1,1,n);
	while(q--){
		char op=getc();
		if(op=='U'){
			int i=read()^las,a=read()^las,b=read()^las;
			s[x[i]].erase(s[x[i]].find(y[i]));
			T.modify(1,1,n,x[i]);
			s[x[i]=a].insert(y[i]=b);
			T.modify(1,1,n,x[i]);
		}else{
			int l=read()^las,r=read()^las;
			int tp=T.find(1,1,n,l,r,l);
			if(tp==-1) las=0;
			else las=T.query(1,1,n,tp,r);
			write(las),putc('\n');
		}
	}
	flush();
}
```
