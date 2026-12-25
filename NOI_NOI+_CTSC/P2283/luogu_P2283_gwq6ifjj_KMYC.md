半平面交模板题。

Q：什么是半平面？

A：一条直线和直线的一侧。半平面是一个点集，因此是一条直线和直线的一侧构成的点集。当包含直线时，称为闭半平面；当不包含直线时，称为开半平面。解析式一般为 $Ax+By+C\ge 0$。在计算几何中用向量表示，整个题统一以向量的左侧或右侧为半平面。

Q：什么是半平面交。

A：半平面交是指多个半平面的交集。它可以理解为向量集中每一个向量的右侧的交。因为半平面是点集，所以点集的交集仍然是点集。在平面直角坐标系围成一个区域。这就很像普通的线性规划问题了，得到的半平面交就是线性规划中的可行域。一般情况下半平面交是有限的，经常考察面积等问题的解决。

题目按顺时针读入：每两个点之间可以确定一条直线，就会产生半平面，很多条直线所产生的半平面的交集的面积就是所要求的阴影面积。

例子：

阴影所示就是半平面交。

第一条直线：![](https://cdn.luogu.com.cn/upload/image_hosting/nsilrtl9.png)

第二条直线：![](https://cdn.luogu.com.cn/upload/image_hosting/fnba9xh7.png)

第三条直线：![](https://cdn.luogu.com.cn/upload/image_hosting/sw635hns.png)

所以我们就可以按照这个思路写了。

C 语言有一个库函数叫做 `atan2(double y,double x)`，可以返回 $\theta \in(-\pi,\pi],\theta=\arctan \frac{y}{x}$。

直接以向量为自变量，调用这个函数，以返回值为关键字排序，得到新的边（向量）集。

排序时，如果遇到共线向量（且方向相同），则取靠近可行域的一个。比如两个向量的极角相同，而我们要的是向量的左侧半平面，那么我们只需要保留左侧的向量。判断方法是取其中一个向量的起点或终点与另一个比较，检查是在左边还是在右边。

维护单调队列，因为半平面交是一个凸多边形，所以需要维护一个凸壳。因为后来加入的只可能会影响最开始加入的或最后加入的边（此时凸壳连通），只需要删除队首和队尾的元素，所以需要用单调队列。

我们遍历排好序了的向量，并维护另一个交点数组。当单队中元素超过 2 个时，他们之间就会产生交点。

对于当前向量，如果上一个交点在这条向量表示的半平面交的 异侧，那么上一条边就没有意义了。

因为半平面交是一个凸多边形，所以需要维护一个凸壳。因为后来加入的只可能会影响最开始加入的或最后加入的边（此时凸壳连通），只需要删除队首和队尾的元素，所以需要用单调队列。

我们遍历排好序了的向量，并维护另一个交点数组。当单队中元素超过 2 个时，他们之间就会产生交点。

对于当前向量，如果上一个交点在这条向量表示的半平面交的异侧，那么上一条边就没有意义了。

ACcode

```c++
#include<bits/stdc++.h>
using namespace std;

const int N=1e5+10;
const double eps=1e-13;
int L,R;

struct node{
	double x,y;
	inline node operator +(const node &b)const{
		return (node){x+b.x,y+b.y};
	}
	inline node operator -(const node &b)const{
		return (node){x-b.x,y-b.y};
	}
}stain[N],Cross[N];
inline node operator *(node a,double k){
	return (node){a.x*k,a.y*k};
}
inline node operator /(node a,double k){
	return (node){a.x/k,a.y/k};
}
inline double cross(node x,node y){
	return x.x*y.y-x.y*y.x;
}
inline double dot(node x,node y){
	return x.x*y.x+x.y*y.y;
}

struct nodei{
	node pos,vec;
	double angle;
	inline void add(node a,node b){
		pos=a;vec=b;
		angle=atan2(b.y,b.x);
	}
	bool operator <(const nodei &b){
		return  angle<b.angle;
	}
}a[N],q[N];
inline int judge(nodei x,node y){
	return cross(x.vec,y-x.pos)<=-eps;
}
inline node findCross(nodei x,nodei y){
	node z=x.pos-y.pos;
	double t=cross(y.vec,z)/cross(x.vec,y.vec);
	return x.pos+x.vec*t;
}
inline double calcArea(int n,node *a){
	double fin=0.0;
	for(int i=1;i<n;i++) fin+=cross(a[i],a[i+1]);
	fin+=cross(a[n],a[1]);
	fin/=2.0;
	return fin;
}
inline int halfPlane(int n){
	sort(a+1,a+n+1);
	L=R=0;
	q[0]=a[1];
	for(int i=2;i<=n;i++){
		while(L<R&&judge(a[i],Cross[R]))--R;
		while(L<R&&judge(a[i],Cross[L+1]))++L;
		q[++R]=a[i];
		if(fabs(cross(q[R].vec,q[R-1].vec))<=eps){
			if(judge(q[R],q[R-1].pos)&&dot(q[R].vec,q[R-1].vec)<=-eps)return 0;
			--R;
			if(!judge(q[R],a[i].pos)) q[R]=a[i];
		}
		if(L<R)Cross[R]=findCross(q[R],q[R-1]);
	}
	while(L<R&&judge(q[L],Cross[R]))--R;
	if(R-L<=1)return 0;
	Cross[L]=findCross(q[L],q[R]);
	return 1;
}
int main(){
	int t,top=0;
	int n;cin>>n;
	for(int i=n;i>=1;i--) cin>>stain[i].x>>stain[i].y;
	for(int i=1;i<n;i++) a[++top].add(stain[i],stain[i%n+1]-stain[i]);
	a[++top].add(stain[n],stain[1]-stain[n]);
	double maxn=0.0;
	if(halfPlane(top)) maxn=max(maxn,calcArea(R-L+1,Cross+L-1));
	top=0;
	for(int i=1;i<=n/2;i++) swap(stain[i],stain[n-i+1]);
	for(int i=1;i<n;i++) a[++top].add(stain[i],stain[i+1]-stain[i]);
	a[++top].add(stain[n],stain[1]-stain[n]);
	if(halfPlane(top)) maxn=max(maxn,calcArea(R-L+1,Cross+L-1));
	printf("%.2lf",maxn);
	return 0;
}
```
