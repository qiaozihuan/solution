喵喵题。

考虑把序列按照 $K$ 分块，对于每个块，我们找到块内最大值及其位置，然后钦定它作为最大值，找其左右两边 $K$ 范围内的最大值，并把它们的和计入这个块的答案。

现在我们只需证明这样一定能取到所有长度为 $K$ 连续段最大次大值之和即可：

> 考虑反证，记达到最大的元素二元组为 $(a_i,a_j)$，若 $a_i,a_j$ 中任一个是块内最大值，那一定会被左右 $K$ 范围算到，因为块长 $=K$。否则 $a_i,a_j$ 一定都不是块内最大值。
>
> 若 $a_i,a_j$ 在同一个块，那把任意一个更改成块内最大值则一定不劣，矛盾，因此 $a_i,a_j$ 只能为相邻两个块的块内非最大值。
>
> 设两个块内最大值为 $A,B$，则由定义和限制有：$A+a_i\le a_i+a_j$，$B+a_j\le a_i+a_j$，$a_i\le A,a_j\le B$，可导出矛盾。因此这样一定内完美的找到所有 $K$ 连续段的最大权值。

那就做完了，开两个线段树分别维护原序区间 $\max$，每个块取到的答案的 $\max$ 即可。

对于修改，容易发现只会可能改变左右 $O(1)$ 个块的答案，暴力重构一下就做完了。

显然第二个线段树可以一个 $\text{set}$ 解决，但是我封装完懒得改了，复杂度在线 $O(n\log n)$，空间线性，目前次优解。

```cpp
#include <cstdio>
#include <cstring>
#include <algorithm>
using namespace std;

int n,m,k,q;
int a[1000005];
int bl[1000005];
int lf[1000005];
int rt[1000005];

inline void in(int &n){
	n=0;
	char c=getchar();
	while(c<'0' || c>'9') c=getchar();
	while(c>='0'&&c<='9') n=n*10+c-'0',c=getchar();
	return ;
}

struct Segtree{
	
	int mx[4000005];
	int ps[4000005];
	
	inline void build(int u,int l,int r){
		if(l==r){mx[u]=a[l],ps[u]=l;return ;}
		int mid=(l+r)>>1;
		build(u<<1,l,mid);
		build(u<<1|1,mid+1,r);
		mx[u]=max(mx[u<<1],mx[u<<1|1]);
		ps[u]=mx[u]==mx[u<<1]?ps[u<<1]:ps[u<<1|1];
		return ;
	}
	
	inline pair <int,int> query(int u,int l,int r,int L,int R){
		if(L<=l&&r<=R) return {mx[u],ps[u]};
		int mid=(l+r)>>1;
		if(L>mid) return query(u<<1|1,mid+1,r,L,R);
		if(R<=mid) return query(u<<1,l,mid,L,R);
		auto t1=query(u<<1,l,mid,L,R),t2=query(u<<1|1,mid+1,r,L,R);
		return t1.first<t2.first?t2:t1;
	}
	
	inline void upd(int u,int l,int r,int k,int x){
		if(l==r){mx[u]=x;return ;}
		int mid=(l+r)>>1;
		if(k<=mid) upd(u<<1,l,mid,k,x);
		else upd(u<<1|1,mid+1,r,k,x);
		mx[u]=max(mx[u<<1],mx[u<<1|1]);
		ps[u]=mx[u]==mx[u<<1]?ps[u<<1]:ps[u<<1|1];
		return ;
	}

	inline int L(int x){return x==1?-1e9:query(1,1,n,max(1,x-k+1),x-1).first;}

	inline int R(int x){return x==n?-1e9:query(1,1,n,x+1,min(n,x+k-1)).first;}

}t,T;

inline void work(int U){
	auto tmp=t.query(1,1,n,lf[U],rt[U]);
	T.upd(1,1,m,U,tmp.first+max(t.L(tmp.second),t.R(tmp.second)));
	return ;
}

int main(){
	in(n),in(k),in(q);
	for(int i=1;i<=n;i++) in(a[i]);
	for(int i=1;i<=n;i++) bl[i]=(i+k-1)/k;
	for(int i=1;i<=n;i++) rt[bl[i]]=i;
	for(int i=n;i>=1;i--) lf[bl[i]]=i;
	t.build(1,1,n);
	m=bl[n];
	for(int i=1;i<=m;i++) work(i);
    printf("%d\n",T.mx[1]);
	while(q--){
		int x,k;
		in(x),in(k);
		t.upd(1,1,n,x,k);
		for(int j=max(1,bl[x]-1);j<=min(m,bl[x]+1);j++) work(j);
		printf("%d\n",T.mx[1]);
	}

	return 0;
}
```
