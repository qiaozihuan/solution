因为前几天考了 CF1895E，所以这是根据那题独立想出来的奇妙做法。

首先会有很显然的 $O(n^2)$ 做法，对于两个位置 $i,j$，若有 $i<j$ 且 $|a_i-a_j|>k$，那么 $i$ 就向 $j$ 连边，答案即为这个图的最小拓扑序。

考虑怎么优化，我们可以发现，越是极值越不容易入度为 $0$，也就是说，如果极值都入度为 $0$ 了，其他的数一定都入度为 $0$ 了。

所以，我们只用考虑每个位置前的最大值和最小值，如果的确交换不了，那就向当前位置连边。

本来这样就可以过了，但貌似有人 Hack 掉了。我看了看原因，上述思路是没有问题的，但是当前面的数都入度为 $0$ 时，后面的数可能会提前被更新到，因此会提前入队，导致出错。

所以只用再多连一条边：每个位置之前最后一个无法和当前位置交换的向当前位置连边。并且只用考虑大于当前位置的，因为如果全都是小于当前位置的，即使提前入队也不会被拿出来。

可能有更简单的做法，我还是用了线段树维护。

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=1e5+10;
int a[N];
vector<int> g[N];
int in[N];
int t[N<<5],lt[N<<5],rt[N<<5];
int cnt;
void update(int &x,int l,int r,int pos,int v)
{
    if(!x) x=++cnt;
    if(l==r) t[x]=v;
    else
    {
        int mid=(l+r)>>1;
        if(pos<=mid) update(lt[x],l,mid,pos,v);
        else update(rt[x],mid+1,r,pos,v);
        t[x]=max(t[lt[x]],t[rt[x]]);
    }
}
int query(int x,int l,int r,int L,int R)
{
    if(!x) return 0;
    if(L<=l&&r<=R) return t[x];
    else
    {
        int mid=(l+r)>>1,k=0;
        if(L<=mid) k=max(k,query(lt[x],l,mid,L,R));
        if(mid+1<=R) k=max(k,query(rt[x],mid+1,r,L,R));
        return k;
    }
}
int root;
signed main()
{
    ios::sync_with_stdio(0);
    cin.tie(0),cout.tie(0);
    int n,k;
    cin>>n>>k;
    for(int i=1;i<=n;i++) cin>>a[i];
    int p1=1,p2=1;
    update(root,1,1e9,a[1],1);
    for(int i=2;i<=n;i++)
    {
        if(a[i]-a[p1]>k) g[p1].push_back(i),in[i]++;
        if(a[p2]-a[i]>k) g[p2].push_back(i),in[i]++;
        int p=query(root,1,1e9,a[i]+k+1,1e9);
        if(p) g[p].push_back(i),in[i]++;
        if(a[i]<=a[p1]) p1=i;
        if(a[i]>=a[p2]) p2=i;
        update(root,1,1e9,a[i],i);
    }
    priority_queue<pair<int,int>,vector<pair<int,int> >,greater<pair<int,int> > > q;
    for(int i=1;i<=n;i++)
        if(!in[i])
            q.push(make_pair(a[i],i));
    while(q.size())
    {   
        int x=q.top().second;
        q.pop();
        cout<<a[x]<<'\n';
        for(int to:g[x])
        {
            in[to]--;
            if(!in[to]) q.push(make_pair(a[to],to));
        }
    }
    return 0;
}
```
