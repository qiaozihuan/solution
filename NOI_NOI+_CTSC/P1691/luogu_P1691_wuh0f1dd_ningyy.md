## 题意
有 $n$ 条带权线段，求一条直线可以穿过的线段的权值和的最大值。

## 思路
考虑最优的直线一定会经过线段的端点，否则不优。

那么可以 $O(n^2)$ 枚举直线（两点确定一条直线），考虑如何计算一条直线经过的线段的权值和，把线段从两点式改为点斜式，枚举一个端点，那么此时能经过某一条线段的直线的斜率是在一个确定的范围内的，将线段左右端点带进去即可求出斜率的范围，最后按斜率排序扫描线即可，在左端点的斜率加上贡献，右端点的斜率减去贡献即可。

注意一下实现的细节，要先加后减，可以在放减的线段时加上一个 eps。

## 代码
```cpp
#include <bits/stdc++.h>
#define pb emplace_back
using namespace std;
const int N=2e3+10;
int n,l[N],r[N],y[N];
#define k(x1,y1,x2,y2) ((long double)1.0*((x2)-(x1))/((y2)-(y1)))
vector <pair <long double,int>> v;
int solve(int x0,int y0){
    v.clear();
    for(int i=1;i<=n;i++){
        if(y[i]==y0) continue;
        long double k1=k(x0,y0,l[i],y[i]),k2=k(x0,y0,r[i],y[i]);
        if(k1>k2) swap(k1,k2);
        v.pb(k1,r[i]-l[i]);
        v.pb(k2+1e-6,l[i]-r[i]);
    }
    sort(v.begin(),v.end());
    int ans=0,sum=0;
    for(auto [k,x]:v){
        sum+=x;
        ans=max(ans,sum);
    }
    return ans;
}
signed main(){
    ios::sync_with_stdio(0);
    cin.tie(0), cout.tie(0);
    cin>>n;
    for(int i=1;i<=n;i++){
        cin>>l[i]>>r[i]>>y[i];
        if(l[i]>r[i]) swap(l[i],r[i]);
    }
    int ans=0;
    for(int i=1;i<=n;i++)
        ans=max(ans,max(solve(l[i],y[i]),solve(r[i],y[i]))+r[i]-l[i]);
    cout<<ans;
    return 0;
}

```
