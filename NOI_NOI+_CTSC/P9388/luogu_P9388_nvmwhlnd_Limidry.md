抛开序列的顺序不谈的话，一次操作本质上就是向序列中插入一个数，再删去序列中最小的数。这个可以自己手摸一下。则序列中就有此时全部数中的前 $n$ 大。

对于询问 $\sum\limits_{i=l}^r a_i$，我们考虑将其拆成 $\sum\limits_{i=1}^ra_i-\sum\limits_{i=1}^{l-1}a_i$，于是就变成了两个形如 $\sum\limits_{i=1}^ka_i$ 的询问。

考虑用主席树维护整个序列，类似正常的第 $k$ 大。再用权值线段树维护询问的答案。

对于每一个形如 $\sum\limits_{i=1}^ka_i$ 的询问，我们考虑同时在线段树和主席树上二分，找到原序列中的对应位置并求和。

::::info[code]
```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
int n,m,tot;
int a[500010],rt[500010];
struct node{
	int lson,rson,sum,siz;
}ctr[10000010];
void insert(int root,int x,int l,int r,int fd){
	ctr[x]=ctr[root];
	if(l==r){
		ctr[x].siz++,
		ctr[x].sum+=l;
		return;
	}
	int mid=(l+r)>>1;
	if(fd<=mid){
		ctr[x].lson=++tot;
		insert(ctr[root].lson,ctr[x].lson,l,mid,fd);
	}
	else{
		ctr[x].rson=++tot;
		insert(ctr[root].rson,ctr[x].rson,mid+1,r,fd);
	}
	ctr[x].siz=ctr[ctr[x].lson].siz+ctr[ctr[x].rson].siz,
	ctr[x].sum=ctr[ctr[x].lson].sum+ctr[ctr[x].rson].sum;
}
struct sgt{
	int siz,sum;
}tr[2000010];
void pushup(int x){
	tr[x].siz=tr[x<<1].siz+tr[x<<1|1].siz,
	tr[x].sum=tr[x<<1].sum+tr[x<<1|1].sum;
}
void update(int x,int l,int r,int fd){
	if(l==r){
		tr[x].siz++,tr[x].sum+=l;
		return;
	}
	int mid=(l+r)>>1;
	if(fd<=mid)update(x<<1,l,mid,fd);
	else update(x<<1|1,mid+1,r,fd);
	pushup(x);
}
int find(int l,int r,int find_l,int find_r,int k){
	if(l==r)return k*l;
	int mid=(l+r)>>1,sum=tr[find_l<<1|1].siz+ctr[ctr[find_r].rson].siz;
	if(k<=sum)return find(mid+1,r,find_l<<1|1,ctr[find_r].rson,k);
	return tr[find_l<<1|1].sum+ctr[ctr[find_r].rson].sum+find(l,mid,find_l<<1,ctr[find_r].lson,k-sum);
}
signed main(){
	scanf("%lld%lld",&n,&m);
	for(int i=1;i<=n;i++){
		scanf("%lld",&a[i]);
		rt[i]=++tot;
		insert(rt[i-1],rt[i],1,n,a[i]);
	}
	while(m--){
		int x,l,r;
		scanf("%lld%lld%lld",&x,&l,&r);
		update(1,1,n,x);
		printf("%lld\n",find(1,n,1,rt[r],r)-find(1,n,1,rt[l-1],l-1));
	}
	return 0;
}
```
::::
