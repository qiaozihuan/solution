贪心超好题。\
首先如果没有能力，优先按 $a_i$ 排序，然后按照 $b_i$ 排序即可。\
考虑第一种情况。如果我们的 $\max (a_i,b_i)$ 比我们的 $\max (a_{j},b_{j})$ 大，有两种情况。

1. 如果 $a_{i} < b_{j}$，则少打一场。
2. 如果 $b_{i} < a_{j}$，场数不变。

这道贪心就好了。

```cpp
#include <bits/stdc++.h>
#define int long long
using namespace std;
long long n,i,ans,x;struct no{int x,y;}a[1000010];
bool cmp(no q,no h){
    return max(q.x,q.y)<max(h.x,h.y)||max(q.x,q.y)==max(h.x,h.y)&&q.x<h.x||
        max(q.x,q.Ay)==max(h.x,h.y)&&q.x==h.x&&q.y<h.y;
}
signed main(){
    cin>>n;
    for(i=1;i<=n;i++) cin>>a[i].x>>a[i].y;
    sort(a+1,a+n+1,cmp);
    for(i=1;i<=n;i++)
        if(x<=a[i].x) ans++,x=max(x,a[i].y);
    cout<<ans;
}
```
