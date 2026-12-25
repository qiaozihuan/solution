介绍一种历史最值线段树的解法。

考虑最大值在右端点，最小值在左端点的情况。

对于一个点 $i$，我们可以求出以 $i$ 为右端点的魔法区间左端点最远可以到哪里，设其为 $pos_i$，则 $\max \limits_{j=pos_i}^{i} \{a_j\} \leq a_i$。可以由单调栈求出。

那对于一个右端点 $i$，又有哪些点可以作为左端点？可知，一个点 $j$ 要为一个合法的左端点，则需满足 $\min \limits_{k=j}^{i} \{a_k\} \geq a_j$。

这个东西也可以用单调栈维护，每次把栈中 $a$ 大于 $a_i$ 的点弹出，因为这些点都是不合法的。已知随着 $i$ 的增加，$\min \limits_{k=j}^{i} \{a_k\}$ 是单调不降的，所以当一个点从栈中被弹出时，它之后都不可能成为一个合法的左端点。随后再 $i$ 加入栈中，因为 $[i,i]$ 也是一个魔法区间。

在弹完元素之后，栈中的点便都满足 $\min \limits_{k=j}^{i} \{a_k\} \geq a_j$。此时以点 $i$ 为右端点的魔法区间的左端点就是编号大于等于 $pos_i$ 且在栈中的点。

考虑如何快速求以 $i$ 为右端点的最长的魔法区间的长度。考虑一个序列 $t[1\dots n]$，初始时 $t_i=1-i$。对于那些弹出栈的不合法的点 $j$ ，我们可以在弹栈时将 $t_j$ 修改为 $-\infty$。这样的话，我们要求的最长的魔法区间的长度相当于再对 $t[pos_i,i]$ 加上 $i$ 后的 $\max\limits_{j=pos_i}^{i}\{t_j\}$。若是询问要求左端点要大于等于 $l$，则答案是 $\max\limits_{j=\max(pos_i,l)}^{i}\{t_j\}$。序列 $t$ 可以用线段树维护。

再考虑对于一个区间 $[l,r]$ 怎么求出它最长的子魔法区间的长度。根据上面的做法，容易想到对询问以 $r$ 为关键字排序，接着对右端点 $i$ 进行扫描线，用历史最值线段树维护 $t$ 序列即可。具体的，每次区间加之后线段树会取得最值，再区间减消除贡献即可。当扫描到 $r$ 时，答案即为区间 $[l,r]$ 在线段树上的历史最值。

对于最大值在左端点，最小值在右端点的情况，将 $a_i$ 取反再用上面的做法做一遍就行了。

代码：

```cpp
#include<bits/stdc++.h>
#define int long long
#define ls k<<1
#define rs k<<1|1
#define fr first
#define sc second
using namespace std;

const int inf=1e9;

int n,q,a[1000005],ans[1000005];

struct tree{
	int val,tag,_tag,_val;
}t[1000005<<2];

inline void pushup(int k){
	t[k].val=max(t[ls].val,t[rs].val),t[k]._val=max(t[ls]._val,t[rs]._val);return;
}

inline void pushdown(int k){
	if(t[k].tag!=0||t[k]._tag!=0){
		t[ls]._tag=max(t[ls]._tag,t[ls].tag+t[k]._tag),t[ls].tag+=t[k].tag;
		t[ls]._val=max(t[ls]._val,t[ls].val+t[k]._tag),t[ls].val+=t[k].tag;
		
		t[rs]._tag=max(t[rs]._tag,t[rs].tag+t[k]._tag),t[rs].tag+=t[k].tag;
		t[rs]._val=max(t[rs]._val,t[rs].val+t[k]._tag),t[rs].val+=t[k].tag;
		
		t[k].tag=0,t[k]._tag=0;
	}return;
}

inline void build(int k=1,int l=1,int r=n){
	t[k].tag=t[k]._tag=0;
	if(l==r){
		t[k].val=t[k]._val=-l+1;
	}else{
		int mid=l+r>>1;
		build(ls,l,mid),build(rs,mid+1,r);
		pushup(k);
	}return;
}

inline void updata(int L,int R,int val,int k=1,int l=1,int r=n){
	if(L>R)return;
	if(L<=l&&r<=R){
		t[k].tag+=val,t[k]._tag=max(t[k]._tag,t[k].tag);
		t[k].val+=val,t[k]._val=max(t[k].val,t[k]._val);
	}else{
		pushdown(k);
		int mid=l+r>>1;
		if(L<=mid)updata(L,R,val,ls,l,mid);
		if(R>mid)updata(L,R,val,rs,mid+1,r);
		pushup(k);
	}return;
}

inline int _query(int L,int R,int k=1,int l=1,int r=n){
	if(L<=l&&r<=R){
		return t[k]._val;
	}else{
		pushdown(k);
		int mid=l+r>>1,res=-inf;
		if(L<=mid)res=max(res,_query(L,R,ls,l,mid));
		if(R>mid)res=max(res,_query(L,R,rs,mid+1,r));
		return res;
	}
}

inline int query(int L,int R,int k=1,int l=1,int r=n){
	if(L<=l&&r<=R){
		return t[k].val;
	}else{
		pushdown(k);
		int mid=l+r>>1,res=-inf;
		if(L<=mid)res=max(res,query(L,R,ls,l,mid));
		if(R>mid)res=max(res,query(L,R,rs,mid+1,r));
		return res;
	}
}

struct ask{
	int l,r,id;
}vec[1000005];

inline bool cmp(ask A,ask B){return A.r<B.r;}

int st[1000005],top,pos[1000005],it;

inline int read(){
	register int x(0),t(0);
	static char ch=getchar();
	while(!isdigit(ch)){t|=(ch=='-'),ch=getchar();}
	while(isdigit(ch)){x=(x<<1)+(x<<3)+(ch^48),ch=getchar();}
	return t?-x:x;
}

signed main(){
	
	n=read(),q=read();
	for(int i=1;i<=n;i++){
		a[i]=read();
	}
	for(int i=1;i<=q;i++){
		vec[i]={read(),read(),i};
	}
	sort(vec+1,vec+1+q,cmp);
	
	top=0,it=0,build();
	for(int i=1;i<=n;i++){
		while(top&&a[st[top]]<=a[i])top--;
		pos[i]=st[top]+1,st[++top]=i;
	}
	top=0;
	for(int i=1;i<=q;i++){
		while(it+1<=vec[i].r){
			it++;
			while(top&&a[st[top]]>a[it]){
				updata(st[top],st[top],-inf),top--;
			}
			st[++top]=it;
			updata(pos[it],it,it);
			updata(pos[it],it,-it);
		}
		ans[vec[i].id]=max(ans[vec[i].id],_query(vec[i].l,vec[i].r));
	}
	
	for(int i=1;i<=n;i++){
		a[i]=1000000000-a[i]+1;
	}
	
	top=0,it=0,build();
	for(int i=1;i<=n;i++){
		while(top&&a[st[top]]<=a[i])top--;
		pos[i]=st[top]+1,st[++top]=i;
	}
	top=0;
	for(int i=1;i<=q;i++){
		while(it+1<=vec[i].r){
			it++;
			while(top&&a[st[top]]>a[it]){
				updata(st[top],st[top],-inf),top--;
			}
			st[++top]=it;
			updata(pos[it],it,it);
			updata(pos[it],it,-it);
		}
		ans[vec[i].id]=max(ans[vec[i].id],_query(vec[i].l,vec[i].r));
	}
	
	for(int i=1;i<=q;i++){
		cout<<ans[i]<<'\n';
	}
	
	return 0;
}
```
时间复杂度 $ O((n+q)\times \log n)$。
