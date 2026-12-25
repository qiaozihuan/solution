### 题目大意

有 $n$ 个矩形，要么相互包含要么不相交，另有 $m$ 次操作，每次操作将坐标系上一个点染色，求最终每个矩形里有多少种颜色。

### Solution

注意到矩形要么包含要么分开，形成了树的结构（其实是森林）。打到一个小矩形里的点，会给包含它的所有大矩形加颜色，那么我们可以算出每个点所在的最靠里的小矩形，给小矩形加上这个颜色，问题就变成了：

> 给定一个森林，每个节点（每个矩形）上染了若干颜色，求每棵子树（每个矩形及其包含的小矩形）中有多少种颜色。

然后发现是个 dsu on tree 的板子就做完了。现在的关键在于：如何建出森林 & 如何算出每个点所在的最靠里的小矩形。捕捉到关键词坐标系中的矩形，又有包含和不相交的关系，想到扫描线。

按照正常扫描线的套路，把所有矩形的左右边界（当然上下也可以哈但我写的左右）、所有点的 $y$ 维拎起来，依次扫过去；

1. 遇到了一个左边界：查询线段树上当前区间 $[l, r]$ 被哪个矩形包含，这个矩形就是当前加入的新矩形的父亲，然后将 $[l, r]$ 都赋值为 $id$（新矩形下标）；
2. 遇到了一个右边界：把 $[l, r]$ 这段区间对当前矩形的标记撤销——重新变回父节点标记；
3. 遇到了一个点：查询这个点所在位置属于哪个矩形，给这个矩形加上当前颜色。

当然，这里还要注意一个细节哈：排序时首先按 $x$ 排序，然后相同时还要按种类排序，先左边界，再染色点，最后右边界。

最终复杂度是 $O(n \log n)$ 级别的。

::::success[AC Code（有~~自认为~~比较详细的注释）]
```
#include <bits/stdc++.h>
using namespace std;
const int N=3e5+3;//emmm 我比较懒就开大了点……其实是 3n 的，不过反正内存不会爆：）
int n,m,q,fa[N],tot,b[N],sz[N],ans[N],res;
struct node{
	int x,l,r,id,f;
}a[N]; 
unordered_map<int,int>mp;
set<int>st[N];
vector<int>v[N];
struct SGT{//线段树，支持区间赋值，单点查询
	struct node{
		int l,r,x,lz;
		void tag(int t){ x=lz=t; } //打 tag
	}a[N<<2];
	void build(int p,int l,int r){ //建树
		a[p].l=l,a[p].r=r,a[p].x=0,a[p].lz=-1;
		if(l==r) return;
		int mid=(l+r)>>1;
		build(p<<1,l,mid);
		build(p<<1|1,mid+1,r);
	}
	void down(int p){ //下传懒标记
		if(a[p].lz==-1) return;
		a[p<<1].tag(a[p].lz),a[p<<1|1].tag(a[p].lz);
		a[p].lz=-1;
	}
	void upd(int p,int l,int r,int L,int R,int x){ //区间赋值
		if(L<=l&&r<=R){
			a[p].tag(x);
			return;
		}
		down(p);
		int mid=(l+r)>>1;
		if(L<=mid) upd(p<<1,l,mid,L,R,x);
		if(R>mid) upd(p<<1|1,mid+1,r,L,R,x);
	}
	int qry(int p,int l,int r,int x){ //单点查询
		if(l==r&&l==x) return a[p].x;
		down(p);
		int mid=(l+r)>>1;
		if(x<=mid) return qry(p<<1,l,mid,x);
		else return qry(p<<1|1,mid+1,r,x);
	}
}tr;
int merge(int x,int y){//启发式合并：把小集合合并到大集合里
	if(st[x].size()<st[y].size()) swap(x,y); //不要写成 swap(st[x],st[y])！！！
	for(auto tt:st[y]) st[x].insert(tt);
	st[y].clear();
	return x;
}
void dsu(int x){
	int t=x;
	for(auto y:v[x]){
		dsu(y);
		t=merge(t,y);
	}
	if(t!=x) swap(st[x],st[t]);//因为下标会变来变去的就新开一个 t，最后 swap（注意不要赋值，复杂度会退化至 O(n^2)）
	ans[x]=st[x].size();
}
bool cmp(node x,node y){ return x.x^y.x?x.x<y.x:x.f>y.f; } //排序（先左边界 1，再染色点 0，最后右边界 -1）
int main(){
	ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
	cin>>n>>m;
	for(int i=1,x1,y1,x2,y2;i<=n;i++){
		cin>>x1>>y1>>x2>>y2;
		a[i]={x1,y1,y2,i,1},a[i+n]={x2,y1,y2,i,-1};
		b[i]=y1,b[i+n]=y2;//后续离散化用
	}
	for(int i=1,x,y,k;i<=m;i++){
		cin>>x>>y>>k;a[2*n+i]={x,y,y,k,0};b[2*n+i]=y;
	}q=2*n+m; //q 是所有边界和点的数量
	sort(a+1,a+q+1,cmp);
	sort(b+1,b+q+1);
	for(int i=1;i<=q;i++) if(b[i]!=b[i-1]) mp[b[i]]=++tot;//离散化
	for(int i=1;i<=q;i++) a[i].l=mp[a[i].l],a[i].r=mp[a[i].r];//离散化
	tr.build(1,1,q);
	for(int i=1;i<=q;i++){
		if(a[i].f==1){
			fa[a[i].id]=tr.qry(1,1,q,a[i].l);//算出父节点（因为不存在相交，所以一段区间的标记肯定是一样的，这里取左端点即可）
			v[fa[a[i].id]].push_back(a[i].id);//建树
			tr.upd(1,1,q,a[i].l,a[i].r,a[i].id);//覆盖当前区间
		}
		else if(a[i].f==-1) tr.upd(1,1,q,a[i].l,a[i].r,fa[a[i].id]);//撤回标记
		else st[tr.qry(1,1,q,a[i].l)].insert(a[i].id);//给小矩形加上当前颜色
	}tot=0;
	dsu(0);//要从 0 开始！！！因为是森林！！！
	for(int i=1;i<=n;i++) cout<<ans[i]<<"\n";
	return 0;
}
```
::::
