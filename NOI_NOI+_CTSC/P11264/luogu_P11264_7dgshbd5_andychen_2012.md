Hint 1：警察抓到小偷时跑了相同的距离。

Hint 2：如果小偷无法逃脱，他的活动范围必然被局限在了一个多边形中。



---



根据 Hint 1，我们由初中数学知识可以得到小偷与警察相遇的位置必然在他们连线的中垂线上。

我们将这些中垂线画出来，可以发现，小偷的活动范围即为这些中垂线的包含原点的半平面交。

因此我们只需要求出这个半平面交即可。如果半平面交无法构成一个多边形，那么小偷就能逃跑；否则，小偷跑的最远处即为这个半平面交离原点最远的顶点。

时间复杂度 $O(n\log n)$。

半平面交的板子见这道题：[P4196 [CQOI2006] 凸多边形 /【模板】半平面交](https://www.luogu.com.cn/problem/P4196)。


```cpp
#include<cstdio>
#include<vector>
#include<set>
#include<algorithm>
#include<cmath>
using namespace std;
typedef long long ll;
inline ll read(){
	ll x=0;
	int f=0,ch=0;
	while(ch<48||ch>57) f=(ch=='-'),ch=getchar();
	while(ch>47&&ch<58) x=(x<<3)+(x<<1)+(ch&15),ch=getchar();
	return f?-x:x;
}
inline void write(ll x,char end='\n'){
	if(x==0){
		putchar('0');
		putchar(end);
		return;
	}
	if(x<0) putchar('-'),x=-x;
	int ch[40]={0},cnt=0;
	while(x){
		ch[cnt++]=(int)(x%10);
		x/=10;
	}
	while(cnt--) putchar(ch[cnt]+48);
	putchar(end);
}
#define mp make_pair
const int N=1e5+5;
const double eps=1e-9;
const double inf=1e18;
int n;
struct vec{
	double x,y;
	friend vec operator +(vec a,vec b){return {a.x+b.x,a.y+b.y};}
	friend vec operator -(vec a,vec b){return {a.x-b.x,a.y-b.y};}
	friend double operator *(vec a,vec b){return a.x*b.x+(a.y*b.y);}
	friend vec operator *(double a,vec b){return {a*b.x,a*b.y};}
};
inline double cross(vec a,vec b){return a.x*b.y-a.y*b.x;}
inline double len(vec a){return sqrt(a.x*a.x+a.y*a.y);}
struct line{
	vec p,way;
	double ang;
}a[N];
inline line makeLine(vec a,vec b){line x={a,b,atan2(b.y,b.x)};return x;}
inline bool onRight(line a,vec b){return cross(a.way,b-a.p)<=-eps;}
inline bool cmp(line a,line b){return a.ang<b.ang;}
inline vec inter(line a,line b){double x=cross(b.way,a.p-b.p)/cross(a.way,b.way);return a.p+x*a.way;}
vec p[N];
line q[N];
int hd,tl;
inline bool halfPlane(){
	a[++n]=makeLine({inf,0},{0,1});
	a[++n]=makeLine({-inf,0},{0,-1});
	a[++n]=makeLine({0,inf},{-1,0});
	a[++n]=makeLine({0,-inf},{1,0});
	sort(a+1,a+n+1,cmp);
	hd=tl=0;
	q[0]=a[1];
	for(int i=2;i<=n;++i){
		while(hd<tl&&onRight(a[i],p[tl])) --tl;
		while(hd<tl&&onRight(a[i],p[hd+1])) ++hd;
		q[++tl]=a[i];
		if(abs(cross(q[tl].way,q[tl-1].way))<=eps){
			if(onRight(q[tl],q[tl-1].p)&&q[tl].way*q[tl-1].way<=eps) return 0;
			--tl;
			if(!onRight(q[tl],a[i].p)) q[tl]=a[i];
		}
		if(hd<tl) p[tl]=inter(q[tl],q[tl-1]);
	}
	while(hd<tl&&onRight(q[hd],p[tl])) --tl;
	if(tl-hd<=1) return 0;
	p[hd]=inter(q[hd],q[tl]);
	for(int i=hd;i<=tl;++i) if(p[i].x>=inf-eps||p[i].x<=-inf+eps||p[i].y>=inf-eps||p[i].y<=-inf+eps) return 0;
	return 1;
}
int main(){
	n=read();
	for(int i=1;i<=n;++i){
		int nx=read(),ny=read();
		double x=nx,y=ny;
		double tx=y,ty=-x;
		x/=2,y/=2;
		if(onRight(makeLine({x,y},{tx,ty}),{0,0})) tx=-tx,ty=-ty;
		a[i]=makeLine({x,y},{tx,ty});
	}
	if(!halfPlane()) puts("-1");
	else{
		double mx=0;
		for(int i=hd;i<=tl;++i) mx=max(mx,len(p[i]));
		printf("%.9lf\n",mx);
	}
	return 0;
}
```
