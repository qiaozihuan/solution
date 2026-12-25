这种类似完全图的最小生成树问题，自然还是考虑 Boruvka 算法。

简单说一下 Boruvka 算法，每轮对于每个点，找到**不在同一连通块的最小边**，然后**同一连通块选择最小的边**连出去，可以发现这样每轮连通块数量至少减半，所以最多进行 $O(\log n)$ 轮。

那么问题就在于找到不在同一连通块的最小边，这和找最小边几乎相同，因为我们只需要在记录最小值的同时，记录**不与最小值在同一连通块的次小值**即可。

考虑怎么找最小值，首先将绝对值拆开。将点按照 $b_i$ 排序，从前到后扫一次，再从后到前扫一次。

那么相当于求前缀区间有交的最小值，区间有交可以离散化后用线段树来解决，就是区间取最小值，区间查询最小值。

如果一个连通块找不到出边，就是无解。

时间复杂度 $O(n\log^2 n)$。

参考代码（用了标记永久化的写法）：

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=1e5+5;
struct node{
	int a,b,l,r;
}t[N];
int T,n,p[N],m,fa[N],to[N],tv[N],id[N];
struct val{
	int c1,c2,v1,v2;
}v1[N<<2],v2[N<<2];
int gf(int x){
	return fa[x]==x?fa[x]:fa[x]=gf(fa[x]);
}
bool cmp(int x,int y){
	return t[x].b<t[y].b;
}
inline void upd(val &x,int c,int v){
	if(!x.c1){
		x.c1=c,x.v1=v;
		return;
	}
	if(v>=x.v1){
		if(c==x.c1)return;
		if(!x.c2||v<x.v2)x.c2=c,x.v2=v;
		return;
	}
	if(c==x.c1){
		x.v1=v;
		return;
	}
	x.c2=x.c1,x.v2=x.v1;
	x.c1=c,x.v1=v;
}
#define L k<<1
#define R k<<1|1
inline void build(int k,int l,int r){
	v1[k]=v2[k]={0,0,0,0};
	if(l==r)return;
	int mid=l+r>>1;
	build(L,l,mid),build(R,mid+1,r);
}
inline void Upd(int c1,int c2,int v){
	if(!c2)return;
	if(!to[c1]||tv[c1]>v){
		to[c1]=c2;
		tv[c1]=v;
	}
}
void qry(int k,int l,int r,int x,int y,int v,int w1,int w2){
	if(x<=l&&r<=y){
		if(v2[k].c1==fa[v])Upd(fa[v],v2[k].c2,v2[k].v2+w1);
		else Upd(fa[v],v2[k].c1,v2[k].v1+w1);
		upd(v1[k],fa[v],w2);
		upd(v2[k],fa[v],w2);
		return;
	}
	if(v1[k].c1==fa[v])Upd(fa[v],v1[k].c2,v1[k].v2+w1);
	else Upd(fa[v],v1[k].c1,v1[k].v1+w1);
	upd(v2[k],fa[v],w2);
	int mid=l+r>>1;
	if(x<=mid)qry(L,l,mid,x,y,v,w1,w2);
	if(y>mid)qry(R,mid+1,r,x,y,v,w1,w2);
}
void solve(){
	scanf("%d",&n);
	m=0;
	for(int i=1;i<=n;++i){
		fa[i]=id[i]=i;
		scanf("%d%d%d%d",&t[i].l,&t[i].r,&t[i].a,&t[i].b);
		p[++m]=t[i].l;
	}
	sort(p+1,p+m+1);
	m=unique(p+1,p+m+1)-p-1;
	sort(id+1,id+n+1,cmp);
	for(int i=1,x;i<=n;++i){
		x=id[i];
		t[x].l=lower_bound(p+1,p+m+1,t[x].l)-p;
		t[x].r=upper_bound(p+1,p+m+1,t[x].r)-p-1;
	}
	int cnt=n;
	long long ans=0;
	while(cnt>1){
		for(int i=1;i<=n;++i)if(gf(i)==i)to[i]=tv[i]=0;
		build(1,1,m);
		for(int i=1;i<=n;++i){
			int x=id[i];
			qry(1,1,m,t[x].l,t[x].r,x,t[x].a+t[x].b,t[x].a-t[x].b);
		}
		build(1,1,m);
		for(int i=n;i;--i){
			int x=id[i];
			qry(1,1,m,t[x].l,t[x].r,x,t[x].a-t[x].b,t[x].a+t[x].b);
		}
		for(int i=1;i<=n;++i)if(gf(i)==i){
			if(!to[i])return puts("-1"),void();
			if(gf(i)!=gf(to[i]))fa[i]=to[i],--cnt,ans+=tv[i];
		}
	}
	printf("%lld\n",ans);
}
int main(){
	scanf("%d",&T);
	while(T--)solve();
	return 0;
}
```
