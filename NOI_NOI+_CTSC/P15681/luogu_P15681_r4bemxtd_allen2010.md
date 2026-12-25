有一堆神人转化。

首先是要求篮子的数量的最大值。考虑钦定前 $x$ 个篮子每个篮子都装 $k$ 个糖果，其余篮子无所谓。这样 $x$ 就有单调性了，可以二分。

然后是如何二分判断。直接判断还是太过困难，考虑转化。如果前 $x$ 个位置每个篮子都能至少放 $k$ 个糖果，同时前 $x$ 个位置每个篮子都能放不超过 $k$ 个糖果，那这个 $x$ 就是合法的。因为如果前 $x$ 个位置每个篮子都能至少放 $k$ 个糖果，那么意味着糖果是足量的；如果前 $x$ 个位置每个篮子都能放不超过 $k$ 个糖果，那么意味着有足够的篮子来放多余的糖果。

刻画这两种情况。对于第一种情况，我们应该尽可能将更多的糖果放到前 $x$ 个位置，若某个人糖果不够 $x$ 的话就补到前 $x$ 个篮子中糖果最少的位置上，所以判断条件为 $\sum_{i=1}^{n} \min(a_i,x) \ge k\times x$。对于第二种情况，我们应该尽可能将更多的糖果放到后 $m-x$ 个位置，若某个人糖果多余 $m-x$ 的话同样补到前 $x$ 个篮子中糖果最少的位置上，于是判断条件就为 $\sum_{i=1}^{n} \max(a_i-m+x,0) \le k\times x$。

最后用数据结构优化。对于第一种情况，统计一下 $a$ 中小于等于 $x$ 的个数及大于 $x$ 的所有数的和。对于第二种情况，统计一下 $a$ 中大于 $m-x$ 的数的和及其个数。这些包括修改都能通过 BIT 来维护，然后就能快速判断 $x$ 是否合法了。

时间复杂度 $O(n \log V + q \log m \log V)$，其中 $V$ 是 $a$ 的值域。代码习惯比较好（指常数较小）的话可以比较轻松通过。

代码如下：
```cpp
#include <bits/stdc++.h>
using namespace std;
long long tree[1000007],tree2[1000007];
int a[500007];
inline int lowbit(int x){return x&(-x);}
inline void update(int x)
{
    int t=x;
    while(x<1000007)
    {
        tree[x]+=t;
        tree2[x]++;
        x+=lowbit(x);
    }
    return;
}
inline void update1(int x)
{
    int t=x;
    while(x<1000007)
    {
        tree[x]-=t;
        tree2[x]--;
        x+=lowbit(x);
    }
    return;
}
inline int query1(long long x)
{
    if(x>1000006) x=1000006;
    int ans=0;
    while(x>0)
    {
        ans+=tree2[x];
        x-=lowbit(x);
    }
    return ans;
}
inline long long query2(long long x)
{
    if(x>1000006) x=1000006;
    long long ans=0;
    while(x>0)
    {
        ans+=tree[x];
        x-=lowbit(x);
    }
    return ans;
}
long long m,sum;
int n,k;
inline bool check(long long x)
{
    if(sum-query2(m-x)-1ll*(n-query1(m-x))*(m-x)>1ll*x*k) return 0;
    return query2(x)+1ll*(n-query1(x))*x>=1ll*x*k;
}
int main()
{
    ios::sync_with_stdio(0);
    cin.tie(0),cout.tie(0);
    int q;
    cin>>n>>n>>q;
    for(int i=1;i<=n;i++)
    {
        cin>>a[i];
        update(a[i]);
        sum+=a[i];
    }
    while(q--)
    {
        int op;
        cin>>op;
        if(op==1)
        {
            int x,y;
            cin>>x>>y;
            update1(a[x]);
            sum-=a[x];
            a[x]=y;
            sum+=y;
            update(y);
        }else{
            cin>>m>>k;
            long long l=0,r=m,ans=0;
            while(l<=r)
            {
                long long mid=l+r>>1;
                if(check(mid)) l=mid+1,ans=mid;
                else r=mid-1;
            }
            cout<<ans<<'\n';
        }
    }
    return 0;
}
```
