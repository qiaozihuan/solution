这道题要想到两个点的交线是否经过中心那个圆的充要条件就是这两个点对这个圆的两条切线所截的小边的弧是否相交，如果相交，就符合题意；如果不相交，说明两点的交线经过中间那个圆。

显然这玩意没有切线情况（见题意），所以不考虑边界情况。

如何证明呢？这里提供感性的不严谨证明，因为我们观察到两个点，如果它们可以自由活动，那么它们对应到圆的切线一定是连续的，我们固定一个点，这个点和圆构成了两条切线，显然包含圆的那部分天王老子来力，在那里放点，它都是必然和圆相交，因为直线到原点的距离同时根据逆时针和顺时针根据固定的点从原点的直线根据固定的点旋转同时增加的。又因为它们是连续的，我们又观察到两点相切圆的时候，这两个点的到原点的切线必然有一条会重合，此时它们的对应的弧线刚好相交，也就是说，我们完全可以大胆猜测弧线刚好相交一丢丢的时候，就是是否经过圆的边际条件。

至于是否在恰当的地方严格单调就交给我们严格智慧的大数学家来解决吧。

三步走，一步走建系。考虑按照经典的正弦函数的起点作为标准的原点（？这里特别说明就是平面指标坐标系的横轴的正方向），用弧度制为单位，逆时针为角度递增方向建系。

二步走排序。因此所有的弧度都可以被这个平面直角坐标系的两个距离横轴正半轴的角度来表示，考虑更小的弧度制的角度作为基本判断依据从小到大排序。

三步走二分查找。查询当前弧度前面要到第几个弧度才能不相交，由于之前已经排好序了，直接把从当前位置的索引和对应刚好大于当前弧度的另一个更大的角的弧度的更小角的索引相减的差加到答案就行了。注意不包括大于这个弧度本身的情况，故减一。

考虑弧度的更大的角大于一整圈的情况，我们直接特判，直接假设它分为了两部分，一部分更大要在一圈前找，一部分更大大到大于一圈了我们直接给它减去一圈，重复计算就行了。

难度不大，作为紫题比较水。


```cpp
#include <bits/stdc++.h>
using namespace  std;
typedef long long ll;
void p3091(){
    ll n,r;
    cin>>n>>r;
    vector<pair<double,double>> ns(n);
    for (int i = 0; i < n; i++) {
        double a, b;
        cin >> a >> b;
        double d = sqrt(a*a + b*b);
        double y = acos((double)r / d);
        double x = atan2(b, a);
        if(x < 0) x += 2 * M_PI;
        double L = x - y, R_angle = x + y;
        if(L < 0){
            L += 2 * M_PI;
            R_angle += 2 * M_PI;
        }
        ns[i] = {L, R_angle};
    }
    sort(ns.begin(),ns.end(),[](const pair<double,double>& a , const pair<double,double>& b){
        if(a.first!=b.first)return a.first<b.first;
        return a.second<b.second;
    });
    ll ans=0;
    for (int i = 0; i < n; i++) {
        auto it = upper_bound(ns.begin() + i + 1, ns.end(), ns[i].second,
                              [](double value, const pair<double,double>& p) {
                                  return value < p.first;
                              });
        ans += (it - (ns.begin() + i + 1));

        if(ns[i].second > 2 * M_PI){
            double limit = ns[i].second - 2 * M_PI;
            auto it2 = upper_bound(ns.begin(), ns.end(), limit,
                                   [](double value, const pair<double,double>& p) {
                                       return value < p.first;
                                   });
            ans += (it2 - ns.begin());
        }
    }
    cout<<ans;
}
int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);
    cout.tie(nullptr);
    p3091();
    return 0;
}

```
