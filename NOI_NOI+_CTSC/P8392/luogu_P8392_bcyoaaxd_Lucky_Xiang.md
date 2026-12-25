## 题目

[P8392](https://www.luogu.com.cn/problem/P8392)

## 分析

物品的数量很大，但是体积很小。考虑先按照一个贪心策略选取绝大多数物品，再对剩下的部分进行微调。

先选上所有的物品，设此时体积和是 $S$。不妨设 $S>l$。

现在，按照体积**从大到小**删去物品，直至剩余体积**不超过** $l$。不妨设剩余体积是 $S_0$。容易发现 $S_0\in [l-m+1,l]$，因为每次删除的体积变化不超过 $m$。可以合理猜测最终方案与当前方案相差不大。而且还有一点，因为是**从大到小**贪心删除的，**当前方案一定是总体积为 $S_0$ 时选取物品最多的方案。**

相当于要在当前方案中**删除**或**添加**一些物品，使得最终选取物品数最多。不妨把调节过程中**体积变化曲线**画出来。这条曲线起点是 $S_0$，终点是 $l$。可以发现一定可以通过调节，使得这条曲线被控制在 $[l-m,l+m]$ 之间。下面给出证明。

> 证明：
> 
> - 假如剩下未处理的物品都会使体积变大（或都会使体积变小），则无论怎么调节顺序都不会使曲线超出 $[l-m,l+m]$。
> - 假如剩下未处理的物品有些会使体积变大，有些会使体积变小，则当曲线不超过 $l$ 时让体积变大，超过 $l$ 时让体积变小即可。
>
> 证毕。

然后，还可以发现这条曲线**每个点最多被经过一次**。下面给出证明。

> 证明：
>
> 如果某个点被经过超过一次，则一定存在一个物品集合，使得调节这些物品后，体积变化为 $0$，且集合加入物品个数超过删除物品个数。
>
> 因此，如果在最初体积为 $S_0$ 时就调节这个集合，就能得到一个总体积为 $S_0$，且选取物品个数更多的方案。但是这是不可能的，因为按照之前的贪心策略，**最初方案一定是总体积为 $S_0$ 时选取物品最多的方案**。因此矛盾。
>
> 证毕。

那么，曲线经过的点一定不超过 $2m+1$，即增删的物品个数不会超过 $2m$。这样，背包的体积就可以控制在 $[-2m^2,2m^2]$ 了。

用二进制拆分维护多重背包即可。时间复杂度 $O(m^3\log m)$。

## 代码

```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long LL;
const int mn=310;
const LL inf=1e18;
int m;
LL L;
LL a[mn*2];
LL b[mn*2];
LL F[mn*mn*4];
LL G[mn*mn*4];
LL sum;
struct state
{
    int v,x;
};
vector<state>vec;
LL ans;
int main()
{
    ios::sync_with_stdio(false);
    cin.tie(0); cout.tie(0);
    cin>>m>>L;
    for(int i=0;i<=2*m;i++)cin>>a[i];
    for(int i=0;i<=2*m;i++)
    {
        sum+=(i-m)*a[i];
        ans+=a[i];
    }
    if(sum<L)
    {
        reverse(a,a+2*m+1);
        sum*=-1; L*=-1;
    }
    for(int i=2*m;i>m;i--)
    {
        if(sum<=L)break;
        LL tmp=min(a[i],((sum-L)+((i-m)-1))/(i-m));
        a[i]-=tmp;
        b[i]+=tmp;
        sum-=tmp*(i-m);
        ans-=tmp;
    }
    if(sum>L)
    {
        cout<<"impossible"<<endl;
        return 0;
    }
    for(int i=0;i<=2*m;i++)
    {
        int x=min((LL)m*2,a[i]);
        for(int c=0;c<10;c++)
        {
            int t=(1<<c);
            if(t<=x)
            {
                vec.push_back({-(i-m)*t,-t});
                x-=t;
            }
        }
        if(x)vec.push_back({-(i-m)*x,-x});

        int y=min((LL)m*2,b[i]);
        for(int c=0;c<10;c++)
        {
            int t=(1<<c);
            if(t<=y)
            {
                vec.push_back({(i-m)*t,t});
                y-=t;
            }
        }
        if(y)vec.push_back({(i-m)*y,y});
    }
    
    for(int i=0;i<=m*m*4;i++)F[i]=-inf;
    F[m*m*2]=0;
    for(auto [v,x]:vec)
    {
        for(int i=0;i<=m*m*4;i++)G[i]=F[i];
        for(int i=0;i<=m*m*4;i++)
        {
            int j=i+v;
            if(0<=j && j<=m*m*4)
            {
                F[j]=max(F[j],G[i]+x);
            }
        }
    }

    if(F[L-sum+m*m*2]<-inf/2)
    {
        cout<<"impossible"<<endl;
        return 0;
    }
    ans+=F[L-sum+m*m*2];
    cout<<ans<<endl;
    return 0;
}
```
