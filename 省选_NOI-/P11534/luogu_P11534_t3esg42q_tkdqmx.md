一个没有使用 ODT 的做法。

对于一个机器，若它被启动的时间序列为 $a_1,a_2,\cdots,a_k$，则对于每个 $i<k$，会使 $s\leq a_{i+1}-a_i-1$ 的答案增加 $1$。因为每个任务是一个连续段，所以当由机器 $j$ 转为 $j+1$ 时，若 $j$ 不为任务的右端点，且 $j+1$ 不为任务，那 $a_{i+1}-a_i$ 的值就不会发生变化，考虑维护每个机器的时间序列。

把一个任务拆成：在机器 $l$ 时加入时间序列，在机器 $r+1$ 时离开时间序列。

我们将时间序列视作划分出了若干个时间区间，考虑在一个区间被破坏时计算答案。一个区间被破坏当且仅当区间中被加入了一个新时间，或它的端点从时间序列中被移除。在区间中加入一个新时间时会把一个区间拆分成两个区间，移除时间序列中的数时，会把两个区间合并成一个区间（边界情况需要特殊考虑）。维护每个区间变成当前状态时的 $j$ 值，当一个区间被破坏时就可以通过这个值得到区间的当前状态产生的贡献，这个值的处理可以直接挂到区间左端点上。

我们需要实现的操作有：插入，删除，前驱，后继，使用 `set` 可以轻松维护。值得注意的是为了避免 `set` 中同时存在多个相同的时间，应当先出后进，具体细节可以查看代码。

::::info[时间复杂度 $O(n\log n)$，点此查看代码]
```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
const int N=200005;
set<pair<int,int>> st;
vector<int> vi[N],vo[N];
vector<pair<int,int>> ans;
int n,m,q,l[N],r[N],t[N],s[N];
signed main(){
    ios::sync_with_stdio(false),cin.tie(nullptr),cout.tie(nullptr);
    cin>>n>>m>>q,ans.emplace_back(LLONG_MAX,0);
    for(int i=1;i<=m;i++){
        cin>>l[i]>>r[i],t[i+1]=t[i]+r[i]-l[i]+1;
        vi[l[i]].push_back(i),vo[r[i]+1].push_back(i);
    }
    for(int i=1;i<=n+1;i++){
        for(auto x:vo[i]){
            auto it=st.lower_bound({t[x]-l[x],x});
            if(it!=st.begin()){
                it--;
                int sum=it->first,num=it->second;
                int len=t[x]-l[x]-sum-1;
                ans.emplace_back(len,i-s[num]);
                s[num]=i,it++;
            }
            it++;
            if(it!=st.end()){
                int sum=it->first,len=sum-(t[x]-l[x])-1;
                ans.emplace_back(len,i-s[x]);
            }
            it--,st.erase(it);
        }
        for(auto x:vi[i]){
            auto it=st.lower_bound({t[x]-l[x],0});
            if(st.empty());
            else if(it==st.begin())  s[x]=i;
            else if(it==st.end())  it--,s[it->second]=i;
            else{
                int tmp=it->first;it--;
                int len=tmp-(it->first)-1,num=it->second;
                ans.emplace_back(len,i-s[num]),s[num]=s[x]=i;
            }
            st.emplace(t[x]-l[x],x);
        }
    }
    sort(ans.begin(),ans.end());
    for(int i=(int)ans.size()-2;i>=0;i--)  ans[i].second+=ans[i+1].second;
    for(int i=1,x;i<=q;i++){
        cin>>x;
        pair<int,int> tmp=make_pair(x,0ll);
        int it=lower_bound(ans.begin(),ans.end(),tmp)-ans.begin();
        cout<<ans[it].second<<(i==q?"\n":" ");
    }
}
```
::::
