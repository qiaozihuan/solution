非 dp 做法。

对于每一个二进制位 $i$，考虑计算出所有比它低的位取什么值的时候，这一位可以填 1。我们这里不管 $i$ 以外的其他位合不合法。显然这个东西是值域上的一段前缀，可以二分之后暴力模拟找出。

设第 $i$ 位填 1，对比它低的位的限制为 $\le lim_i$。若不管怎样都没法填 1 就设为 -1。之后我们从小到大考虑计算 $ans_i$ 表示满足 $\le i$ 的位的限制的答案。对 $ans_i$，若第 $i$ 位填 0，那么不产生限制，方案数为 $ans_{i-1}$；若第 $i$ 位填 $1$，那么就需要接着往下计算 $0\sim i-1$ 位的值 $\le lim_i$ 的方案数。记录一个 $x$ 表示当前的限制，初始 $x=lim_i$。从 $j=i-1$ 扫到 $0$，若 $x$ 的第 $j$ 位为 0，那么这一位就只能填 0，不产生限制；若为 1，那么这一位填 0 不产生限制，方案数为 $ans_{j-1}$；这一位填 1 的话会产生 $lim_j$ 的限制，于是 $x\leftarrow \min(x-2^j,lim_j)$。若 $x=-1$ 就退出。最后答案即 $ans_{59}$。时间复杂度 $O(qk^3)$，瓶颈在计算 $lim$。

代码：

```cpp
#include<bits/stdc++.h>
#define sz(x) ((int)x.size())
#define pb emplace_back
#define ll long long
#define all(b) b.begin(),b.end()
// #include "biscuits.h"
using namespace std;
const ll V=1e18;
const int M=63;
ll lim[M],ans[M];
bool ck(ll mid,int d,ll x,vector<ll> &a)
{
    ll nw=0;
    for(int i=0;i<d;i++)
    {
        nw=nw/2+a[i];
        if(mid>>i&1) nw-=x;
        nw=max(nw,0ll);
    }
    nw=nw/2+a[d];
    return nw>=x;
}
ll count_tastiness(ll x, vector<ll> a)
{
    while(sz(a)<60) a.pb(0);
    lim[0]=(a[0]>=x?0:-1);
    for(int i=1;i<60;i++)
    {
        ll l=0,r=(1ll<<i)-1,ans=-1;
        while(l<=r)
        {
            ll mid=l+r>>1;
            if(ck(mid,i,x,a)) ans=mid,l=mid+1;
            else r=mid-1;
        }
        lim[i]=ans;
    }
    ans[0]=(lim[0]==-1?1:2);
    for(int i=1;i<60;i++)
    {
        ans[i]=ans[i-1];
        ll nw=lim[i];
        for(int j=i-1;j>=0;j--)
        {
            if(nw==-1) break;
            if(nw>>j&1)
            {
                ans[i]+=(j==0?1:ans[j-1]);
                nw=min(nw-(1ll<<j),lim[j]);
            }
        }
        if(nw!=-1) ans[i]++;    
    }   
    return ans[59];
}
```
