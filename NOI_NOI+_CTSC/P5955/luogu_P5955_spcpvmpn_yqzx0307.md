[P10671](https://www.luogu.com.cn/problem/P10671) 的双倍经验，唯一不同在于输入输出，记得开 `long double`。具体思路是复制来的。
## 前置知识
我们知道，向量加法满足平行四边形法则，这很简单，对吧？

我们又知道，若 $\tan \alpha=\frac{y}{x}$，其中 $\alpha$ 为任意角。所以根据题中的 $x$，$y$，有：$\alpha=\operatorname{atan}\frac{y}{x}$，这个自然也是非常简单的。

还有，欧几里得距离其实就是两点间线段距离。
## 具体解法
**很容易**想到，对于题目要求的子集，需要对于其中的所有元素，始终有一个方向对于其而言都为正方向。或者说，不能出现元素使最终答案的投影都减小。所以，对于任意两个元素的极角，其差的绝对值小于等于 $\pi$。

那么，可以用一个长度为 $\pi$ 的滑动窗口维护一个区间，并不断更新答案即可。

## 代码
```cpp line-numbers
#include <bits/stdc++.h>
using namespace std;
#define int long long
constexpr int maxn=1e6+10;
constexpr int maxm=3e5+10;
constexpr int INF=1e18;
constexpr long double pi=acos(-1.0);
constexpr long double eps=1e-10;
int n;
long double dx,dy,ans;
typedef struct node
{
    long double x,y;
    long double angle;
    node()=default;
    node(long double a,long double b,long double c):x(a),y(b),angle(c){}
    bool operator <(const node& l) const
    {
        return this-> angle<l.angle;
    }
};
node line[maxn];
signed main()
{
    scanf("%lld",&n);
    for(int i=1;i<=n;++i)
    {
        long double x,y;
        scanf("%Lf%Lf",&x,&y);
        line[i].x=x;
        line[i].y=y;
        if(!x&&!y)
        {
            --i;
            --n;
        }
        else
        {
            line[i].angle=atan2(line[i].y,line[i].x);
        }
    }
    sort(line+1,line+n+1);
    for(int i=1;i<=n;++i)
    {
        line[i+n]=line[i];
        line[i+n].angle+=2*pi;
    }
    for(int l=1,r=1;l<=n;++l)
    {
        while(r<n*2&&line[r].angle-line[l].angle<pi+eps)
        {
            dx+=line[r].x;
            dy+=line[r].y;
            ++r;
            ans=max(ans,dx*dx+dy*dy);
        }
        dx-=line[l].x;
        dy-=line[l].y;
        ans=max(ans,dx*dx+dy*dy);
    }
    printf("%.0Lf",ans);
    return 0;
}
```
