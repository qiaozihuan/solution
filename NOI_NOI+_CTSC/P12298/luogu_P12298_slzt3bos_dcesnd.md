计算几何水题（？

在一个金字塔上要么经过一条棱，要么经过一个面，证明显然。

所以可以直接枚举两个金字塔上的面，然后判断要从这个面的顶部到那个面的顶部需要多长的距离。

这个距离需要分类讨论：

- 不经过一条棱
- 经过一条棱
- 经过两条棱

最后把所有合法的距离取 $\min$ 即可。

具体的判断还需要结合画图。

需要注意的是虽然金字塔不重合，但是展开的面可能重合，会导致一些情况需要判断。

```cpp
#include<bits/stdc++.h>
using namespace std;
const double eps=1e-9;
struct PT{
    double x,y;
    PT(double a=0,double b=0){
        x=a,y=b;
    }
    friend PT operator+(PT a,PT b){
        return PT(a.x+b.x,a.y+b.y);
    }
    friend PT operator-(PT a,PT b){
        return PT(a.x-b.x,a.y-b.y);
    }
    friend double operator*(PT a,PT b){
        return a.x*b.y-a.y*b.x;
    }
    PT up(double b){
        return PT(x*b,y*b);
    }
    double dis(){
        return sqrt(x*x+y*y);
    }
}p[4][2],t[2];
double h[2];
PT midp(PT A,PT B){
    return PT((A.x+B.x)/2,(A.y+B.y)/2);
}
void gap(int id){
    PT v=p[1][id]-p[0][id];
    PT w=v;
    swap(w.x,w.y);
    w.x=-w.x;
    p[2][id]=p[1][id]+w;
    swap(w.x,w.y);
    w.x=-w.x;
    p[3][id]=p[2][id]+w;
    t[id]=midp(p[0][id],p[2][id]);
}
bool cross(PT A,PT B,PT C,PT D){
    PT AB=B-A,AC=C-A,AD=D-A;
    PT CB=B-C,CD=D-C,CA=A-C;
    return (AC*AB)*(AD*AB)<eps&&(CB*CD)*(CA*CD)<eps;
}
double gdis(PT A,PT B,PT C){
    double S=fabs((B-A)*(C-A))/2;
    return S/(B-C).dis();
}
double calc(int id1,int id2){
    PT A1=p[id1][0],B1=p[id2][1];
    PT A2=p[(id1+1)%4][0],B2=p[(id2+1)%4][1];
    PT A3,B3;
    PT mid=midp(A1,A2);
    PT v=t[0]-mid;
    //cout<<v.x<<' '<<v.y<<endl;
    double d=v.dis(),rd=sqrt(d*d+h[0]*h[0]);
    v=v.up(rd/d);
    A3=mid+v;
    mid=midp(B1,B2),v=t[1]-mid;
    d=v.dis(),rd=sqrt(d*d+h[1]*h[1]);
    v=v.up(rd/d);
    B3=mid+v;
    //cout<<A1.x<<' '<<A1.y<<endl;
    //cout<<A2.x<<' '<<A2.y<<endl;
    //cout<<A3.x<<' '<<A3.y<<endl;
    //cout<<(A3-B3).dis()<<endl;
    if(cross(A3,B3,A1,A2)&&cross(A3,B3,B1,B2)&&gdis(A3,A1,A2)-gdis(A3,B1,B2)<eps){
        return (A3-B3).dis();
    }
    double res=1e9;
    if(cross(A1,B3,B1,B2))res=min(res,(A1-A3).dis()+(B3-A1).dis());
    //cout<<(A1-A3).dis()+(B3-A1).dis()<<' ';
    if(cross(A2,B3,B1,B2))res=min(res,(A2-A3).dis()+(B3-A2).dis());
    //cout<<(A2-A3).dis()+(B3-A2).dis()<<' ';
    if(cross(B1,A3,A1,A2))res=min(res,(B1-B3).dis()+(A3-B1).dis());
    //cout<<(B1-B3).dis()+(A3-B1).dis()<<' ';
    if(cross(B2,A3,A1,A2))res=min(res,(B2-B3).dis()+(A3-B2).dis());
    //cout<<(B2-B3).dis()+(A3-B2).dis()<<endl;
    if(!cross(A1,B1,A3,A2)&&!cross(A1,B1,B3,B2))
        res=min(res,(A1-A3).dis()+(B1-B3).dis()+(A1-B1).dis());
    if(!cross(A1,B2,A3,A2)&&!cross(A1,B2,B3,B1))
        res=min(res,(A1-A3).dis()+(B2-B3).dis()+(A1-B2).dis());
    if(!cross(A2,B1,A3,A1)&&!cross(A2,B1,B3,B2))
        res=min(res,(A2-A3).dis()+(B1-B3).dis()+(A2-B1).dis());
    if(!cross(A2,B2,A3,A1)&&!cross(A2,B2,B3,B1))
        res=min(res,(A2-A3).dis()+(B2-B3).dis()+(A2-B1).dis());
    return res;
}
int main(){
    for(int i=0;i<=1;i++)
        scanf("%lf%lf%lf%lf%lf",&p[0][i].x,&p[0][i].y,&p[1][i].x,&p[1][i].y,&h[i]);
    gap(0),gap(1);
    //for(int i=0;i<4;i++)
    //    cout<<p[i][1].x<<' '<<p[i][1].y<<endl;
    double ans=1e9;
    for(int i=0;i<4;i++)
        for(int j=0;j<4;j++)
            ans=min(ans,calc(i,j));
    printf("%.9lf",ans);
    return 0;
}
```
~~这题还没 CF2C 难，为什么CF2C是蓝这是紫a~~
