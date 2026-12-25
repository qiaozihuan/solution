# 题目分析

首先看到求最小的三角形周长，于是我们可以分别枚举 $a,b,c$ 三个点，时间复杂度 $O(n^3)$ 。显然 $n \le 2 \times 10^5$ 不允许我们这样暴力枚举。于是我们考虑优化，我们通过之前的[题](https://www.luogu.com.cn/problem/P1429)想到了方法，于是我们参考之前的方法，将所有点绕着原点旋转一定的角度，然后以 $x$ 坐标为第一关键字，$y$ 坐标为第二关键字排序。然后向后选取一定数量的点，我们尽量让这个数量尽可能的大但不能 `TLE` ，于是我选取了 $40$ 。这样，我们就能~轻松~卡过这一题。至于旋转的角度由自己任选，只要不 `TLE` 就行。

代码如下。

```cpp
#include<bits/stdc++.h>
#define ll long long
using namespace std;
ll n;
struct node{
    double x,y;
}a[200100];
double dis(double x,double y,double xx,double yy){
    return sqrt((x-xx)*(x-xx)+(y-yy)*(y-yy));
}
bool cmp(node a,node b){
    if (a.x==b.x)
        return a.y<b.y;
    return a.x<b.x;
}
int main(){
    srand(time(NULL));
    cin>>n;
    double r=rand()%360+1;
    for (int i=1;i<=n;i++){
        cin>>a[i].x>>a[i].y;
        double xx=a[i].x*cos(r)-a[i].y*sin(r);
        double yy=a[i].y*cos(r)+a[i].x*sin(r);
        a[i].x=xx,a[i].y=yy;
    }
    sort(a+1,a+n+1,cmp);
    double ans=1e18;
    for (ll i=1;i<=n;i++){
        for (ll j=i+1;j<=min(n,i+40);j++){
            for (ll k=j+1;k<=min(n,j+40);k++){
                ans=min(ans,dis(a[i].x,a[i].y,a[j].x,a[j].y)+dis(a[i].x,a[i].y,a[k].x,a[k].y)+dis(a[j].x,a[j].y,a[k].x,a[k].y));
            }
        }
    }
    printf("%.6lf",ans);
}
```
