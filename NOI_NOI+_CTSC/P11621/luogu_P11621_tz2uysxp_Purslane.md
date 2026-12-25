# Solution

得加训 Ynoi 了，经典套路一个都不知道。 /fn

这道题意思就是平面等腰直角三角形加，求平面矩形和。

显然要将矩形拆成 $\{(x,y) | x \ge X,y \ge Y\}$ 的 $\frac{1}{4}$ 平面。（这种方法似乎是 4-side 矩形向 2-side 矩形的转化？记不清了）

而修改的图形也是封闭的，所以尝试将其改为开放体系。

![](https://s21.ax1x.com/2025/03/04/pEGxs9e.png)

如图所示。显然你会处理 2-side 的矩形加矩形求和（所以你还要把图中的 3-side 矩形拆开），因此只需要解决怎么角加 2-side 矩形求和。

而这个就很好做了——分类讨论一下角的顶点和查询矩形之间的关系，做两遍 cdq 分治即可。

> 还是说一下怎么 cdq 分治。如果角的顶点在 2-side 矩形内部，那么会得到一个边长为 $y_1 - y_0+1$ 的等腰直角三角形（$(x_0,y_0)$ 是查询矩形的顶点，$(x_1,y_1)$ 是角的顶点）。需要满足的限制是 $x_1 \ge x_0$ 和 $y_1 \ge y_0$。否则，如果角顶点在 $(x_0,y_0)$ 右下，即 $x_1 < x_0$ 且 $x_0+y_0 \le x_1+y_1$，会得到一个边长为 $(x_1+y_1) - (x_0+y_0) + 1$ 的等腰直角三角形。在三维偏序的过程中维护一些东西的和即可。

稍微卡一下常数就能过。

本题最核心的操作就是将平面上的图形通过容斥改为“开集”，从而减少限制，便于进行 cdq 分治。

```cpp
#include<bits/stdc++.h>
#define ui unsigned int
#define ffor(i,a,b) for(int i=(a);i<=(b);i++)
#define roff(i,a,b) for(int i=(a);i>=(b);i--)
using namespace std;
const int MAXN=1e6+10;
int n,m,k,tot,lsh[MAXN],ok[MAXN];
struct INFO {int x,y,yy,id,op;ui val;bool tp;}q[MAXN],qq[MAXN];
ui ans[MAXN];
struct INFO1 {ui cnt,sx,sy,sxy;}t1[MAXN];
struct INFO2 {ui cnt,sx,sxx;}t2[MAXN];
inline INFO1 operator +(const INFO1 A,const INFO1 B) {return {A.cnt+B.cnt,A.sx+B.sx,A.sy+B.sy,A.sxy+B.sxy};}
inline INFO2 operator +(const INFO2 A,const INFO2 B) {return {A.cnt+B.cnt,A.sx+B.sx,A.sxx+B.sxx};}
inline void update1(int pos,const INFO1 v) {pos=tot-pos+1;while(pos<=tot) t1[pos]=t1[pos]+v,pos+=pos&-pos;return ;}
inline void update2(int pos,const INFO2 v) {pos=tot-pos+1;while(pos<=tot) t2[pos]=t2[pos]+v,pos+=pos&-pos;return ;}
inline INFO1 query1(int pos) {pos=tot-pos+1;INFO1 ans={0,0,0,0};while(pos) ans=ans+t1[pos],pos-=pos&-pos;return ans;}
inline INFO2 query2(int pos) {pos=tot-pos+1;INFO2 ans={0,0,0};while(pos) ans=ans+t2[pos],pos-=pos&-pos;return ans;}
inline void clear1(int pos) {pos=tot-pos+1;while(pos<=tot) t1[pos]={0,0,0,0},pos+=pos&-pos;return ;}
inline void clear2(int pos) {pos=tot-pos+1;while(pos<=tot) t2[pos]={0,0,0},pos+=pos&-pos;return ;}
inline void cdq(const int l,const int r) {
	if(l==r) return ;
	int mid=(l+r>>1);
	cdq(l,mid),cdq(mid+1,r);
	ffor(i,l,r) q[i].tp=(i>mid);
	sort(q+l,q+r+1,[](INFO A,INFO B) {
		if(A.x!=B.x) return A.x>B.x;
		return A.op>B.op;
	});
	ffor(i,l,r) {
		if(q[i].op>=2&&q[i].tp==0) {
			if(q[i].op==2) update1(q[i].yy,{q[i].val,q[i].x*q[i].val,q[i].y*q[i].val,q[i].x*q[i].y*q[i].val});
			else update2(q[i].yy,{q[i].val,q[i].y*q[i].val,q[i].y*q[i].y*q[i].val});
		}
		else if(q[i].op==1&&q[i].tp==1) {
			int id=q[i].id;
			ui ad=0;
			auto i1=query1(q[i].yy);
			auto i2=query2(q[i].yy);	
			ad+=2*(q[i].x*q[i].y*i1.cnt-q[i].x*i1.sy-q[i].y*i1.sx+i1.sxy);
			ad+=i2.sxx-i2.sx*q[i].y*2+q[i].y*q[i].y*i2.cnt-3*i2.cnt*q[i].y+3*i2.sx+2*i2.cnt;
			ans[id]+=ad*q[i].val;
		}
	}
	ffor(i,l,r) if(q[i].op>=2&&q[i].tp==0) if(q[i].op==2) clear1(q[i].yy); else clear2(q[i].yy);
	return ;
}
inline void Cdq(const int l,const int r) {
	if(l==r) return ;
	int mid=(l+r>>1);
	Cdq(l,mid),Cdq(mid+1,r);
	ffor(i,l,r) q[i].tp=(i>mid);
	sort(q+l,q+r+1,[](INFO A,INFO B) {
		if(A.x!=B.x) return A.x<B.x;
		return A.op<B.op;
	});
	ffor(i,l,r) {
		if(q[i].op==3&&q[i].tp==0) update2(q[i].yy,{q[i].val,q[i].y*q[i].val,q[i].y*q[i].y*q[i].val});
		else if(q[i].op==1&&q[i].tp==1) {
			int id=q[i].id;
			ui ad=0;
			auto i2=query2(q[i].yy);	
			ad+=i2.sxx-i2.sx*q[i].y*2+q[i].y*q[i].y*i2.cnt-3*i2.cnt*q[i].y+3*i2.sx+2*i2.cnt;
			ans[id]+=ad*q[i].val;
		}
	}
	ffor(i,l,r) if(q[i].op==3&&q[i].tp==0) clear2(q[i].yy);
	return ;
}
int main() {
	ios::sync_with_stdio(false),cin.tie(0),cout.tie(0);
	cin>>n;
	ffor(i,1,n) {
		int op;
		cin>>op;
		if(op==1) {
			int x,y,d,w;
			cin>>x>>y>>d>>w,d--;
			q[++k]={x,y+d,-1,i,3,w};
			q[++k]={x+d+1,y-1,-1,i,3,-w};
			q[++k]={x+d+1,y,-1,i,2,-w};
			q[++k]={x,y,-1,i,2,w};
		}
		else {
			ok[i]=1;
			int x,y,xx,yy;
			cin>>x>>xx>>y>>yy;
			q[++k]={x,y,-1,i,1,1};
			q[++k]={xx+1,y,-1,i,1,(ui)-1};
			q[++k]={x,yy+1,-1,i,1,(ui)-1};
			q[++k]={xx+1,yy+1,-1,i,1,1};
		}
	}
	ffor(i,1,k) lsh[++tot]=q[i].y;
	sort(lsh+1,lsh+tot+1),tot=unique(lsh+1,lsh+tot+1)-lsh-1;
	ffor(i,1,k) q[i].yy=lower_bound(lsh+1,lsh+tot+1,q[i].y)-lsh;
	cdq(1,k);
	
	tot=0;
	int p=0;
	ffor(i,1,k) if(q[i].op!=2) qq[++p]=q[i];
	k=p;
	ffor(i,1,k) q[i]=qq[i];
	ffor(i,1,k) q[i].y+=q[i].x,lsh[++tot]=q[i].y;
	sort(lsh+1,lsh+tot+1),tot=unique(lsh+1,lsh+tot+1)-lsh-1;
	ffor(i,1,k) q[i].yy=lower_bound(lsh+1,lsh+tot+1,q[i].y)-lsh;
	sort(q+1,q+k+1,[](INFO A,INFO B) {return A.id<B.id;});
	Cdq(1,k);
	ffor(i,1,n) if(ok[i]) cout<<((ans[i]>>1)%(1<<30))<<'\n';
	return 0;
}
```
