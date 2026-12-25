# 思路

这题与平面最近点对相似，想到分治。

首先按横坐标 $x$ 排序。

然后分治左区间和右区间，算出左右两个区间的最小三角形周长，记作 $ret$。

不难发现，左区间和右区间有一些点穿插可能会产生更小的解。于是我们先枚举两个区间的点，把到中线距离小于 $\frac{ret}{2}$ 的点都加入候选点集。大于 $\frac{ret}{2}$ 的点很明显不会再作为更小的三角形顶点了，因为三角形两边之和大于第三边，最后的答案一定大于 $ret$。（这和后面枚举时剪枝的原理相同，后面就不再赘述。）

加入进候选点集后，按纵坐标 $y$ 升序排序。

最后枚举候选点集中三个点，如果任意两点间距离大于 $\frac{ret}{2}$ 就剪掉加快速度，然后算出这三个点构成的三角形的周长，更小就更新 $ret$。

最后返回 $ret$。

# [AC](https://www.luogu.com.cn/record/256685101) 代码

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
const int MAXN=1e6+8;
const double EPS=1e-5;
inline int read()
{
    int num=0,sign=1;
    char ch=getchar();
    while(ch<'0'||ch>'9') sign=ch=='-'?-1:1,ch=getchar();
    while('0'<=ch&&ch<='9') num=(num<<3)+(num<<1)+ch-'0',ch=getchar();
    return sign>0?num:-num;
}
int T,n;
struct Point
{
    double x,y;
}p[MAXN],tmp[MAXN];
bool cmp_x(Point p1,Point p2) { return p1.x<p2.x; }
bool cmp_y(Point p1,Point p2) { return p1.y<p2.y; }
inline double dist(Point u,Point v)
{
    return sqrt((u.x-v.x)*(u.x-v.x)+(u.y-v.y)*(u.y-v.y));
}
double solve(int lf,int rt)
{
    if(rt-lf+1<3) return 1e18;
    int mid=lf+rt>>1;
    double ret=min(solve(lf,mid),solve(mid+1,rt));
    int tsz=0;
    for(int i=lf;i<=rt;i++)
        if(fabs(p[i].x-p[mid].x)<ret/2) tmp[++tsz]=p[i];
    sort(tmp+1,tmp+tsz+1,cmp_y);
    for(int i=1;i<=tsz;i++)
        for(int j=i+1;j<=tsz&&tmp[j].y-tmp[i].y<ret/2;j++)
            for(int k=j+1;k<=tsz&&tmp[k].y-tmp[i].y<ret/2;k++)
                ret=min(ret,dist(tmp[i],tmp[j])+dist(tmp[j],tmp[k])+dist(tmp[i],tmp[k]));
    return ret;
}
signed main()
{
    T=read();
    for(int k=1;k<=T;k++)
    {
        n=read();
        for(int i=1;i<=n;i++) p[i].x=read(),p[i].y=read();
        sort(p+1,p+n+1,cmp_x);
        cout<<"Case #"<<k<<": "<<fixed<<setprecision(6)<<solve(1,n)<<"\n";
    }
    return 0;
}
```
