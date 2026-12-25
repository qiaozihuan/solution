本题解主要对求矩形的点做了优化，更好理解一点,也更直接。

前置知识：点到直线的投影，凸包，旋转卡壳。

求解旋转卡壳，这里不再赘述，其他题解有详细解释，这里图片展示了利用投影求矩形四点。

![](https://cdn.luogu.com.cn/upload/image_hosting/4kvu4vp8.png)

具体代码（有详细注释）：

```cpp
#include <bits/stdc++.h>
using namespace std;
const double eps=1e-10;
const int M=1e5+10;
int sgn(double a){ //误差 
	if(fabs(a)<eps) return 0;
	return a>0?1:-1;
}

struct point{//点的定义 ，点和向量未做区分 
	double x,y;
	point(){}
	point(double x,double y):x(x),y(y){}
	point operator+(point b){ return point(x+b.x,y+b.y);}
	point operator-(point b){ return point(x-b.x,y-b.y);}
	point operator*(double k){ return point(x*k,y*k);}
	point operator/(double k){ return point(x/k,y/k);}
	bool operator==(point b){return sgn(x-b.x)==0&&sgn(y-b.y)==0;}
    double operator*(const point &t)const {return x*t.y-y*t.x;} //叉积 
    double operator^(const point &t)const {return x*t.x+y*t.y;} //点积  
	bool operator<(point b){
		return sgn(x-b.x)<0||sgn(x-b.x)==0&&sgn(y-b.y)<0;
	}
};
 
double len2(point a){return (a^a);}//向量长度平方 
 
struct line{//直线的定义 ，直线和线段未做区分 
	point p1,p2;//p1->p2
	line(){}
	line(point p1,point p2):p1(p1),p2(p2){}//两点表示,或者可以变化为点向式 

};

point point_line_proj(point p,line v){//点往直线作垂线的交点 
	double k=(v.p2-v.p1)^(p-v.p1)/len2(v.p2-v.p1);
	return v.p1+(v.p2-v.p1)*k;
}


int convex_hull(point *p,int n,point *ch){//凸包 (逆时针)
	n=unique(p,p+n)-p;
	sort(p,p+n);
	int v=0;
	for(int i=0;i<n;i++){
		while(v>1&&sgn((ch[v-1]-ch[v-2])*(p[i]-ch[v-2]))<=0) v--;
		ch[v++]=p[i];
	}
	int j=v;
	for(int i=n-1;i>=0;i--){
		while(v>j&&sgn((ch[v-1]-ch[v-2])*(p[i]-ch[v-2]))<=0) v--;
		ch[v++]=p[i];
	}
	if(n>1) v--;
	return v;
}


double ans=-1;
point a,la,ra;
line d;
void get_minest(point *ch,int t){
	int j=2,l=1,r=1;
	double t1,t2,t3;
	for(int i=0;i<t;i++){//i,i+1为矩形底 ,设长度为d 
		while(fabs((ch[(i+1)%t]-ch[i])*(ch[j]-ch[i]))<fabs((ch[(i+1)%t]-ch[i])*(ch[(j+1)%t]-ch[i]))) j=(j+1)%t;//矩形上端 
		while(sgn(((ch[i+1]-ch[i])^(ch[r+1]-ch[i]))-((ch[i+1]-ch[i])^(ch[r]-ch[i])))>0) r=(r+1)%t;//矩形右端(相对于矩形底) 
		l=max(l,j);// l必须比j大 ，既在逆时针方向上的下一个点 
		while(sgn(((ch[i+1]-ch[i])^(ch[l+1]-ch[i]))-((ch[i+1]-ch[i])^(ch[l]-ch[i])))<0) l=(l+1)%t;//矩形左端 
		
		t1=fabs((ch[i]-ch[i+1])*(ch[j]-ch[i+1]));//h*d 
		t2=fabs((ch[i+1]-ch[i])^(ch[r]-ch[i]))+fabs((ch[i+1]-ch[i])^(ch[l]-ch[i]));//l1*d+l2*d 
		t3=len2(ch[i+1]-ch[i]);//d*d 
		
		double ins=t1*t2/t3;//s= (l1+l2)*h 
		if(ans<0||ans>ins){
			ans=ins;
			d=line(ch[i],ch[i+1]);
			a=ch[j];
			la=ch[l];
			ra=ch[r];
		} 
	}
}
double f(double a){
	if(fabs(a)<eps) return 0;
	return a;
}
void output(){
	cout<<fixed<<setprecision(6)<<ans<<'\n';
	point pt[5];//方向保持l->r即可保证逆时针,因为此代码求的凸包方向就是逆时针 
	pt[0]=point_line_proj(la,d);//左下(相对于直线d) 
	pt[1]=point_line_proj(ra,d);//右下	
	line de=line(a,a+d.p1-d.p2);//上端点所过直线,且和底边平行 
	pt[2]=point_line_proj(ra,de);//右上	
	pt[3]=point_line_proj(la,de);//左上 
	
	for(int i=0;i<4;i++){
		cout<<fixed<<setprecision(6)<<f(pt[i].x)<<' '<<fixed<<setprecision(6)<<f(pt[i].y)<<'\n';
	}
}
void solve(){
	
	int n;
	point a[50005],ch[50005];
	cin>>n;
	for(int i=0;i<n;i++) cin>>a[i].x>>a[i].y;
	int v=convex_hull(a,n,ch);	
	get_minest(ch,v);
	output();	
	
}
int main(){
	ios::sync_with_stdio(false);
	cin.tie(0);
	int ins=1;
	//cin>>ins;
	while(ins--) solve();
	return 0;
}
```
