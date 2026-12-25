赛时写出来的莫名其妙线性空间树套树做法。

~~花了几乎3个小时调试这个题导致T2的重剖的60分没时间写~~

## 分析

先来证明一个小结论，“矩阵 $B$ 的权值 $F(B) \ge k $ ”当且仅当“$[0,k-1]$里的所有整数都在 $B$ 的每一行里出现过或都在 $B$ 的每一列里出现过”

后推前是简单的，直接删每一行或每一列即可。

前推后不是很显然（也可能是我太菜），相当于要求通过“只删除 $\mathrm{mex} \ge k$ 的行或列”来删空矩阵。首先删除过程不会让某行某列的 $\mathrm{mex}$ 变大，因此注意到如果同时有某一行和某一列的 $\mathrm{mex}$ 都不到 $k$ ，那么它们的交点就无法被删去。

因此题目变成了求询问矩阵的“每行 $\mathrm{mex}$ 最小值”和“每列 $\mathrm{mex}$ 最小值”的较大值。

## 实现

以下是“每列 $\mathrm{mex}$ 最小值”的维护，行的维护同理。

回忆一下 [P4137](https://www.luogu.com.cn/problem/P4137) 的线段树做法，求一维序列上一个后缀 $[l,n]$ 的 $mex$ 可以相当于求“在序列中最后一次出现的位置在 $l-1$ 及以前”的最小数（没出现过视作最后一次出现在$0$位置，即整个序列之前）。

同理，本题询问（记作第$l$到$r$列，第$u$到$d$行）离线后按下边界排序，从上到下依次将原矩阵每行的值扔进某个数据结构维护，到达某个询问的下边界就直接查出答案来存下，这个查询可以表示为求满足某个条件的最小数，这个条件是“在第 $l$ 到 $r$ 列的某一列中，这个数最后一次出现是在第 $u-1$ 行及以前”。

相当于这里是处理 $r-l+1$ 个 P4137。

肯定不能直接枚举每一列分别查。考虑到查询一个序列就已经需要 $\Theta(\log )$ 的时间，我们希望能够只查询 $O(\log )$ 个序列。或者说将一些列捆绑起来维护，把第 $l$ 到 $r$ 列分解为 $O(\log )$ 个维护好的列来考虑。这显然又是个线段树。

于是做法很自然就出来了，用线段树套权值线段树来维护，外层线段树叶节点处的权值线段树维护的就是这一列里每个数最后出现的位置。非叶节点处的权值线段树维护的就是这些列里的“最后出现的位置”的最小值。

实现上有个细节，外层线段树叶节点和非叶节点的修改是不同的，叶节点需要直接进入权值线段树修改，非叶节点则需要外层线段树子节点处对应的权值线段树维护的值取 $\min$。

最后是空间，列的 $\mathrm{mex}$ 显然不会超过行数 $n$，故超过 $n$ 的值当作 $n$ 即可，因此值域为 $[0,n]$ ，共 $n+1$ 个数，内层权值线段树每一个所用空间不超过$2(n+1)$，而外层线段树用了 $2m$ 个结点，所以空间是线性的。

时间复杂度 $O((nm+q)\log n\log m)$，空间 $O(nm+q)$

代码：
```cpp
#include <cstdio>
#include <algorithm>
inline int rd(){
	int x=0;
	char c=getchar();
	while(c<'0'||c>'9')c=getchar();
	while(c>='0'&&c<='9')x=x*10+(c^48),c=getchar();
	return x;
}
const int SZ=300010;
int n,m,q,lm;
inline int mmin(const int x,const int y){return x<y?x:y;}
inline int mmax(const int x,const int y){return x>y?x:y;}
struct mtr{
	int v[SZ];
	inline int *const operator [](const int x){return v+(x-1)*m;}
	inline const int *const operator [](const int x)const{return v+(x-1)*m;}
}a;
const int node_cnt=SZ*5;
int ls[node_cnt],rs[node_cnt],mn[node_cnt];
int rt[SZ<<2],tot;
inline int nw(){return ++tot,ls[tot]=rs[tot]=mn[tot]=0,tot;}
inline void refresh(const int p){mn[p]=mmin(mn[ls[p]],mn[rs[p]]);}
void in_chg(const int l,const int r,const int p,const int w,const int v){
	if(l==r){mn[p]=v;return;}
	const int mid=l+r>>1;
	if(w<=mid){
		if(!ls[p])ls[p]=nw();
		in_chg(l,mid,ls[p],w,v);
	}
	else{
		if(!rs[p])rs[p]=nw();
		in_chg(mid+1,r,rs[p],w,v);
	}
	refresh(p);
}
void refresh_out(const int l,const int r,const int p,const int lp,const int rp,const int w){
	mn[p]=mmin(mn[lp],mn[rp]);
	if(l==r)return;
	const int mid=l+r>>1;
	if(w<=mid){
		if(!ls[p])ls[p]=nw();
		refresh_out(l,mid,ls[p],ls[lp],ls[rp],w);
	}
	else{
		if(!rs[p])rs[p]=nw();
		refresh_out(mid+1,r,rs[p],rs[lp],rs[rp],w);
	}
}
void chg(const int l,const int r,const int p,const int w,const int v,const int ocr){
	if(!rt[p])rt[p]=nw();
	if(l==r)return in_chg(0,lm,rt[p],v,ocr);
	const int mid=l+r>>1;
	if(w<=mid)chg(l,mid,p<<1,w,v,ocr);
	else chg(mid+1,r,p<<1|1,w,v,ocr);
	refresh_out(0,lm,rt[p],rt[p<<1],rt[p<<1|1],v);
}
int pts[40],ptot;
void drag(const int l,const int r,const int p,const int b,const int e){
	if(b<=l && e>=r){pts[++ptot]=rt[p];return;}
	const int mid=l+r>>1;
	if(b<=mid)drag(l,mid,p<<1,b,e);
	if(e>mid)drag(mid+1,r,p<<1|1,b,e);
}
inline int qus(const int b,const int e,const int v,const int nlm){
	ptot=0,drag(1,nlm,1,b,e);
	int l=0,r=lm,mid;
	while(l<r){
		int mns=lm;
		for(int i=1;i<=ptot;++i)
			mns=mmin(mns,mn[ls[pts[i]]]);
		mid=l+r>>1;
		if(mns<v){
			for(int i=1;i<=ptot;++i)
				pts[i]=ls[pts[i]];
			r=mid;
		}
		else{
			for(int i=1;i<=ptot;++i)
				pts[i]=rs[pts[i]];
			l=mid+1;
		}
	}
	return l;
}
int l[SZ],r[SZ],u[SZ],d[SZ],p[SZ],ans[SZ];
inline bool cmp1(const int x,const int y){return d[x]<d[y];}
inline bool cmp2(const int x,const int y){return r[x]<r[y];}
int main(){
	n=rd(),m=rd(),q=rd();
	for(int i=1;i<=n;++i)
		for(int j=1;j<=m;++j)
			a[i][j]=rd();
	for(int i=1;i<=q;++i)
		u[i]=rd(),l[i]=rd(),d[i]=rd(),r[i]=rd(),p[i]=i;
	std::sort(p+1,p+q+1,cmp1),lm=n;
	for(int i=1,at=1;i<=n;++i){
		for(int j=1;j<=m;++j)
			chg(1,m,1,j,mmin(a[i][j],lm),i);
		while(at<=q && d[p[at]]==i){
			const int atq=p[at];
			ans[atq]=qus(l[atq],r[atq],u[atq],m),++at;
		}
	}
	tot=0;
	for(int i=mmin(n,m)<<2;i;--i)rt[i]=0;
	std::sort(p+1,p+q+1,cmp2),lm=m;
	for(int j=1,at=1;j<=m;++j){
		for(int i=1;i<=n;++i)
			chg(1,n,1,i,mmin(a[i][j],lm),j);
		while(at<=q && r[p[at]]==j){
			const int atq=p[at];
			ans[atq]=mmax(ans[atq],qus(u[atq],d[atq],l[atq],n)),++at;
		}
	}
	for(int i=1;i<=q;++i)printf("%d\n",ans[i]);
	return 0;
}
```
