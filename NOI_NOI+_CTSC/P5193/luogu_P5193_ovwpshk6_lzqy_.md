可以做的无脑一点。

曼哈顿距离太丑了，先转成切比雪夫距离 $\max(x)+\max(y)$。

考虑模拟生成树的过程，枚举一个点，找到任意一个与它有连边的点，不断扩展下去。

与它有连边的点的范围是一个矩形，可以基本规约到二维数点上，KDT 一下就行了。

时间复杂度 $O(n\sqrt n)$。

```cpp
#include<bits/stdc++.h>
#define mp make_pair
#define il inline
using namespace std;
const int maxn=100010;
const int MAXN=maxn<<2;
struct node{
	int x,y;
}a[maxn];
bool cmpX(node a,node b){return a.x<b.x;}
bool cmpY(node a,node b){return a.y<b.y;}
bool vis[maxn];
int xl[MAXN],xr[MAXN],yl[MAXN],yr[MAXN],d[MAXN];
int n,m,C;
void pushup(int i){
	xl[i]=min(xl[i<<1],xl[i<<1|1]),xr[i]=max(xr[i<<1],xr[i<<1|1]);
	yl[i]=min(yl[i<<1],yl[i<<1|1]),yr[i]=max(yr[i<<1],yr[i<<1|1]);
	d[i]=d[i<<1]+d[i<<1|1];
}
void build(int i,int l,int r){
	if(l==r){
		xl[i]=xr[i]=a[l].x;
		yl[i]=yr[i]=a[l].y;
		d[i]=1;
		return ;
	}int mid=l+r>>1;
	double aveX=0,aveY=0;
	double varX=0,varY=0;
	for(int i=l;i<=r;i++)
		aveX+=a[i].x,aveY+=a[i].y;
	aveX/=r-l+1,aveY/=r-l+1;
	for(int i=l;i<=r;i++){
		varX+=(a[i].x-aveX)*(a[i].x-aveX);
		varY+=(a[i].y-aveY)*(a[i].y-aveY);
	}
	nth_element(a+l,a+mid,a+r+1,varX>varY?cmpX:cmpY);
	build(i<<1,l,mid),build(i<<1|1,mid+1,r);
	pushup(i);
}
int Que(int i,int l,int r,int xL,int yL,int xR,int yR){
	if(!d[i]) return 0;
	if(xl[i]>xR||xr[i]<xL) return 0;
	if(yl[i]>yR||yr[i]<yL) return 0;
	if(l==r) return d[i]=0,l;
	int mid=l+r>>1,x;
	if(xl[i]>=xL&&xr[i]<=xR)
		if(yl[i]>=yL&&yr[i]<=yR){
			if(d[i<<1]) x=Que(i<<1,l,mid,xL,yL,xR,yR);
			else x=Que(i<<1|1,mid+1,r,xL,yL,xR,yR);
			return pushup(i),x;
		}
	if(!(x=Que(i<<1,l,mid,xL,yL,xR,yR)))
		x=Que(i<<1|1,mid+1,r,xL,yL,xR,yR);
	return pushup(i),x;
} 
queue<int>q;
void calc(int id){
	int tot=1;
	q.push(id),vis[id]=1;
	Que(1,1,n,a[id].x,a[id].y,a[id].x,a[id].y);
	while(!q.empty()){
		int t=q.front(),x; q.pop();
		while(x=Que(1,1,n,a[t].x-C,a[t].y-C,a[t].x+C,a[t].y+C))
			vis[x]=1,q.push(x);
	}
}
int main(){
	scanf("%d%d",&n,&C);
	for(int i=1,x,y;i<=n;i++){
		scanf("%d%d",&x,&y);
		a[i].x=x+y,a[i].y=x-y;
	}
	build(1,1,n);
//	for(int i=1;i<=n;i++)
//		printf("(%d,%d)\n",a[i].x,a[i].y);
	int tot=0;
	for(int i=1;i<=n;i++){
		if(vis[i]) continue;
		calc(i),tot++;
	}
	printf("%d\n",tot);
	return 0;
}
```
