## 前置知识
我们知道，向量加法满足平行四边形法则，这很简单，对吧？

我们又知道，若 $\tan \alpha=\frac{y}{x}$，其中 $\alpha$ 为任意角。所以根据题中的 $x$，$y$，有：$\alpha=\operatorname{atan}\frac{y}{x}$，这个自然也是非常简单的。

## 具体解法
**很容易**想到，对于题目要求的子集，需要对于其中的所有元素，始终有一个方向对于其而言都为正方向。或者说，不能出现元素使最终答案的投影都减小。所以，对于任意两个元素的极角，其差的绝对值小于等于 $\pi$。

那么，可以用一个长度为 $\pi$ 的滑动窗口维护一个区间，并不断更新答案即可。
我们知道，向量加法满足平行四边形法则，这很简单，对吧？

我们又知道,下图中 $\tan \alpha=\frac{AB}{OB}$，其中 $\alpha$ 为任意角。所以根据题中的 $x$，$y$，有：$\alpha=atan(\frac{AB}{OB})$ 这个自然也是非常简单的。
![](https://cdn.luogu.com.cn/upload/image_hosting/vqdq8rrj.png)


那么，可以用一个长度为 $\pi$ 的滑动窗口维护一个区间，并不断更新答案即可。由此可见，这是一道**水紫**。

## 代码
```cpp line-numbers
#include <bits/stdc++.h>
using namespace std;
#define int long long
constexpr int maxn=1e6+10;
constexpr int maxm=3e5+10;
constexpr int INF=1e18;
constexpr double pi=acos(-1.0);
constexpr double eps=1e-10;
int n;
double dx,dy,ans;
typedef struct node
{
    double x,y;
    double angle;
    node()=default;
    node(double a,double b,double c)
    {
        this->x=a;
        this->y=b;
        this->angle=c;
    }
    bool operator <(const node& l) const
    {
        return this-> angle<l.angle;
    }
};
node point[maxn];
signed main()
{
    scanf("%lld",&n);
    for(int i=1;i<=n;++i)
    {
        double x,y;
        scanf("%lf%lf",&x,&y);
        point[i].x=x;
        point[i].y=y;
        if(!x&&!y)
        {
            --i;
            --n;
        }
        else
        {
            point[i].angle=atan2(point[i].y,point[i].x);
        }
    }
    sort(point+1,point+n+1);
    for(int i=1;i<=n;++i)
    {
        point[i+n]=point[i];
        point[i+n].angle+=2*pi;
    }
    for(int l=1,r=1;l<=n;++l)
    {
        while(r<n*2&&point[r].angle-point[l].angle<pi+eps)
        {
            dx+=point[r].x;
            dy+=point[r].y;
            ++r;
            ans=max(ans,dx*dx+dy*dy);
        }
        dx-=point[l].x;
        dy-=point[l].y;
        ans=max(ans,dx*dx+dy*dy);
    }
    printf("%.3lf",ans);
    return 0;
}
```
[双倍经验](https://www.luogu.com.cn/problem/P5955)的题解中见！
