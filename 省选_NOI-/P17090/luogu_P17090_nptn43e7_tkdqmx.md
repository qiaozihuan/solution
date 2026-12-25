不难发现能作为队首的一定是区间中的前缀唯一最大值（以后简称前缀最大值），而对于每个数，它能作为前缀最大值的区间需要满足 $l$ 大于等于某个特定值，通过单调栈可以简单地得到这个值。

由此不难想到可以通过扫描线动态增减序列中的数来把队首的情况去掉，接下来只需要考虑在队尾弹出的情况即可，注意最终答案需要加上最后留在队首的这一个数。

只考虑队尾，发现每次操作完后当前的数不管有没有弹出之前的队尾，它都会成为新的队尾，所以只需要考虑它能否被后一个数弹出，而不会被弹出当且仅当大于等于后一个数。

最终我们需要实现的程序显而易见：离线扫描线，并对当前 $l$ 维护不会出现在队首的数中哪些不会被弹出。具体实现考虑使用一个 `set` 来维护当前有哪些下标的数不会出现在队首，这样方便增减数的时候得到它的前后是哪两个数，再用一个数据结构维护哪些下标的数能被留下，增减的时候直接对应位置单点修改，查询时区间求和即可，使用树状数组实现应当较为简单。

::::info[时间复杂度 $O(n\log n+q\log n)$，点此查看代码]
```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
const int N=500005;
set<int> se;
stack<int> st;
vector<int> e[N];
int n,q,a[N],ans[N];
vector<pair<int,int>> v[N];
struct BIT{
    int tr[N];
    void update(int x,int y){while(x<=n)  tr[x]+=y,x+=x&-x;}
    int query(int x,int res=0){while(x)  res+=tr[x],x-=x&-x;return res;}
}bit1,bit2;
signed main(){
    ios::sync_with_stdio(false),cin.tie(nullptr),cout.tie(nullptr);
    cin>>n>>q;
    for(int i=1;i<=n;i++)  cin>>a[i];
    for(int i=1,l,r;i<=q;i++)  cin>>l>>r,v[l].emplace_back(r,i);
    for(int i=1;i<=n;i++){
        while(!st.empty()&&a[st.top()]<a[i])  st.pop();
        e[st.empty()?1:st.top()+1].push_back(i),st.push(i);
    }
    for(int i=1;i<=n;i++)  se.insert(i),bit2.update(i,1);
    for(int i=1;i<=n;i++)  bit1.update(i,i>1&&a[i-1]>=a[i]);
    for(int i=1;i<=n;i++){
        for(auto x:e[i]){
            auto it=se.lower_bound(x),it1=it,it2=it;
            if(se.size()==1);
            else if(it==se.begin())
                it1++,bit1.update(*it1,-(a[*it]>=a[*it1]));
            else if(++it2==se.end())
                it1--,bit1.update(*it,-(a[*it1]>=a[*it]));
            else{
                it1--,bit1.update(*it,-(a[*it1]>=a[*it]));
                bit1.update(*it2,(a[*it1]>=a[*it2])-(a[*it]>=a[*it2]));
            }
            bit2.update(*it,-1),se.erase(it);
        }
        for(auto [x,num]:v[i])  ans[num]=bit1.query(x)+bool(bit2.query(x));
    }
    for(int i=1;i<=q;i++)  cout<<ans[i]+1<<"\n";
}
```
::::
