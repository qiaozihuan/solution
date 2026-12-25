有一个贪心（错的）是，按 $j$ 从小到大依次构造，每次都在之前的基础上再选一个美味值最高的糖果吃掉。

但这显然是错的，因为如果美味值序列为 $1,70,100,70,1$ 时，第一步会选 $100$，第二步会选择 $1$，但选择两个 $70$ 会更优。所以我们需要考虑反悔贪心

如果以前选的糖果的美味值总和为 $sum$，然后又选了一个 $a_i$，美味值总和为 $sum+a_i$。

之后如果要进行**反悔操作**，也就是用 $a_{i-1}$ 和 $a_{i+1}$ 替换 $a_i$，美味值总和会变成 $sum+a_{i-1}+a_{i+1}$，一共增加了 $a_{i-1}+a_{i+1}-a_{i}$。

所以我们只需要在每次选择一个糖果 $a_j$ 后，新建一个美味值为 $a_{j+1}+a_{j-1}-a_{j}$ 的糖果即可。

每次选择美味值最大的糖果可以用堆来实现，而糖果之间的相邻关系可以用双向链表来维护。

::::success[代码]
```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
const int N=2e5+5,inf=1e18;
int n,a[N],ans,lt[N],rt[N],vis[N];
priority_queue<pair<int,int>> pq;
void del(int x)
{
    vis[x]=true;
    lt[rt[x]]=lt[x];
    rt[lt[x]]=rt[x];
}
signed main()
{
    ios::sync_with_stdio(false);
    cin.tie(0);
    cout.tie(0);
    cin>>n;
    a[0]=a[n+1]=-inf;
    for(int i=1;i<=n;i++)
    {
        cin>>a[i];
        pq.push({a[i],i});
        lt[i]=i-1,rt[i]=i+1;
    }
    for(int i=1;i<=(n+1)/2;i++)
    {
        while(pq.size()&&vis[pq.top().second]) pq.pop();
        int idx=pq.top().second;
        pq.pop();
        ans+=a[idx],a[idx]=a[lt[idx]]+a[rt[idx]]-a[idx];
        del(lt[idx]),del(rt[idx]);
        pq.push({a[idx],idx});
        cout<<ans<<endl;
    }
    return 0;
}
```

::::
