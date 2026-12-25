~~赛时切了这道题感觉没有多大难度，为什么切这道题的人能这么少呢？~~

# 思路点拨：
考察**贪心**。

很容易把优惠券转化成商品去考虑，也就是说**商品包含优惠券与纪念品**，而对于下一个购买的商品来说，有两种情况可以考虑。

**第一种**：我直接购买这个商品，无需任何优惠券，价格为 $x$。

**第二种**：我拿优惠券去购买这个商品，费用是买优惠券加优惠后的商品价格，即 $b_i+\max(x-c_i,0)$。

如果想评判哪种更好，做比较即可。

很显然对于一个价格比较高的商品要包含一个优惠力度最大的优惠措施，所以按照 $c_i$ 降序排序，确保有一个对应关系。其次对于商品的处理由于其包含优惠券所以对于优惠券来讲也要包含一个同等价比的优惠措施。所以可以用大根堆做处理，因为在添加商品的时候保证降序排列，这样就可以达到一一对应的关系。

# ACCode：
```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int N = 5*1e5;
int n,m;
int a[N],b[N],c[N];
int t;
bool cmp(pair<int,int > x,pair<int,int > y){
    return x.first>y.first;
}// 写一个 cmp 保证降序排列，由于优惠券里面包含买的价格和优惠的价格，所以使用 pair 来绑定
signed main(){
    ios::sync_with_stdio(0);
    cin.tie(0);
    cin>>t;
    while(t--){
        priority_queue<int > pq;
        int ans=0;
        cin>>n>>m;
        for(int i=1;i<=n;i++){
            cin>>a[i];
            pq.push(a[i]);
        }
        for(int i=1;i<=m;i++){
            cin>>b[i];
        }
        for(int i=1;i<=m;i++){
            cin>>c[i];
        }
        vector<pair<int,int > > vec;
        for(int i=1;i<=m;i++){
            if(b[i]<c[i]){
                vec.push_back({c[i],b[i]});
            }else continue;// 如果买的都比优惠的多，那买它就没有什么过多的意义
        }
        sort(vec.begin(),vec.end(),cmp);// 降序排序
        for(int i=0;i<vec.size();i++){
            int bb=vec[i].second,cc=vec[i].first;
            int x=pq.top();// 每次取出当前对中的最大值
            if(bb+max(x-cc,0LL)>=x){// 保证使用一个优惠力度大的去匹配当前最大值，大于等于了当前物品价格那么买还不如不买
                continue;
            }
            ans+=max(x-cc,0LL);// 划算了就加上
            pq.pop();
            pq.push(bb);// 把优惠券当作商品去加入
        }
        while(!pq.empty()){
            ans+=pq.top();// 剩余商品无法在优惠，全部计入
            pq.pop();
        }
        cout<<ans<<endl;
    }

    return 0;
}
```
