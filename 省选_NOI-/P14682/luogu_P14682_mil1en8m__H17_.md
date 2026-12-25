## 前言

被普及组题坑惨了，本身想降黄结果被细节坑死了，不敢了！！！！！

## 题目分析

需要在环上选择尽量少的区间使得，环上每个点被覆盖的次数恰好符合要求。

我们考虑把问题转置，我们对每个点求出一个区间集合，使得这个集合内所有区间都包含这个点。

由于同样的正确答案改变编号不影响结果，那不妨设第一个点被 $[1,a_1]$ 覆盖。

考虑下一个点，如果上一个点和这个点需要的覆盖次数相同，那就直接延用。如果这个点次数多，如果上一个点事 $[l,r]$，那这次就变成 $[l,r+x]$；否则就变成 $[l+x,r]$。其实不管这个区间怎么选，只要保证较大的与较小的形成包含关系就可以最小化区间数，不过这句话不全对。

考虑最后一个点，其实它可以和第一个点形成共用。这也是为什么上一段最后一句话不全对。首先，如果一个区间是 $[1,n]$ 或者 $[x,x-1]$（这里是指起点到终点），那么不能把他们合并。如果你只注意到这个限制你就被坑啦！因为如果两个区间是 $[1,n-1],[2,n]$，你发现根本不能 $2\to n\to 1\to n-1$。所以还有一个限制：两个区间长度和不能超过 $n$。

所以选取上上段的策略意图就很清楚了：保证其它位置尽量节约的情况下，尽量让 $[1,n],[x,x-1]$ 的区间更少——我们在保证区间数量不变的情况下尽量选择向后的编号使用，而不是向前的。

至于第二个限制，我们可以让两个区间集合分别按长度排序，然后双指针（如果你认为不用排序，自然有单调性的话，你好像又被坑了！）。

考虑证明为什么在第一种限制满足的情况一定第二种最优，选用编号更靠后的可以尽量减小长度，由于这个区间左右端点也分别具有单调性，右端点增加的时候肯定希望左端点也更靠右。

实现上有一些细节需要处理，如果懒可以用 `gp_hash_table` 处理很大的数的情况，不过常数有点大。每个区间第一次、最后一次出现的位置可以双指针。还有，如果你以为输出答案时答案不超过 $2\times 10^5$，所以没有开大数组，那么恭喜你你又被坑了，因为一开始根据我们的方法删减之前可能超过 $2\times 10^5$，并且这时候 UB 有概率不被表现为 RE。

时间复杂度 $O(n+V)$（其中 $V=2\times 10^5$，同时指让输出方案的总数和单个最大）。

## 代码

```cpp
#include<bits/stdc++.h>
#include<bits/extc++.h>
#define int long long
#define ALL(x) (x).begin(),(x).end()
using namespace std;
using __gnu_pbds::gp_hash_table;
constexpr int N=2e5+1;
int n,a[N],maxv,ans,vis[N<<1];
pair<int,int>seg[N];
gp_hash_table<int,int>mp,fst,lst;
vector<pair<int,int> >p1,pn;
signed main(){
    ios::sync_with_stdio(0);
    cin.tie(nullptr),cout.tie(nullptr);
    cin>>n;
    for(int i=1;i<=n;i++){
        cin>>a[i];
        if(i==1)
            seg[i]={1,a[i]};
        else if(a[i]>=a[i-1])
            seg[i]={seg[i-1].first,seg[i-1].first+a[i]-1};
        else
            seg[i]={seg[i-1].second-a[i]+1,seg[i-1].second};
    }
    maxv=ans=seg[n].second;
    int l1=seg[1].first,l2=max(seg[1].second+1,seg[n].first),r1=min(seg[1].second,seg[n].first-1),r2=seg[n].second;
    for(int i=l1,j=1;i<=r1;i++){
        while(j<n&&seg[j].second<i)
            j++;
        fst[i]=j;
    }
    for(int i=l2,j=1;i<=r2;i++){
        while(j<n&&seg[j].second<i)
            j++;
        fst[i]=j;
    }
    for(int i=l1,j=1;i<=r1;i++){
        while(j<n&&seg[j+1].first<=i)
            j++;
        lst[i]=j;
    }
    for(int i=l2,j=1;i<=r2;i++){
        while(j<n&&seg[j+1].first<=i)
            j++;
        lst[i]=j;
    }
    for(int i=l1;i<=r1;i++)
        p1.push_back({i,lst[i]-fst[i]+1});
    for(int i=l2;i<=r2;i++)
        pn.push_back({i,lst[i]-fst[i]+1});
    sort(ALL(p1),[](pair<int,int>a,pair<int,int>b)->bool{
        return a.second<b.second;
    }),sort(ALL(pn),[](pair<int,int>a,pair<int,int>b)->bool{
        return a.second<b.second;
    });
    for(int i=0,j=pn.size()-1;i<p1.size()&&j>=0;i++){
        while(j>=0&&(p1[i].second+pn[j].second)>n)
            j--;
        if(j>=0&&(p1[i].second+pn[j].second)<=n)
            mp[pn[j--].first]=p1[i].first,ans--;
    }
    cout<<ans<<'\n';
    if(ans>=N)
        return 0;
    for(int i=1,j=1;i<=maxv;i++){
        while(j<n&&seg[j].second<i)
            j++;
        fst[i]=j;
    }
    for(int i=1,j=1;i<=maxv;i++){
        while(j<n&&seg[j+1].first<=i)
            j++;
        lst[i]=j;
    }
    for(auto[k,v]:mp)
        fst[v]=fst[k],vis[k]=1;
    for(int i=1;i<=maxv;i++)
        if(!vis[i])
            cout<<fst[i]<<' '<<lst[i]<<'\n';
    return 0;
}
```
