~~赛时脑抽了没去想贪心~~

## 题目大意

给定 $n$ 个纪念品和 $m$ 张优惠券，第 $i$ 个纪念品价格为 $a_i$ ，第 $j$ 张优惠券价格为 $b_j$ ， 使用第 $j$ 张优惠券可以使下一个物品（包括纪念品和优惠券）价格变为 $\max(0,x-c_j)$ ，求购买所有纪念品的最小花费。

## 思路

一个显然的贪心思路是，将当前折扣最大的优惠券用在价格最大的物品上。分两种情况证明：

1. $x_i-c_j \ge 0 :$ 此时该优惠券全部利用，无亏损，现在买不会更差；
2. $x_i-c_j < 0 :$ 由于当前 $x_i$ 是剩余商品中最大的，所以后面的任意 $x_u-c_j \le x_i-c_j$，故现在买最优；

当然，对于买后不优的优惠券我们是肯定不要的。所以增加一个判断：若 $\max(x_i-c_j,0)+b_j \ge x_i$ 直接跳过该优惠券。

这样我们就可以建两个大根堆，分别维护当前价格最大的物品与折扣最大的优惠券，按上述贪心思路计算即可。

此时你会发现过不了样例，因为题目是允许优惠券优惠优惠券的 ~~禁止套娃~~ 。这个也很好处理，生效后的优惠券等价于必须购买的纪念品，直接把它加入纪念品堆处理即可。

最后统计答案。记 `cnt` 为最终花费，对于每个优惠的商品，把 `cnt` 加上 $\max(x_i-c_j,0)$ ，并将 $b_j$ 加入纪念品堆；在处理完所有优惠券后，剩下的商品必须原价购买，直接全部统计 `cnt+=x` 即可。

（因为优惠券不会动态添加，代码中直接排序并使用了一个指针 `j` 代替大根堆维护优惠券）

`code:`
```
#include<bits/stdc++.h>
#define endl '\n'
#define fi first
#define se second
#define lowbit(x) (x&(-x))
#define int long long
#define pb push_back
#define vi vector<int>
using namespace std;
typedef pair<int,int> PII;
typedef long long ll;
const int N=5e5+10;
int a[N];
PII b[N];
bool cmp2(PII a,PII b){
    return a.se>b.se;
}
signed main(){
    ios::sync_with_stdio(false);
    cin.tie(nullptr);cout.tie(nullptr);
	int t;cin>>t;
    while(t--){
        int cnt=0;
        int n,m;cin>>n>>m;
        priority_queue<int> q;
        for(int i=1;i<=n;i++){
            cin>>a[i];
            q.push(a[i]);
        }
        for(int i=1;i<=m;i++) cin>>b[i].fi;
        for(int i=1;i<=m;i++) cin>>b[i].se;
        sort(b+1,b+1+m,cmp2);
        int j=1;
        while(q.size()&&j<=m){
            int x=q.top();
            if(max(x-b[j].se,0ll)+b[j].fi<x){
                cnt+=max(x-b[j].se,0ll);
                q.pop();
                q.push(b[j].fi);
            }
            j++;
        }
        while(q.size()){
            int x=q.top();q.pop();
            cnt+=x;
        }
        cout<<cnt<<'\n';
    }
    return 0;
}
```
