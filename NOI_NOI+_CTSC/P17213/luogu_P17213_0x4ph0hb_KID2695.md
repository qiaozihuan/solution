一句话题意：求半空间交集里的最大球的半径。

对于一个面 $Ax+By+Cz=D$，它的法向量是 $\vec{n}=(A,B,C)$。这个你可以通过高中知识，先在面上取三个点，然后算出法向量即可。

考虑一个半空间对于球心为 $(x_0,y_0,z_0)$ 的球的限制。发现只需要满足球心到面的距离不小于它的半径，可得式子：
$$
Ax_0+By_0+Cz_0\leq D-r|\vec{n}|
$$

由题意可得，坐标值非负，加入下面三个半空间作为限制：
1. $-x\leq0$
2. $-y\leq0$
3. $-z\leq0$

我们发现在球心固定的情况下，球的半径具有单调性。我们考虑二分半径后去判断是否存在合法圆心，也就是判断根据二分的半径修改后的半空间是否有交集，我们很容易能做到 $N^3$，这样还能二分 80 次左右。对于不受限制的情况就直接判断一个大半径是否可行就好了。

对于求三个半空间有没有交集，可以先假设一个点符合要求，每一次遇到不符合的限制就把点映射上去，然后往前找，遇到不符合的限制就让点去到两面交线上，然后往前找，遇到不符合的限制就让点去到三面交点上。

别忘了中途移点的时候要判断无交，最后要过一遍所有限制，来保证这个点是合法的。

```cpp
#include<iostream>
#include<cstdio>
#include<cstring>
#include<string>
#include<vector>
#include<algorithm>
#include<cmath>
#define ll long long
//#define int long long
#define FOR(i,a,b) for(int i=(a);i<=(b);++i)
#define RFOR(i,a,b) for(int i=(a);i>=(b);--i)
#define rop(i,a,b) for(int i=(a);i<(b);++i)
#define rep(i,a,b) for(int i=(a);i>(b);--i)
using namespace std;
int iread(){int x=0,y=1;char c=getchar();while(c<'0'||c>'9'){if(c=='-') y=-1;c=getchar();}while('0'<=c&&c<='9'){x=(x<<3)+(x<<1)+(c^'0');c=getchar();}return x*y;}
ll lread(){ll x=0,y=1;char c=getchar();while(c<'0'||c>'9'){if(c=='-') y=-1;c=getchar();}while('0'<=c&&c<='9'){x=(x<<3)+(x<<1)+(c^'0');c=getchar();}return x*y;}
const int N=120;
struct vet{
	double x,y,z;
	vet operator + (const vet &b){return {x+b.x,y+b.y,z+b.z};}
	vet operator - (const vet &b){return {x-b.x,y-b.y,z-b.z};}
	vet operator * (const double &b){return {x*b,y*b,z*b};}
	double operator * (const vet &b){return x*b.x+y*b.y+z*b.z;}
};
double bse(vet a){
	return sqrt(a.x*a.x+a.y*a.y+a.z*a.z);
}
struct lit{
	vet nv;
	double d;
}a[N];
lit b[N];
int n,tot;
const double eps=1e-8;
bool pan(double r){
	FOR(i,1,tot){
		b[i]=a[i];
		double bs=bse(b[i].nv);
		b[i].d-=r*bs;
	}
	vet p={0,0,0};
	FOR(i,1,tot){
		double dis=b[i].nv*p-b[i].d;
		if(dis<=eps) continue;
		double bs=b[i].nv*b[i].nv;
		p=p-b[i].nv*(dis/bs);
		rop(j,1,i){
			dis=b[j].nv*p-b[j].d;
			if(dis<=eps) continue;
			double nii=b[i].nv*b[i].nv,njj=b[j].nv*b[j].nv,nij=b[i].nv*b[j].nv;
			double fla=nii*njj-nij*nij;
			if(fabs(fla)<eps) return 0;
			double di=b[i].d-(b[i].nv*p),dj=b[j].d-(b[j].nv*p);
			double tt1=(di*njj-dj*nij)/fla,tt2=(dj*nii-di*nij)/fla;
			p=p+b[i].nv*tt1+b[j].nv*tt2;
			rop(k,1,j){
				dis=b[k].nv*p-b[k].d;
				if(dis<=eps) continue;
				double a1=b[i].nv.x,b1=b[i].nv.y,c1=b[i].nv.z,d1=b[i].d;
                double a2=b[j].nv.x,b2=b[j].nv.y,c2=b[j].nv.z,d2=b[j].d;
                double a3=b[k].nv.x,b3=b[k].nv.y,c3=b[k].nv.z,d3=b[k].d;
				fla=a1*(b2*c3-b3*c2)-b1*(a2*c3-a3*c2)+c1*(a2*b3-a3*b2);
                if(fabs(fla)<eps) return 0;
                double detx=d1*(b2*c3-b3*c2)-b1*(d2*c3-d3*c2)+c1*(d2*b3-d3*b2);
                double dety=a1*(d2*c3-d3*c2)-d1*(a2*c3-a3*c2)+c1*(a2*d3-a3*d2);
                double detz=a1*(b2*d3-b3*d2)-b1*(a2*d3-a3*d2)+d1*(a2*b3-a3*b2);
                p.x=detx/fla;
                p.y=dety/fla;
                p.z=detz/fla;
                rop(l,1,k){
                    if(b[l].nv*p-b[l].d>eps) return 0;
                }
			}
		}
	}
	FOR(i,1,tot){
		double dis=b[i].nv*p-b[i].d;
		if(dis<=eps) continue;
		return 0;
		
	}
	return 1;
} 
signed main(){int T=iread();while(T--){
	n=iread();
	tot=0;
	FOR(i,1,n){
		a[++tot]={{iread(),iread(),iread()},iread()};
	}
	a[++tot]={{-1,0,0},0}; 
	a[++tot]={{0,-1,0},0};
	a[++tot]={{0,0,-1},0};
	srand(2695);
	random_shuffle(a+1,a+tot+1);
	if(pan(1e5)){
		puts("Infinity");
		continue;
	}
	double l=0,r=1e5;
	FOR(hp,0,80){
		double mid=(l+r)/2.0;
		if(pan(mid)) l=mid;
		else r=mid;
	}
	printf("%.4lf\n",l);
}return 0;}
```
