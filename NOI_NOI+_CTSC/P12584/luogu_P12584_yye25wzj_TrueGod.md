将连接 $i,i+1$ 的称为链边，额外的 $m$ 条边称为桥边。接下来对边权设为 $1$ 的两条边进行分类讨论：

- 两条边均为桥边。此时答案为 $0$。
- 一条桥边一条链边。如果这条链边被不超过 $1$ 条桥边跨过，设其为第 $i$ 条链边，则答案为 $2n(n-i)$。用差分可以简单维护跨过链边的桥边个数。
- 两条链边，且两条链边均没有被跨过。设其分别为第 $i,j$ 条链边，答案为 $2(ni-i^2+n(n-j)-(n-j)^2)$，根据数学知识容易知道在 $i$ 越接近 $\frac{n}{2}$ 时最优，此时 $j$ 一定是最接近 $i$ 的位置。所以对于所有符合条件且相邻的 $i,j$ 答案求最大值即可。
- 两条链边，其中一条被跨过。严格弱于一条桥边一条链边的情况。
- 两条链边，两条链边被分别跨过。此时答案为 $0$。
- 两条链边，同时被一条桥边跨过。设其为第 $i,j$ 条链边，此时答案为 $2(i-j)(n-(i-j))$。

对于最终情况，$i,j$ 满足情况当且仅当把所有桥边看做区间，则区间 $[i,j]$ 不与这 $m$ 个区间**严格相交**（可以允许包含关系）。

考虑如何刻画这个条件。令 $f(l,r)$ 表示左端点在 $[l,r]$ 区间中 $r$ 端点的最大值，$g(l,r)$ 表示又端点在 $[l,r]$ 区间中 $l$ 端点的最小值。则 $i,j$ 满足要求当且仅当：
$$
f(i+1,j)\lt j\land g(i,j-1)\gt i
$$
有两个限制不好做，把其拆开，发现存在单调性。具体的，记 $s_j$ 表示最小的 $i$ 满足 $f(i+1,j)\lt j$，$t_i$ 表示最大的 $j$ 满足 $g(i,j-1)\gt i$。则条件又变为：
$$
s_j\le i\land t_i\ge j
$$
$s_j$ 和 $t_i$ 可以二分+ST 表求出。

我们的目标是寻找 $j-i$ 最接近 $\frac{n}{2}$ 且满足要求的区间。枚举其中一个端点 $j$，另一个端点 $i$ 需要满足：
$$
s_j\le i\lt j\land t_i\ge j
$$
从小到大枚举 $j$，类似扫描线，每次把 $t_i\lt j$ 的 $i$ 从 `set` 里删去。然后再 `set` 中二分找到最接近 $j-\frac{n}{2}$ 且 $s_j\le i\lt j$ 的 $i$。这样的 $i$ 只有 $\mathcal O(1)$ 个，对于这些 $i$ 的答案求最大值即可。

二分+ST 表预处理 $s_j,t_i$ 的复杂度为 $O(n\log n)$。因为总共只有 $n$ 个 $i$ 被塞到 `set` 里，最后也只会删 $n$ 个，删除的复杂度为 $O(n\log n)$。在 `set` 上二分使用 `set` 中的 `lower_bound` 也是 $O(\log n)$ 的。最终时间复杂度为 $O(n\log n)$。

```cpp
#include<bits/stdc++.h>
#define md (l+r>>1)
using ll=long long;using namespace std;const int N=500005;
ll n,m,ans;ll c[N],l[N],r[N],L[N],R[N],st1[N][20],st2[N][20],s[N],t[N];
set<int>S;vector<int>vec,G[N];
int f(int l,int r){if(l>r)return -1e9;int t=__lg(r-l+1);return max(st1[l][t],st1[r-(1<<t)+1][t]);}
int g(int l,int r){if(l>r)return 1e9;int t=__lg(r-l+1);return min(st2[l][t],st2[r-(1<<t)+1][t]);}
ll get(ll x){return 2*x*(n-x);}
ll findEdges(int X,vector<int>A,vector<int>B){
    n=X,m=A.size();for(int i=1;i<n;i++)L[i]=-1e9,R[i]=1e9;
    for(int i=1;i<=m;i++){
        l[i]=A[i-1],r[i]=B[i-1];if(l[i]>r[i])swap(l[i],r[i]);
        c[l[i]]++,c[r[i]]--;L[l[i]]=max(L[l[i]],r[i]-1),R[r[i]-1]=min(R[r[i]-1],l[i]);
    }
    for(int i=1;i<n;i++)st1[i][0]=L[i],st2[i][0]=R[i],c[i]+=c[i-1];
    for(int i=1;i<=19;i++)for(int j=1;j+(1<<i-1)<=n;j++)
    st1[j][i]=max(st1[j][i-1],st1[j+(1<<i-1)][i-1]),st2[j][i]=min(st2[j][i-1],st2[j+(1<<i-1)][i-1]);
    for(int i=1;i<n;i++){ll x=c[i];if(x>=2)continue;ans=max(ans,get(i));if(!x)vec.push_back(i);}    
    for(int i=1;i<vec.size();i++){ll x=vec[i-1],y=n-vec[i];ans=max(ans,2*(n*(x+y)-x*x-y*y));}
    for(int i=1;i<n;i++){s[i]=i;for(int l=1,r=i-1;l<=r;f(md+1,i)<i?r=(s[i]=md)-1:l=md+1);}
    for(int i=n-1;i>=1;i--){t[i]=i;for(int l=i+1,r=n-1;l<=r;g(i,md-1)>i?l=(t[i]=md)+1:r=md-1);G[t[i]].push_back(i);}
    for(int i=1;i<=n;i++)S.insert(i);
    for(int i=1;i<=n;i++){
        for(auto t:G[i-1])S.erase(t);if(s[i]>i-1)continue;
        auto it=S.lower_bound(max(s[i],i-n/2));
        if(it!=S.end())ans=max(ans,get(i-*it));
        if(it!=S.end()&&next(it)!=S.end())ans=max(ans,get(i-*next(it)));
        if(it!=S.begin()&&*prev(it)>=s[i])ans=max(ans,get(i-*prev(it)));
    }
    return ans;
}
```
