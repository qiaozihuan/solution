提供一个好写简洁的写法。

不难发现，对于一个询问 $i$ 店里存在感染者的时间是一个区间，设其为 $[l_i,r_i)$，其中 $l_i$ 一定等于$L_{P_i}$。假如我们能求出 $r_i$，那么就变成了一个二维数点问题：

满足 $R_j - L_j \ge X_i,R_j \in [l_i+X_i,r_i]$ 的 $j$ 个数。

$r_i$ 实际上是能感染的人的 $R$ 的最大值。考虑暴力怎么求：动态维护 $r_i$，每次贪心的找到 $r_i - L \ge X_i$ 的 $R$ 最大的进行感染，然后将 $r_i$ 赋值为 $R$，直到找不到或 $R \le r_i$。

想一下发现不需要 $R$ 最大，只需要保证 $R > r_i$ 也一定能找到。于是抛开了 $X_i$ 对找 $r_i$ 的限制，就可以预处理了。对于每个点 $x$ 排序后找到 $R$ 大于它的 $L$ 最小的点 $y$，向其连一条边权为 $R_x - L_y$ 的有向边，整个构成一个内向森林。求 $r_i$ 就是跳 $P_i$ 的祖先直到边权小于 $X_i$，可以倍增，也可以在扫描线的同时用并查集维护。

然后关键部分就完了。最后将询问的 $X_i$ 从大到小排序，用两个指针分别维护 $R - L  \ge X$ 的人加入树状数组和并查集向父亲合并，做扫描线即可。小常数 $O(n \log n)$。


```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=1e5+5;
int n,q,l[N],r[N],fa[N],f[N],w[N],idx;
int find(int x){return f[x]==x?x:f[x]=find(f[x]);}
struct node{
	int x,y;
	inline bool operator<(node b)const{return x<b.x;}
}a[N],b[N],c[N],d[N];
int t[N],ans[N],p[N];
inline void add(int x,int y){for(;x<=idx;x+=x&-x) t[x]+=y;}
inline int query(int x){
	int ans=0;
	for(;x;x-=x&-x) ans+=t[x];
	return ans;
}
int main(){
	read(n);
	for(int i=1;i<=n;++i) read(l[i]),read(r[i]),w[++idx]=r[i],a[i]=(node){r[i],i};
	sort(w+1,w+idx+1);
	idx=unique(w+1,w+idx+1)-w-1;
	sort(a+1,a+n+1);
	node lt={1<<30,0};
	for(int i=n;i;){
		int j=i;
		while(j&&a[j].x==a[i].x) fa[a[j--].y]=lt.y;
		while(i>j) lt=min(lt,(node){l[a[i].y],a[i].y}),--i;
	}
	for(int i=1;i<=n;++i){
		f[i]=i;
		if(fa[i]) c[i]=(node){r[i]-max(l[fa[i]],l[i]),i};
		else c[i].x=-1;
		d[i]=(node){r[i]-l[i],i};
		r[i]=lower_bound(w+1,w+idx+1,r[i])-w;
	}
	read(q);
	for(int i=1;i<=q;++i){
		read(p[i]),read(b[i].x);
		b[i].y=i;
	}
	sort(b+1,b+q+1);
	sort(c+1,c+n+1);
	sort(d+1,d+n+1);
	for(int i=q,j=n,k=n;i;--i){
		while(j&&c[j].x>=b[i].x) f[c[j].y]=fa[c[j].y],--j;
		while(k&&d[k].x>=b[i].x) add(r[d[k--].y],1);
		if(w[r[p[b[i].y]]]-l[p[b[i].y]]<b[i].x){ans[b[i].y]=1;continue;}
		ans[b[i].y]=query(r[find(p[b[i].y])])-query(lower_bound(w+1,w+idx+1,l[p[b[i].y]]+b[i].x)-w-1);
	}
	for(int i=1;i<=q;++i) print(ans[i]),pc('\n');
	flush();
	return 0;
}
```
