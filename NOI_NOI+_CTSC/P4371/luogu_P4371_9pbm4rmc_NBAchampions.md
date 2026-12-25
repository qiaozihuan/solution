这个题目感觉需要读题吧，实际上就是求一条线段上的点以极坐标系表示之后的一个函数的最大值。

然后由于题目数据范围 $t<=1000$，并且只需要保留 $4$ 位小数，没有必要去使用一些推导，直接枚举所有的 $10000$ 等分点求最大值即可。

这里给出坐标系的转化方式：

极坐标系点 $(r,\alpha)$ 转化为平面直角坐标系 $(x,y)$：

$$
x=r\times \cos \alpha \\
y=t\times \sin \alpha
$$

平面直角坐标系 $(x,y)$ 转化为极坐标系 $(r,\alpha)$：

$$
r=\sqrt{x^2+y^2} \\

\alpha=\text{atan2}(x,y)
$$

这里需要注意的是 $\text{atan2}$ 函数给出的返回值范围是 $[-\pi,\pi]$，因此需要注意负数的情况。

代码：

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
#define rep(i,l,r) for(int i=(l);i<=(r);i++)
#define per(i,r,l) for(int i=(r);i>=(l);i--)
const double pi=acos(-1);
int t,a,r,aa,rr;
double x,y,xx,yy,ans;
void calc(double a,double r,double &R,double &G,double &B){
    a=a/pi*180.0;
    if(a<0)a+=360.0;
    if(a>=360.0)a-=360.0;
    int h=a/60.0;
    double f=a/60.0-h;
    double p=1-r/100.0;
    double q=1-f*(r/100.0);
    double t=1-(1-f)*(r/100.0);
    if(h==0){R=1;G=t;B=p;return;}
    if(h==1){R=q;G=1;B=p;return;}
    if(h==2){R=p;G=1;B=t;return;}
    if(h==3){R=p;G=q;B=1;return;}
    if(h==4){R=t;G=p;B=1;return;}
    if(h==5){R=1;G=p;B=q;return;}
}
void solve(){
    ans=-1e18;
    cin>>a>>r>>aa>>rr;
    x=r*cos((double)a/180.0*pi);
    y=r*sin((double)a/180.0*pi);
    xx=rr*cos((double)aa/180.0*pi);
    yy=rr*sin((double)aa/180.0*pi);
    rep(i,0,10000){
        double px=x+((double)i/10000.0)*(xx-x),py=y+((double)i/10000.0)*(yy-y);
        double pa=atan2(py,px),pr=sqrt(px*px+py*py),r,g,b;
        calc(pa,pr,r,g,b);
        ans=max(ans,r*0.30+g*0.59+b*0.11);
    }
    printf("%.4lf\n",ans);
}
signed main(){
    cin>>t;while(t--)solve();
}
```

题外话：从很早之前我就想做一个元首题，但是当时太菜了不会做，这也算是圆梦了。
