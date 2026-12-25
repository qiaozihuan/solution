神奇的 KDT 分治（主要是因为自己不会历史最大值）。

# 分析

对于询问维护一个 KDT，考虑一个区间与另一个区间有交可以写成一组不等式，据此，对于一个元素可能贡献的范围就可以在 KDT 上打标记。

那么，考虑如何计算答案，发现这本质上就是一个最大子段和问题，这里可以使用按值（即输入顺序）依次插入，维护一个历史最大值。

另一种方法就可以考虑加入所有元素之后一起查询，此时一个点所受的影响就是根到该节点的链上所有元素集合的最大子段和。这一结构形似线段树分治，我们可以仅考虑新增一个元素与回退上一个操作，而这一点可以使用链表维护最大子段和。

# 代码

```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
const int M=2e5+10,N=5e4+10,K=2;
int b[M],n,m,root,ans[M],cnt[N],l[N],r[N];
struct node{
	int px[2];
}a[N],c[M];
struct tree{
	int ls,rs,mn[2],mx[2];
	vector<int>laz,nw;
}tr[M];
inline void pushup(int u){
	int ls=tr[u].ls,rs=tr[u].rs;
	for(int i=0;i<K;++i){
		tr[u].mn[i]=tr[u].mx[i]=c[u].px[i];
		if(ls){
			tr[u].mn[i]=min(tr[u].mn[i],tr[ls].mn[i]);
			tr[u].mx[i]=max(tr[u].mx[i],tr[ls].mx[i]);
		}
		if(rs){
			tr[u].mn[i]=min(tr[u].mn[i],tr[rs].mn[i]);
			tr[u].mx[i]=max(tr[u].mx[i],tr[rs].mx[i]);
		}
	}
}
inline int build(int l,int r,int d){
	int mid=l+r>>1;
	nth_element(b+l,b+mid,b+r+1,[&](int x,int y){return c[x].px[d]<c[y].px[d];});
	int u=b[mid];
	if(l<mid) tr[u].ls=build(l,mid-1,d^1);
	if(mid<r) tr[u].rs=build(mid+1,r,d^1);
	pushup(u);
	return u;
}
inline void mdf(int u,int lx,int ly,int tm){//1<=l<=lx;ly<=y<=inf
	if(tr[u].mx[0]<=lx&&tr[u].mn[1]>=ly) return (void)tr[u].laz.push_back(tm);
	if(c[u].px[0]<=lx&&c[u].px[1]>=ly) tr[u].nw.push_back(tm);
	int ls=tr[u].ls,rs=tr[u].rs;
	if(ls&&tr[ls].mn[0]<=lx&&ly<=tr[ls].mx[1]) mdf(ls,lx,ly,tm);
	if(rs&&tr[rs].mn[0]<=lx&&ly<=tr[rs].mx[1]) mdf(rs,lx,ly,tm);
}
inline void add(int x,int &res){
	if(!cnt[x]++){
		l[x]=l[x-1],r[x]=r[x+1];
		l[r[x]-1]=l[x],r[l[x]+1]=r[x];
		assert(r[x]>x&&l[x]<x);
		res=max(res,r[x]-l[x]-1);
	}
}
inline void del(int x){
	if(!--cnt[x]){
		int tl=l[x],tr=r[x];
		l[tr-1]=r[tl+1]=x;
		l[x]=r[x]=x;
	}
}
inline void query(int u,int res){
	for(int i:tr[u].laz) add(i,res);
	int tmp=res;
	for(int i:tr[u].nw) add(i,res);
	ans[u]=res;
	for(int i=(int)tr[u].nw.size()-1;~i;--i) del(tr[u].nw[i]);
	if(tr[u].ls) query(tr[u].ls,tmp);
	if(tr[u].rs) query(tr[u].rs,tmp);
	for(int i=(int)tr[u].laz.size()-1;~i;--i) del(tr[u].laz[i]);
}
int main(){
	scanf("%d%d",&n,&m);
	for(int i=1;i<=n;++i) scanf("%d%d",&a[i].px[0],&a[i].px[1]);
	for(int i=1;i<=m;++i){
		scanf("%d%d",&c[i].px[0],&c[i].px[1]);
		b[i]=i;
	}
	root=build(1,m,0);
	for(int i=1;i<=n;++i){
		mdf(root,a[i].px[1],a[i].px[0],i);
		l[i]=r[i]=i;
	}
	l[n+1]=r[n+1]=n+1;
	query(root,0);
	for(int i=1;i<=m;++i) printf("%d\n",ans[i]);
	return 0;
}
```
