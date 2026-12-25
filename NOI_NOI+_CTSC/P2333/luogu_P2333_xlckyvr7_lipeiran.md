# 题解：P2333 [SCOI2006] 一孔之见

## 思路

不难发现圆和凸多边形的面积交随着圆的半径增大而增大，于是我们可以二分圆的半径。

现在我们的问题是如何求凸多边形和圆的面积交。

![](https://cdn.luogu.com.cn/upload/image_hosting/dks192df.png?x-oss-process=image/resize,m_lfit,h_170,w_225)

观察图像，我们可以把这块不规则图形分割为几个部分。

![](https://cdn.luogu.com.cn/upload/image_hosting/c37tlksf.png?x-oss-process=image/resize,m_lfit,h_170,w_225)

其中每个部分均为一个用一个顶点是圆心的三角形和圆的面积交。只需求得这些图形的面积即可

### case 1

如果三角形的两个顶点均在圆外，那么面积为一个扇形面积。其中 $S = \frac{r \times r \times \theta}{2}$，$\theta$ 可以由点积求得，具体地，$\cos(\theta) = \frac{\vec{a} \cdot \vec{b}}{|\vec{a}| \times |\vec{b}|}$。

![](https://cdn.luogu.com.cn/upload/image_hosting/llfau59k.png?x-oss-process=image/resize,m_lfit,h_170,w_225)

### case 2

如果三角形的两个顶点均在圆内，那么面积为三角形面积 $S = \frac{|\vec{OA} \times \vec{OB}|}{2}$。

![](https://cdn.luogu.com.cn/upload/image_hosting/2oszlh9p.png?x-oss-process=image/resize,m_lfit,h_170,w_225)

### case 3

如果三角形一个顶点在圆内，一个顶点在圆外，面积为一个扇形和三角形的面积加和。

直线与圆心的交点可以先过圆心作垂线，再由勾股定理求。

![](https://cdn.luogu.com.cn/upload/image_hosting/tyvx8qol.png?x-oss-process=image/resize,m_lfit,h_170,w_225)

### case 4

如果线段为割线，面积为两个扇形面积和一个三角形面积的加和。

![](https://cdn.luogu.com.cn/upload/image_hosting/jsdoc3lw.png?x-oss-process=image/resize,m_lfit,h_170,w_225)

## 代码

在写代码的时候要注意顺序，向量别写反了。

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=70;
const double eps=1e-6,pi=acos(-1);
int n;
struct point{
	double x,y;
	point operator+(const point &b)const{return {x+b.x,y+b.y};}
	point operator-(const point &b)const{return {x-b.x,y-b.y};}
	double operator*(const point &b)const{return x*b.y-y*b.x;}
	double operator^(const point &b)const{return x*b.x+y*b.y;}
	point operator*(const double b)const{return {x*b,y*b};}
	point operator/(const double b)const{return {x/b,y/b};}
}p[N],o;
double s,l,r,mid,now;
double cross(point a,point b,point c){return (b-a)*(c-a);}//计算向量叉积
double dis(point a,point b){return sqrt((a.x-b.x)*(a.x-b.x)+(a.y-b.y)*(a.y-b.y));}//计算向量点积
double len(point a){return sqrt(a.x*a.x+a.y*a.y);}//计算向量模长
point norm(point a){return a/len(a);}//计算单位向量
point getnode(point a,point u,point b,point v){//点向式算直线交点
	double t=(a-b)*v/(v*u);
	return a+u*t;
}
point rotate(point a,double b){//旋转某个向量
	return {a.x*cos(b)-a.y*sin(b),a.y*cos(b)+a.x*sin(b)};
}
double sector(point a,point b,point o,double r){//计算扇形面积
	double angle=acos(((a-o)^(b-o))/dis(a,o)/dis(b,o));
	if((a-o)*(b-o)<0)angle=-angle;
	return r*r*angle/2;
}
bool onseg(point p,point a,point b){//判断一个点是否在线段上
	return fabs((a-p)*(b-p))<=eps&&((a-p)^(b-p))<0;
}
double triangle(point o,point a,point b){//计算三角形面积
	return (a-o)*(b-o)/2;
}
double get(point a,point b,point o,double r,point &pa,point &pb){//求直线和圆的交点与到圆心的距离
	point e=getnode(a,b-a,o,rotate(b-a,pi/2));
	double d=dis(o,e);
	if(!onseg(e,a,b))d=min(dis(o,a),dis(o,b));
	if(d>=r)return d;
	double l=sqrt(r*r-dis(o,e)*dis(o,e));
	pa=e+norm(a-b)*l;
	pb=e+norm(b-a)*l;
	return d;
}
double getarea(point a,point b,point o,double r){//求三角形与圆的面积交
	if(fabs((a-o)*(b-o))<eps)return 0;
	double disa=dis(o,a),disb=dis(o,b);
	if(disa<=r&&disb<=r)return triangle(o,a,b);
	point pa,pb;
	double d=get(a,b,o,r,pa,pb);
	if(d>=r)return sector(a,b,o,r);
	if(disa<=r)return sector(pb,b,o,r)+triangle(o,a,pb);
	if(disb<=r)return sector(a,pa,o,r)+triangle(o,pa,b);
	return sector(a,pa,o,r)+triangle(o,pa,pb)+sector(pb,b,o,r);
}
int main(){
	scanf("%d %lf",&n,&s);o=(point){0,0};
	for(int i=1;i<=n;i++){
		scanf("%lf %lf",&p[i].x,&p[i].y);
		r=max(r,dis(o,p[i]));
	}
	p[0]=p[n];
	for(int i=1;i<=100;i++){
		mid=(l+r)/2;now=0;
		for(int j=0;j<n;j++)now+=getarea(p[j],p[j+1],o,mid);
		now=fabs(now);
		if(now<s)l=mid;else r=mid;
	}
	printf("%.2lf",r);
}
```
