### 大体思路：
一个很简单的结论，假如一张优惠券的参数比价格小，则这张优惠券就是不划算的。

我们阅读题目，发现优惠券是无法叠加的，这意味着，如果使用了一张优惠券，令某个商品降价，但是并没有降到免费，则这个商品剩余的钱一定是得单独付的。所以我们尽量要让这个剩余的钱数小。

为了避免浪费以及便于操作，我们可以将优惠券按参数从大到小排序，而商品也得从大到小有序。

我们考虑到一个新的问题，如果一张优惠券参数很大，但是价格比目前价格最高的商品还高，则这张优惠券也是划不来的。

有可能会出现这样的情况，当前优惠券参数大于商品价格，但是有一张更便宜并且依旧可以让商品价格降为 $0$ 的优惠券，此时，我们可以先用便宜的一张优惠券买贵的，然后再用贵的买商品，这与直接用便宜的直接买商品一样，并且，由于我们每次都是使用最高价格的商品，所以这贵的一张用在最贵的商品相比用在便宜的商品是不劣的。

我们通过上面的例子可以看出，我们其实可以在用完优惠券后，将商品价格改为优惠券价格并计算必须付的费用，总的来说，其实我们可以用优先队列实现这个过程。

### 代码：
```cpp
#include<bits/stdc++.h>
using namespace std;
long long t,n,m,a,ans,x;
struct node{
    long long b,c;
}d[500005];
priority_queue<long long>q;
bool cmp(node x,node y){
    if(x.c==y.c)return x.b<y.b;
    else return x.c>y.c;
}
int main(){
    cin>>t;
    while(t--){
        cin>>n>>m;
        for(int i=1;i<=n;i++){
            cin>>a;
            q.push(a);
        }
        for(int i=1;i<=m;i++){
            cin>>d[i].b;
        }
        for(int i=1;i<=m;i++){
            cin>>d[i].c;
        }
        sort(d+1,d+m+1,cmp);
        ans=0;
        for(int i=1;i<=m;i++){
            if(d[i].b>=d[i].c)continue;
            x=q.top();
            q.pop();
            if(x<d[i].b){
                q.push(x);
            }
            else if(x>d[i].c){
                ans+=x-d[i].c;
                q.push(d[i].b);
            }
            else{
                q.push(d[i].b);
            }
        }
        while(!q.empty()){
            x=q.top();
            q.pop();
            ans+=x;
        }
        cout<<ans<<endl;
    }
    return 0;
}
```
