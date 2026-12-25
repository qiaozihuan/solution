在 @Starrykiller 的指导下，我过了这个题。

先按**直接**优于关系把有向图建出来，询问就是查询两点可达性。因为任意两点都有 $a$ 优于 $b$ 或 $b$ 优于 $a$，所以这个图是竞赛图。所以缩点后是一条链，链上每个点向前面所有点连边。

我们直接按 $a$ 优于 $b$ 的关系排序，即 $ comp(a,b)=[b 优于 a]$。这样排序后看似很乱，实际上不在一个强连通分量里的点大小关系已经排好了，所以一个分量是一个区间。

然后就简单了。考虑对于每一个点，找到他前面排名最小的优于他的点，则这个区间里的点都是一个分量里的。证明考虑分讨每个点与他在分量里连向的点的排名大小关系。

看其他代码都是用 cdq 求这个点，但是并不用。因为只会合并 $O(n)$ 次，所以可以一边判断优于当前点的点的存在性一边往前推。判断存在性可以使用主席树。发现倒着遍历询问的点是不升的，那么直接使用普通线段树，往前推时在线段树上删除就行了。

按理说排序不应使用 sort，但实测没有问题。


```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=5e5+5;
int n,q,a[N],b[N],c[N],d[N],id[N],rk[N],f[N];
int find(int x){return f[x]==x?x:f[x]=find(f[x]);} 
inline bool cmp(int x,int y){return (a[x]<a[y])+(b[x]<b[y])+(c[x]<c[y])<2;}
struct Miss_SGT{
	int t[1<<20];
	#define mid ((l+r)>>1)
	#define ls 2*p,l,mid
	#define rs 2*p+1,mid+1,r
	void build(int p,int l,int r){
		if(l==r) return t[p]=d[l],void();
		build(ls),build(rs);
		t[p]=min(t[2*p],t[2*p+1]);
	} 
	void change(int p,int l,int r,int x){
		if(l==r) return t[p]=N,void();
		if(x<=mid) change(ls,x);
		else change(rs,x);
		t[p]=min(t[2*p],t[2*p+1]);
	}
	bool query(int p,int l,int r,int rt,int x){
		if(t[p]>=x) return 0;
		if(r<=rt||query(ls,rt,x)) return 1;
		return mid<rt&&query(rs,rt,x);
	}
}T1,T2,T3;
inline void delet(int i){
	T1.change(1,1,n,a[i]);
	T2.change(1,1,n,a[i]);
	T3.change(1,1,n,b[i]);
}
int cur;
inline bool query(int i){
	if(cur==1){
		bool w=T1.query(1,1,n,a[i],b[i]);
		if(w) return 1;
		++cur;
	}
	if(cur==2){
		bool w=T2.query(1,1,n,a[i],c[i]);
		if(w) return 1;
		++cur;
	}
	return T3.query(1,1,n,b[i],c[i]);
}
int main(){
	read(n);
	for(int i=1;i<=n;++i) read(a[i]);
	for(int i=1;i<=n;++i) read(b[i]);
	for(int i=1;i<=n;++i) read(c[i]);
	for(int i=1;i<=n;++i) id[i]=f[i]=i;
	stable_sort(id+1,id+n+1,cmp);
	for(int i=1;i<=n;++i) rk[id[i]]=i;
	for(int i=1;i<=n;++i) d[a[i]]=b[i];
	T1.build(1,1,n);
	for(int i=1;i<=n;++i) d[a[i]]=c[i];
	T2.build(1,1,n);
	for(int i=1;i<=n;++i) d[b[i]]=c[i];
	T3.build(1,1,n);
	for(int i=n;i;--i){
		if(f[i]==i) delet(id[i]);
		cur=1;
		for(int j=find(i);j>1&&query(id[i]);) f[j]=j-1,delet(id[--j]);
	}
	for(int i=1;i<=n;++i) f[i]=f[f[i]];
	read(q);
	while(q--){
		int u,v;
		read(u),read(v);
		put(find(rk[u])>=find(rk[v])?"TAK\n":"NIE\n");
	}
	flush();
	return 0;
}
```
