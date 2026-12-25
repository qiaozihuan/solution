[题目传送门](https://www.luogu.com.cn/problem/P12354)  
这是一道动态规划的题目。  
首先观察到区间只有 $b_i=0$ 的时候修改时有意义的，所以我们可以对 $l_i$ 和 $r_i$ 排序。  
然后就是 dp 了，很简单的想法是三维：区间的编号、区间的右端点和修改范围次数，用前缀 $\max$ 转移即可，时间复杂度是 $O(n^2mk)$，还需要优化。  
注意到左端点和右端点位置是独立的，我们可以再来个 dp 来维护左端点，最后对右端点的 dp 进行滚动数组优化即可，时间复杂度是 $O(nmk)$。  
## 代码
```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
struct n{
    int x,y;
}e[110];
int d[1010],dp1[1010][1010][2],dp2[1010][1010];
bool fun(n o,n p)
{
    if(o.x!=p.x)
        return o.x<p.x;
    return o.y<p.y;
}
signed main()
{
    int a,b,c,sum = 0,ans = -1e18-9;
    cin>>a>>b>>c;
    for(int i = 1;i<=a;i++)
    {
        cin>>d[i];
    }
    for(int i = 1;i<=b;i++)
    {
        cin>>e[i].x>>e[i].y;
    }
    sort(e+1,e+b+1,fun);
    for(int i = 0;i<=c;i++)
    {
        dp2[0][i]=-1e18-9;
    }
    for(int i = 1;i<=b;i++)
    {
        for(int j = 1;j<=a;j++)
        {
            for(int k = 0;k<=c;k++)
            {
                dp1[j][k][sum^1]=dp1[j][k][sum];
            }
        }
        for(int j = 1;j<=a;j++)
        {
            for(int k = 0;k<=c;k++)
            {
                dp2[j][k]=dp2[j-1][k]+d[j];
                if(k-abs(e[i].x-j)>=0)
                    dp2[j][k]=max(dp2[j][k],dp1[j-1][k-abs(e[i].x-j)][sum]+d[j]);
                if(k+abs(e[i].y-j)<=c)
                    dp1[j][k+abs(e[i].y-j)][sum^1]=max(dp1[j][k+abs(e[i].y-j)][sum^1],dp2[j][k]);
            }
        }
        for(int j = 1;j<=a;j++)
        {
            for(int k = 0;k<=c;k++)
            {
                dp2[j][k]=dp2[j-1][k]-d[j];
                if(k-abs(e[i].x-j)>=0)
                    dp2[j][k]=max(dp2[j][k],dp1[j-1][k-abs(e[i].x-j)][sum]-d[j]);
                if(k+abs(e[i].y-j)<=c)
                    dp1[j][k+abs(e[i].y-j)][sum^1]=max(dp1[j][k+abs(e[i].y-j)][sum^1],dp2[j][k]);
            }
        }
        for(int j = 1;j<=a;j++)
        {
            for(int k = 0;k<=c;k++)
            {
                dp1[j][k][sum^1]=max(dp1[j][k][sum^1],dp1[j-1][k][sum^1]);
            }
        }
        sum=sum^1;
    }
    for(int i = 0;i<=c;i++)
    {
        ans=max(ans,dp1[a][i][sum]);
    }
    cout <<ans;
    return 0;
}
```
