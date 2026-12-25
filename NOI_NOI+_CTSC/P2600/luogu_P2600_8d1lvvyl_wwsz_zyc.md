雪花飘飘，蒻蒟开始了猫冬。

你看到的题解是在被窝里写的。

[题面传送门](https://www.luogu.com.cn/problem/P2600
)
### 思路
首先明确，它不一定是在最高的点修塔。很容易就能构造出一种反例来 hack 掉这种想法。所以直接选出建塔点之后枚举或二分长度这种想法破灭了。于是开始考虑选点的问题。

咋选点呢？首先想到二分选点，但是这玩意并不是一个单调函数，理想破灭。

等等，不单调，可不可以三分？

欣喜若狂：发现如果往左建，就要花力气看看右侧的点，如果往右建，就要花力气看看左侧的点。这样的话就可以确定建塔处，至于塔高直接取所有线段反向延长后到此的最大值即可。
### 奉上代码
已 AC，放心食用。
```cpp line-numbers
#include<cstdio>
#include<cmath>
#include<algorithm>
using namespace std;
const int maxn=310;
const double eps=1e-7;
const double INF=1e20;
int n;
double ans=INF;
struct node
{
    double x,y;
}p[maxn];
struct edge
{
    double k,b;
    bool f;//是否平
}e[maxn];
double calc(double x,double y)
{
    double tmp=0;
    for(int i=1;i<n;i++)
    {
        if(!e[i].f) 
			continue;
        tmp=fmax(tmp,e[i].k*x+e[i].b-y);
    }
    return tmp;
}
bool check(double x1,double x2,int i)
{
	return calc(x1,e[i].k*x1+e[i].b)<calc(x2,e[i].k*x2+e[i].b);
}
int main()
{
	// freopen("cold.in","r",stdin);
	// freopen("cold.out","w",stdout);
    scanf("%d",&n);
    for(int i=1;i<=n;i++) 
		scanf("%lf",&p[i].x);
    for(int i=1;i<=n;i++) 
		scanf("%lf",&p[i].y);
    for(int i=1;i<n;i++)
    {
        if(fabs(p[i].x-p[i+1].x)<eps) 
			continue;//平
        e[i].k=(p[i].y-p[i+1].y)/(p[i].x-p[i+1].x);
        e[i].b=p[i].y-p[i].x*e[i].k;
        e[i].f=1;
    }
    for(int i=1;i<n;i++)
    {
        if(!e[i].f) 
			continue;
        int t=612; 
		double l=p[i].x; 
		double r=p[i+1].x;
		double mid1,mid2;
        while(t--)
        {
            mid1=l+(r-l)/3; 
			mid2=r-(r-l)/3;
            if(check(mid1,mid2,i)) 
				r=mid2;
            else 
				l=mid1;
        }
        ans=fmin(ans,calc(mid1,e[i].k*mid1+e[i].b));
    }
    printf("%.3lf",ans);
	return 0;
}
```
