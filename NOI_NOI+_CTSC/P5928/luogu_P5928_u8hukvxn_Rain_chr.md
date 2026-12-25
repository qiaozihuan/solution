怎么都是随机化乱搞，喷喷喷，有正解不写去写随机化。

本文将介绍一种和同学讨论出来的 $O(n^4)$ 确定性做法。

判掉一个半平面覆盖所有点的情况，剩下的情况至少需要两个以上的半平面覆盖。

首先因为所有点的坐标分布在四个象限，不太好处理，所以我们尝试枚举两个半平面，计算出半平面的交点，以这个交点为原点。删去被枚举的半平面覆盖的点，剩下的点就只会在第一和第二象限了，也就是他们的极角在 $[0\degree,180\degree]$ 范围内了。

把剩下的点按极角排序，枚举没有被选中的半平面，此时半平面覆盖的点在序列中是若干区间，然后将这些覆盖的极长区间的权值和当前半平面的权值取较小值。

然后做一个区间 dp，计算包含一段区间的点需要的最小代价是多少。

最后再做一个区间覆盖问题，用所有区间覆盖完没有被覆盖的点的最小权值是多少。

不知读者看完这个做法的第一反应是什么，反正我是觉得假飞了，错完了。一个致命的问题就是，一个半平面覆盖的是若干个区间，说人话不就是集合吗，一个半平面只用付出一次代价就可以覆盖的集合，但是拆成若干个区间之后代价不就算了很多次吗？这么假的做法怎么过的题？

现在我们就来尝试说明一下这个做法的正确性。首先，如果最优方案下半平面覆盖了整个平面的话，那么这个最优方案一定由三个半平面构成，枚举其中的两个半平面，剩下的那一个半平面能覆盖到剩下的所有点，那么这种情况可以被枚举到并统计答案。

否则，如果最优方案没有覆盖整个平面，那么没有被覆盖的位置一定是形成了恰好一个凸包。在这个凸包上枚举任意相邻的两条边，其他凸包上的边恰好覆盖极角排序后一个区间的点，所以这种情况我们也能在代价不重复计算的情况下统计到。

所以这样就保证了我们区间 DP 存在正确性了。

一些由上述做法衍生但能通过题目的假做法：

1. 按斜率排序

   这样假了的原因是斜率排序原点正上方的点本来应该是连续的，但是斜率排序之后硬生生给拆成了两个区间，这样就不满足区间的极长性了，做法会出问题。

2. 原点直接设为 $(0,0)$

   假得令人无语，但是这样可以通过本题。

3. 没有特判 $b_i=0$ 的情况

   在计算半平面交点的时候会出问题，因为交点计算需要除以 $b_i$。按理来说应该会报出 RE 错误，但是也许是浮点数特性，歪打正着没出问题。

上述是正确性有误的做法，因为代码写错导致复杂度为 $O(n^5)$ 的做法还有一堆，就不列举了。

最后送上我觉得准确无误的代码：


```cpp
#include<bits/stdc++.h>
#define int long long
#define eps 1e-10
using namespace std;
const int N=110;
int n,m;
struct plane
{
    double a,b,c;
    int w;
}a[N];
struct point
{
    double x,y;
}b[N],c[N];
bool check(point x,plane y)
{
    return y.a*x.x+y.b*x.y<=y.c;
}
point O;
bool cmp(point x,point y)
{
    return atan2(x.y-O.y,x.x-O.x)<atan2(y.y-O.y,y.x-O.x);
}
int w[N][N];
int f[N];
signed main()
{
    ios::sync_with_stdio(0);
    cin.tie(0),cout.tie(0);
    cin>>n>>m;
    for(int i=1;i<=n;i++) cin>>a[i].a>>a[i].b>>a[i].c>>a[i].w;
    for(int i=1;i<=m;i++) cin>>b[i].x>>b[i].y;
    int ans=1e18;
    for(int i=1;i<=n;i++)
    {
        bool flag=1;
        for(int j=1;j<=m;j++) flag&=check(b[j],a[i]);
        if(flag) ans=min(ans,a[i].w);
    }
    for(int i=1;i<=n;i++)
        for(int j=i+1;j<=n;j++)
        {
            int cnt=0;
            for(int k=1;k<=m;k++) 
                if(!check(b[k],a[i])&&!check(b[k],a[j]))
                    c[++cnt]=b[k];
            if(fabs(a[i].b)<eps) O.x=a[i].c/a[i].a,O.y=a[j].c/a[j].b-a[j].a/a[j].b*O.x;
            else if(fabs(a[j].b)<eps) O.x=a[j].c/a[j].a,O.y=a[i].c/a[i].b-a[i].a/a[i].b*O.x;
            else 
            {
                double div=(a[j].a/a[j].b-a[i].a/a[i].b);
                O.x=(a[j].c/a[j].b-a[i].c/a[i].b)/div;
                O.y=a[i].c/a[i].b-a[i].a/a[i].b*O.x;
            }
            sort(c+1,c+1+cnt,cmp);
            memset(f,0x3f,sizeof(f));
            memset(w,0x3f,sizeof(w));
            for(int k=1;k<=n;k++)
            {
                if(k==i||k==j) continue;
                for(int l=1;l<=cnt;l++)
                {
                    if(!check(c[l],a[k])) continue;
                    int p=l;
                    while(p<=cnt&&check(c[p],a[k])) p++;
                    w[l][p-1]=min(w[l][p-1],a[k].w);
                    l=p;
                }
            }
            for(int len=cnt;len;len--)
                for(int l=1;l+len-1<=cnt;l++)
                {
                    int r=l+len-1;
                    w[l][r]=min(w[l][r],min(w[l-1][r],w[l][r+1]));
                }
            f[0]=0;
            for(int i=1;i<=cnt;i++)
                for(int j=0;j<i;j++)
                    f[i]=min(f[i],f[j]+w[j+1][i]);
            ans=min(ans,f[cnt]+a[i].w+a[j].w);
        }
    if(ans==1e18) cout<<-1;
    else cout<<ans;
    return 0;
}
```
