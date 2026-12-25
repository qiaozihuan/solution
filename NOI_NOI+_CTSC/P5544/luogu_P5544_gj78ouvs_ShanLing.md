实际上不需要退火，朴素的爬山就可以通过。

发现答案是在 $[0,10^3]$ 的整数，如果仅以答案做为估价函数，图像不平滑,很难确定精确位置。因此需要设计新的估价函数。

设爆炸半径为 $r$。敌人到炸弹距离为 $d$，可以看出，一般情况下对与 $d>r$ 的敌人，其的 $d$ 越小，在 $(x,y)$ 后进入范围的概率就越大。据此，我们可以设计一个反比例函数 $\frac{k}{d-r}$，并经过尝试发现在 $k=R$ 时新函数能较好地表现当前状态。  
需要注意是，需要限制这个函数的范围，否则当 $\lim_{d\rightarrow r^+}$ 时，这个函数会变得特别大，从而影响答案。  
又经过一些尝试，我们得出了完整的估价函数 $f(x,y)=cnt+\min(R,\frac{R}{d-r})$。

一组合适的参数如下：  
起始位置为随机的一个敌人，取 $T_{st}=R$，$T_{ed}=10^{-3}$，$\Delta T=0.95$，执行多次并卡时。  
取随机敌人为起始位置可以可以应付敌人位置偏远而 $R$ 较小的数据，而这组参数在最大的数据下也能跑超过 $300$ 次，随机到能使答案最大的起始位置的概率很大，正确性得以保证。

---
## code
```
#include <bits/stdc++.h>
using namespace std;
#define urd uniform_real_distribution

mt19937 rnd(chrono::system_clock::now().time_since_epoch().count());

int n,m,mxr,ans;
struct node
{
    int x,y,r;
}a[15],b[1005];

inline double gtds(double x,double y,double xx,double yy)
{
    return (x-xx)*(x-xx)+(y-yy)*(y-yy);
}

inline double _count(double x,double y)
{
    int num1=0;
    double num2=0,r=mxr;

    for(int i=1;i<=n;i++)
    {
        double dis=sqrt(gtds(a[i].x,a[i].y,x,y));
        r=min(r,max(dis-a[i].r,0.0));
    }

    for(int i=1;i<=m;i++)
    {
        double dis=sqrt(gtds(b[i].x,b[i].y,x,y));
        if(dis<=r)
            num1++;
        num2+=min(1.0,1/sqrt(dis-r));
    }

    ans=max(ans,num1);
    return num1+num2*mxr;
}

int check(int x)
{
    for(int i=1;i<=n;i++)
        if(gtds(a[i].x,a[i].y,b[x].x,b[x].y)<a[i].r*a[i].r)
            return 1;
    return 0;
}

void sa()
{
    int st=rnd()%m+1;
    //如果出发位置已经被建筑覆盖，则不能爬山
    if(check(st))
        return;
    double x=b[st].x,y=b[st].y;
    double ls=_count(x,y);

    for(double t=mxr;t>=1e-3;t*=0.95)
    {
        //每次朝一个随机的方向前进t
        double num=urd<>(0,4*asin(1))(rnd);
        double xx=x+t*sin(num);
        double yy=y+t*cos(num);

        double now=_count(xx,yy);

        if(now>ls)
        {
            x=xx;
            y=yy;
            ls=now;
        }
    }
}

int main( void )
{
    const clock_t st=clock();

    scanf("%d%d%d",&n,&m,&mxr);
    for(int i=1;i<=n;i++)
        scanf("%d%d%d",&a[i].x,&a[i].y,&a[i].r);
    for(int i=1;i<=m;i++)
        scanf("%d%d",&b[i].x,&b[i].y);

    //卡时
    while(1)
    {
        rnd=mt19937(rnd());
    	sa();

        const clock_t ed=clock();
        const int time_limit=950;
        if(double(ed-st)*1000/CLOCKS_PER_SEC>=time_limit)
            break;
    }
    
    printf("%d",ans);

    return 0;
}
```
