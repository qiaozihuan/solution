## 题意

给 $n(1\le n\le 100)$ 个三角形，求其面积并。

## 解法一：自适应辛普森法

因为是求面积，很容易与积分建立关系，于是我们可以转换为积分问题解决。

令 $f(a)$ 表示直线 $x=a$ 与这些圆的交的长度，如图:

![pkuLQyt.png](https://s21.ax1x.com/2024/05/19/pkuLQyt.png)

则答案变为 $\int_{-\infin}^\infin f(x)dx$，因为三角形坐标范围在 $[-10^6,10^6]$，所以只需要计算 $\int_{-10^6}^{10^6} f(x)dx$。

用自适应辛普森法计算，当然如果直接计算容易被卡，比如你一开始选的五个点刚好是什么三角形都没有的，导致答案为 $0$，而其他位置却有很多三角形，这很明显是不对的。

具体地，我们可以记录下每个三角形的横坐标并将其排序，在相邻的横坐标之间做一次辛普森法，最后再加起来就好了。

当然这样还是会被卡，需要三个操作：

1. 对坐标进行随机扰动。

2. 强制辛普森法递归次数，一般为 $5$ 次。

代码：

```cpp
#include<bits/stdc++.h>
using namespace std;
const int NN=1e3+5;
const double eps=1e-8;
int n;
typedef pair<double,double> pa;
struct V{
    double x,y;
    void read(){cin>>x>>y;x+=(rand()&1?1:-1)*eps,y+=(rand()&1?1:-1)*eps;}
    V operator+(V b){return {x+b.x,y+b.y};}
    V operator-(V b){return {x-b.x,y-b.y};}
    double operator*(V b){return x*b.x+y*b.y;}
    double operator^(V b){return x*b.y-y*b.x;}
    V operator*(double c){return {x*c,y*c};}
};
struct Line{
    V p,v;
    Line(){return;}
    Line(V a,V b){p=a,v=b-a;}
};
double na=numeric_limits<double>::signaling_NaN();//以nan标记不合法 
V Sect(Line l1,Line l2){//l1为直线,l2为线段 
    V tmp=l1.v*(((l2.p-l1.p)^(l2.v))/(l1.v^l2.v))+l1.p;
    if((tmp-l2.p)*(tmp-(l2.p+l2.v))<=0)return tmp;
    else return {na,na};
}
struct Triangle{
    V p[3];
    void read(){p[0].read(),p[1].read(),p[2].read();}
}tri[NN];
vector<pa> q;
pa Solve(Triangle x,double y){
    int cnt=0;double tt[2]={na,na};
    for(int i=0;i<3;i++){
        V tmp=Sect(Line({y,0},{y,1}),Line(x.p[i],x.p[(i+1)%3]));
        if(isnan(tmp.y))continue;
        tt[cnt++]=tmp.y;
    }
    return {tt[0],tt[1]};
}
double f(double x){
    q.clear();
    for(int i=1;i<=n;i++){
        pa tmp=Solve(tri[i],x);
        if(isnan(tmp.first)||isnan(tmp.second))continue;
        q.push_back({min(tmp.first,tmp.second),max(tmp.first,tmp.second)});
    }
    sort(q.begin(),q.end());
    double st=-1e6,ed=-1e6,ans=0;
    for(pa mb:q){
        if(mb.first<=ed)ed=max(ed,mb.second);
        else ans+=ed-st,st=mb.first,ed=mb.second;
    }
    return ans+ed-st;
}
double simpson(double l,double r){
    double mid=(l+r)/2;
    return (r-l)*(f(r)+4*f(mid)+f(l))/6;
}
double Asr(double l,double r,double s,int step){
    double mid=(l+r)/2;
    double L=simpson(l,mid),R=simpson(mid,r);
    if(step<=0&&fabs(s-L-R)<eps)return s;
    return Asr(l,mid,L,step-1)+Asr(mid,r,R,step-1);
}
double pos[NN];
int tot;
int main(){
    cin>>n;
    for(int i=1;i<=n;i++){
        tri[i].read();
        for(int j=0;j<3;j++)pos[++tot]=tri[i].p[j].x;
    }
    double ans=0;
    sort(pos+1,pos+1+tot);
    tot=unique(pos+1,pos+1+tot)-pos-1;
    for(int i=2;i<=tot;i++){
        ans+=Asr(pos[i-1],pos[i],simpson(pos[i-1],pos[i]),4);
    }
    printf("%.2f",round(ans*1000)/1000);
    return 0;
}
```

## 解法二：扫描线

扫描线也是求面积并的基本手段，本质是将不规则图形转化为规则图形。

具体地，我们对三角形的每个顶点与交点画一条竖线，如图：

![pkuO2E8.png](https://s21.ax1x.com/2024/05/19/pkuO2E8.png)

我们发现两个相邻的竖线之间都是由一个或多个梯形组成的，于是我们可以对每两个相邻的竖线之间用梯形面积公示求解，求上下底的方式同上一种解法。

但这样还有些问题，当有三角形的边与 y 轴平行的时候，如图：

![pkuOzvR.png](https://s21.ax1x.com/2024/05/19/pkuOzvR.png)

对于其中一块，本应是这样的：

![pkuX9Dx.png](https://s21.ax1x.com/2024/05/19/pkuX9Dx.png)

现在变成了这样：

![pkuXk5D.png](https://s21.ax1x.com/2024/05/19/pkuXk5D.png)

这显然是错误的，解决方法就是将图形随机旋转一个角度。

代码：

```cpp
#include<bits/stdc++.h>
using namespace std;
const int NN=1e3+5;
const double eps=1e-8;
int n;
typedef pair<double,double> pa;
struct V{
    double x,y;
    void read(){cin>>x>>y;x+=(rand()&1?1:-1)*eps,y+=(rand()&1?1:-1)*eps;}
    V operator+(V b){return {x+b.x,y+b.y};}
    V operator-(V b){return {x-b.x,y-b.y};}
    double operator*(V b){return x*b.x+y*b.y;}
    double operator^(V b){return x*b.y-y*b.x;}
    V operator*(double c){return {x*c,y*c};}
};
struct Line{
    V p,v;
    Line(){return;}
    Line(V a,V b){p=a,v=b-a;}
};
double na=numeric_limits<double>::signaling_NaN();//以nan标记不合法 
V Sect(Line l1,Line l2){//l1为直线,l2为线段 
    V tmp=l1.v*(((l2.p-l1.p)^(l2.v))/(l1.v^l2.v))+l1.p;
    if((tmp-l2.p)*(tmp-(l2.p+l2.v))<=0)return tmp;
    else return {na,na};
}
struct Triangle{
    V p[3];
    void read(){p[0].read(),p[1].read(),p[2].read();}
}tri[NN];
vector<pa> q;
pa Solve(Triangle x,double y){
    int cnt=0;double tt[2]={na,na};
    for(int i=0;i<3;i++){
        V tmp=Sect(Line({y,0},{y,1}),Line(x.p[i],x.p[(i+1)%3]));
        if(isnan(tmp.y))continue;
        tt[cnt++]=tmp.y;
    }
    return {tt[0],tt[1]};
}
double f(double x){
    q.clear();
    for(int i=1;i<=n;i++){
        pa tmp=Solve(tri[i],x);
        if(isnan(tmp.first)||isnan(tmp.second))continue;
        q.push_back({min(tmp.first,tmp.second),max(tmp.first,tmp.second)});
    }
    sort(q.begin(),q.end());
    double st=-1e6,ed=-1e6,ans=0;
    for(pa mb:q){
        if(mb.first<=ed)ed=max(ed,mb.second);
        else ans+=ed-st,st=mb.first,ed=mb.second;
    }
    return ans+ed-st;
}
double simpson(double l,double r){
    double mid=(l+r)/2;
    return (r-l)*(f(r)+4*f(mid)+f(l))/6;
}
double Asr(double l,double r,double s,int step){
    double mid=(l+r)/2;
    double L=simpson(l,mid),R=simpson(mid,r);
    if(step<=0&&fabs(s-L-R)<eps)return s;
    return Asr(l,mid,L,step-1)+Asr(mid,r,R,step-1);
}
double pos[NN];
int tot;
int main(){
    cin>>n;
    for(int i=1;i<=n;i++){
        tri[i].read();
        for(int j=0;j<3;j++)pos[++tot]=tri[i].p[j].x;
    }
    double ans=0;
    sort(pos+1,pos+1+tot);
    tot=unique(pos+1,pos+1+tot)-pos-1;
    for(int i=2;i<=tot;i++){
        ans+=Asr(pos[i-1],pos[i],simpson(pos[i-1],pos[i]),4);
    }
    printf("%.2f",round(ans*1000)/1000);
    return 0;
}
```

## 关于输出

可以看到，我使用了 `printf("%.2f",round(ans*1000)/1000)` 这样的输出方式，从而一定程度上避免精度问题。

比如样例：

```
2
0.0 0.0 20.0 28.0 10.0 35.0
-50.0 0.0 -70.8 -33.5 -30.5 -10.5
```

此数据理论计算值为 $645.825$ ，保留 $2$ 位小数应为 $645.83$，但是由于 `double` 的精度问题，计算机中实际存储的值可能为 $645.824999999999999$，到这四舍五入时变为 $645.82$。

然而使用这种输出方式可以将其先变为精确的 $645.825$，从而正确的四舍五入。
