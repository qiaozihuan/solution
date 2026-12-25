由题很容易知道：

题目求 $\min(R,r_i)-\max(L,l_i) \ge K$ 的数量。

这里的 $R$ 是指现在的数的右端点，$L$ 是指左端点。

进行分类得：

$l_i\le R-K$，$r_i\ge L+K$，$r_i-l_i \ge K$ 。

## pts55

$K$ 都相等 $\Rightarrow $ $l_i\le R-K$，$r_i\ge L+K$ $\Rightarrow $ 二维偏序即可。

## pts100

就直接一个三维偏序用 cdq 分治即可解决。

cdq 分治就是一排序，二归并，三树状的做法。

即先用排序来消除一维影响，再用归并排序做出第二维的影响，在使用一个树状数组来解决即可。

核心代码：

```c++
void cdq(int l,int r) {
	if(l==r)return;
	int mid=l+r>>1;
	cdq(l,mid),cdq(mid+1,r);
	for(int i=l,L=l,R=mid+1; i<=r; i++) {
		if(R>r||a[L].y >=a[R].y&&L<=mid) {
			u[i]=a[L++];//与归并不同的地方
			if(!u[i].id)bit.add(u[i].x,1);
		} else {
			u[i]=a[R++];
			if(u[i].id)cnt[u[i].id]+=bit.query(u[i].x);//与归并不同的地方
		}
	}
	for(int i=l; i<=r; i++)a[i]=u[i];
	bit.clear();
}
```

这边建议询问和点分开处理，就像这里的有无 $id$ 一样，更加方便简洁，不用脑子。

完整代码：

```c++
#include<bits/stdc++.h>
using namespace std;
const int N=8e5+5;
int n,tot,cnt[N],b[N];
struct node {
	int x,y,z,id,res;
} a[N],u[N];
struct B_tree {
	int c[N],t[N],T;
	void clear() {
		T++;
	}
	inline int lowbit(int x) {
		return x&-x;
	}
	inline void add(int x,int v) {
		while(x<=tot) {
			if(t[x]==T)c[x]+=v;
			else t[x]=T,c[x]=v;
			x+=lowbit(x);
		}
	}
	inline int query(int x) {
		int res=0;
		while(x) {
			if(t[x]==T)res+=c[x];
			x-=lowbit(x);
		}
		return res;
	}
	inline int query(int l,int r) {
		return query(r)-query(l-1);
	}
} bit;
bool cmp(node a,node b) {
	if(a.z!=b.z )return a.z>b.z;
	return a.id <b.id;
}
void cdq(int l,int r) {
	if(l==r)return;
	int mid=l+r>>1;
	cdq(l,mid),cdq(mid+1,r);
	for(int i=l,L=l,R=mid+1; i<=r; i++) {
		if(R>r||a[L].y >=a[R].y&&L<=mid) {
			u[i]=a[L++];
			if(!u[i].id)bit.add(u[i].x,1);
		} else {
			u[i]=a[R++];
			if(u[i].id)cnt[u[i].id]+=bit.query(u[i].x);
		}
	}
	for(int i=l; i<=r; i++)
		a[i]=u[i];
	bit.clear();
}
int main() {
	scanf("%d",&n);
	for(int i=1,l,r,k; i<=n; i++) {
		scanf("%d%d%d",&l,&r,&k);
		a[i]= {l,r,r-l,0};
		a[i+n]= {r-k,l+k,k,i};
		b[++tot]=l;
		b[++tot]=r-k;
	}
	sort(b+1,b+tot+1);
	tot=unique(b+1,b+tot+1)-b-1;
	for(int i=1; i<=2*n; i++)
		a[i].x=lower_bound(b+1,b+tot+1,a[i].x)-b;
	sort(a+1,a+2*n+1,cmp);//对z排序
	cdq(1,2*n);
	for(int i=1; i<=n; i++)
		printf("%d\n",cnt[i]-1);
	return 0;
}
```
