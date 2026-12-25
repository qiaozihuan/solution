### 计算树与树之间的距离
因为树是平均划分边界的，所以两棵树之间的边界长度应该是 $\frac{C}{n}$，其中 $C$ 表示边界的总长度，计算边界长度过程用 $dist_i$ 来表示第 $i$ 个顶点到第 $i+1$ 个顶点之间的边界长，用两点间距离公式即可，为了后面方便计算，会把 $dist$ 的长度复制到 $2n+1$，同时也要复制记录顶点的数组，后面计算需要。
### 模拟退火
考察其中一个树的位置，则其他树都会确定下来。如果这棵树的位置稍微移动一点点，最终凸多边形的面积几乎一样，说明该问题的结果具有连续性，考虑使用模拟退火。

我们只需随机第一棵树的位置，事实上这棵树可以是边界上的任何一个位置。

考虑到第一棵树的位置只能在边界上跳动，所以跳动的边界长至多为边界的周长 $C$，初始温度为 $C$。

因为题目的精度要求较高，所以终止温度尽可能小，而衰减系数尽可能接近 $1$，这里本人分别调为 $1^{-10}$ 和 $0.999$ 就直接过掉了。

每一次随机取一个距离，当然也要小于等于 $C$ 啦，该距离表示原来的点与新点之间的边界长度，并且新点由原来点逆时针沿边界移动随机出来的距离长得到。

### 计算凸多边的面积
这里就要依靠一些数学知识了。
用到的是计算凸 $n$ 边形的面积公式，**鞋带原理**。

公式如下$:$

计 $n$ 个已经按逆时针排好顺序的点分别为 $(x_1,y_1),(x_2,y_2)......(x_n,y_n)$

$$S=\frac{1}{2}((x_1y_2+x_2y_3+...+x_{n-1}y_n+y_nx_1)-(y_1x_2+y_2x_3+......+y_{n-1}x_n+y_nx_1))$$

因为该公式计算的是有向面积，所以前面在记录点的过程中要按逆时针顺序。

### Code

```
#include <bits/stdc++.h>
using namespace std;
typedef long long ll;
#define PDD pair<double,double>
#define x first
#define y second
const ll N=1e5+1e4,M=1e3+1e2;
ll n,k;
double ans=1e12;
//记录答案，凸多边形的面积
PDD a[N];
double C;
//记录总周长
double dist[N];
//在i<n时表示顶点i到顶点i+1的距离，dist[n]表示顶点n到顶点1的距离
double Rand(double l,double r)
{
    return (double)rand()/RAND_MAX*(r-l)+l;
}//该函数是随机一个从l到r左闭右开的浮点数
PDD point[M];
double calc(PDD p,ll wher,double ptl)//计算以点p为起点，点p在第wher个顶点和第wher+1个顶点间的边界上,ptl表示点p到顶点wher的距离
{
    double dis=C/(double)k;
    //每两棵树之间的距离
    point[1]=p;
    for(ll i=2;i<=k;i++)
    {
        ptl+=dis;
        while(ptl>dist[wher])ptl-=dist[wher],wher++;  
        point[i]={ptl/dist[wher]*(a[wher+1].x-a[wher].x)+a[wher].x,ptl/dist[wher]*(a[wher+1].y-a[wher].y)+a[wher].y};
        //计算每颗树所在位置
    }
    double res=0;
    for(ll i=1;i<k;i++)res+=point[i].x*point[i+1].y;
    res+=point[k].x*point[1].y;
    for(ll i=1;i<k;i++)res-=point[i].y*point[i+1].x;
    res-=point[k].y*point[1].x;
    res*=0.5;
    //鞋带原理
    ans=min(ans,res);
    return res;
}
void simulate_anneal()
{
    
    double ptl=Rand(0,(double)C/(double)k);
    //随机一个初始点
    ll q=1;
    while(ptl>dist[q])ptl-=dist[q],q++;
    PDD pt={ptl/dist[q]*(a[q+1].x-a[q].x)+a[q].x,ptl/dist[q]*(a[q+1].y-a[q].y)+a[q].y};
    for(double t=C;t>1e-10;t*=0.999)
    {
        ll xx=calc(pt,q,ptl);
        //旧点确定的面积
        double ptll=ptl;
        ptll+=Rand(0,t);
        if(ptll>C)ptll-=C;
        ll qq=1;
        while(ptll>dist[qq])ptll-=dist[qq],qq++;
        PDD np={ptll/dist[qq]*(a[qq+1].x-a[qq].x)+a[qq].x,ptll/dist[qq]*(a[qq+1].y-a[qq].y)+a[qq].y};
        ll yy=calc(np,qq,ptll);
        //新点确定的面积
        double dt=yy-xx;
        if(exp(-dt/t)>Rand(0,1))pt=np,q=qq,ptl=ptll;
        q%=n;
        if(q==0)q=n;
        //确保q落在1到n，否则会超出dist的范围，即2n+1
    }
}
signed main()
{
    cin>>n>>k;
    for(ll i=1;i<=n;i++)
        cin>>a[i].x>>a[i].y;
    for(ll i=1;i<n;i++)
        dist[i]+=sqrt((a[i].x-a[i+1].x)*(a[i].x-a[i+1].x)+(a[i].y-a[i+1].y)*(a[i].y-a[i+1].y)),C+=dist[i];
    dist[n]+=sqrt((a[n].x-a[1].x)*(a[n].x-a[1].x)+(a[n].y-a[1].y)*(a[n].y-a[1].y)),C+=dist[n];
    //计算dist和总周长
    for(ll i=n+1;i<=2*n+1;i++)a[i]=a[i-n],dist[i]=dist[i-n];
    //复制dist
    while((double)clock()/CLOCKS_PER_SEC<0.8)simulate_anneal();
    //这里采用卡时的做法
    printf("%.8lf",ans);
}
//鞋带原理
//模拟退火
```
