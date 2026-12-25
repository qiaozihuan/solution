> $\forall\, 1\le k \le n,$ 求所有长度为 $k$ 的子区间 $\text{mex}$ 的 $\text{mex}$。

> $1 \le n \le 10^5,0 \le a_i \le n$

场上没调出来，把队伍送出复赛线了。

$\text{mex}$ 题的一个关键是如何消掉 `不存在 x` 的限制。

对于一个数 $x$，将 $x$ 所在位置拿出来，将序列划分成 $k$ 个连续段（显然 $O(\sum k)=O(n)$）。考虑一个连续段能贡献到哪些 $len$。

由于限制变宽松了（只要求 $0\sim x-1$ 出现过），因此枚举连续段中每一个 $l$，$r$ 是单调递增且能取满一个后缀，**所以这些区间长度的并一定还是一个区间**。

所以只要能快速找到每个连续段的贡献区间这题就做完了。

贡献区间的 $R$ 是好处理的，即连续段长度。问题是如何求 $L$。

考虑动态维护每个 $l$ 对应的最小的 $r$ 满足 $[l,r]$ 内出现过 $0\sim x-1$。从小到大枚举 $x$，那么每一个连续段对 $r$ 的更新即区间对连续段右端点取 $
\max$。即区间取 $\max$，区间查询 $(r-l+1)_{\min}$，这可以通过吉司机线段树的均摊维护。

注意要线段树上二分出第一个合法的 $l$。

时间复杂度 $O(n\log n)$。

```
#include<bits/stdc++.h>
#define il inline
using namespace std;
const int maxn=100010;
const int MAXN=maxn*30;
const int inf=1<<30;
il int read(){
	int x=0;
	char c=getchar();
	for(;!(c>='0'&&c<='9');c=getchar());
	for(;c>='0'&&c<='9';c=getchar())
		x=(x<<1)+(x<<3)+c-'0';
	return x;
}
int d[MAXN],tag[MAXN];
///////////////////////
int d1[MAXN],d2[MAXN];
int d1_L[MAXN],d3[MAXN];
int lz[MAXN];
//d1:min(R)
//d2:cmin(R)
//d1_L max(L)->Rmin
//d3:min(R-L+1) except Rmin
int L[maxn],R[maxn];
int n,a[maxn];
int loc[maxn],m;
int ans[maxn];
vector<int>v[maxn];
void pushup(int i){
	if(d1[i<<1]>=d1[i<<1|1])
		d1_L[i]=d1_L[i<<1|1];
	else d1_L[i]=d1_L[i<<1];
	if(d1[i<<1]==d1[i<<1|1]){
		d2[i]=min(d2[i<<1],d2[i<<1|1]);
		d3[i]=min(d3[i<<1],d3[i<<1|1]);
	}
	else{
		d2[i]=min(min(d2[i<<1],d2[i<<1|1]),max(d1[i<<1],d1[i<<1|1]));
		d3[i]=min(d3[i<<1],d3[i<<1|1]);
		if(d1[i<<1]>d1[i<<1|1])
			d3[i]=min(d3[i],d1[i<<1]-d1_L[i<<1]+1);
		else d3[i]=min(d3[i],d1[i<<1|1]-d1_L[i<<1|1]+1);
	}
	d1[i]=min(d1[i<<1],d1[i<<1|1]);
}
void pushdown(int i){
	if(!lz[i]) return ;
	if(d1[i<<1]<=lz[i])
		d1[i<<1]=lz[i<<1]=lz[i];
	if(d1[i<<1|1]<=lz[i])
		d1[i<<1|1]=lz[i<<1|1]=lz[i];
	lz[i]=0;
}
void build(int i,int l,int r){ 
	d[i]=r-l+1;
	if(l==r){
		d1[i]=d1_L[i]=l;
		d2[i]=d3[i]=inf;
		return ;
	}int mid=l+r>>1;
	build(i<<1,l,mid);
	build(i<<1|1,mid+1,r);
	pushup(i);
}
void optMx(int i,int l,int r,int L,int R,int x){
	if(x<d1[i]) return ;
	if(l>R||r<L) return ;
	if(l>=L&&r<=R&&x<d2[i])
		return d1[i]=x,lz[i]=x,void();
	int mid=l+r>>1;
	pushdown(i);
	if(mid>=L) optMx(i<<1,l,mid,L,R,x);
	if(mid<R) optMx(i<<1|1,mid+1,r,L,R,x);
	pushup(i);
}
int getMn1(int i,int l,int r,int L,int R){
	if(l>R||r<L) return inf;
	if(l>=L&&r<=R) return d1[i];
	pushdown(i);
	int mid=l+r>>1;
	return min(getMn1(i<<1,l,mid,L,R),getMn1(i<<1|1,mid+1,r,L,R));
}
int getMn2(int i,int l,int r,int L,int R){
	if(l>R||r<L) return inf;
	if(l>=L&&r<=R) return min(d3[i],d1[i]-d1_L[i]+1);
	int mid=l+r>>1;
	pushdown(i);
	return min(getMn2(i<<1,l,mid,L,R),getMn2(i<<1|1,mid+1,r,L,R));
}
int Lst(int i,int l,int r,int L,int R,int x){
	if(d1[i]>x||l>R||r<L) return -inf;
	if(l==r) return l;
	int mid=l+r>>1;
	pushdown(i);
	if(l>=L&&r<=R){
		if(d1[i<<1|1]<=x) return Lst(i<<1|1,mid+1,r,L,R,x);
		else return Lst(i<<1,l,mid,L,R,x);
	}
	return max(Lst(i<<1,l,mid,L,R,x),Lst(i<<1|1,mid+1,r,L,R,x));
}
////////////
void Add(int i,int l,int r,int L,int R){
	if(l>=L&&r<=R){
		tag[i]=1;
		return ;
	}int mid=l+r>>1;
	if(mid>=L) Add(i<<1,l,mid,L,R);
	if(mid<R) Add(i<<1|1,mid+1,r,L,R); 
}
void clear(int i,int l,int r,int L,int R){
	if(l>=L&&r<=R){
		tag[i]=0;
		return ;
	}int mid=l+r>>1;
	if(mid>=L) clear(i<<1,l,mid,L,R);
	if(mid<R) clear(i<<1|1,mid+1,r,L,R); 
}
void calc(int ANS,int i,int j,int l,int r){
	if(tag[j]) return ;
	if(!d[i]) return ;
	if(l==r){
		ans[l]=ANS,d[i]=0;
		return ;
	}int mid=l+r>>1;
	calc(ANS,i<<1,j<<1,l,mid);
	calc(ANS,i<<1|1,j<<1|1,mid+1,r);
	d[i]=d[i<<1]+d[i<<1|1];
}
int main(){
	freopen("CF.in","r",stdin);
	freopen("CF.out","w",stdout);
	n=read();
	for(int i=1;i<=n;i++)
		a[i]=read(),v[a[i]].push_back(i);
	build(1,1,n);
	memset(ans,-1,sizeof(ans));
	for(int i=0;i<=n;i++){
		loc[m=1]=0;
		for(auto x:v[i]) loc[++m]=x;
		loc[++m]=n+1;
		for(int i=2;i<=m;i++){
			if(getMn1(1,1,n,loc[i-1]+1,loc[i]-1)>=loc[i]){
				L[i]=R[i]=0;
				continue;
			}
			R[i]=loc[i]-loc[i-1]-1;
			L[i]=getMn2(1,1,n,loc[i-1]+1,Lst(1,1,n,loc[i-1]+1,loc[i]-1,loc[i]-1));
		}
		
		for(int i=2;i<=m;i++)
			optMx(1,1,n,loc[i-1]+1,loc[i]-1,i==m?inf-1:loc[i]);
		for(int i=1;i<=m;i++)
			 if(L[i]) Add(1,1,n,L[i],R[i]);
		calc(i,1,1,1,n);
		for(int i=1;i<=m;i++)
			if(L[i]) clear(1,1,n,L[i],R[i]);
	}
	for(int i=1;i<=n;i++)
		printf("%d ",ans[i]);
	return 0;
} 
```
