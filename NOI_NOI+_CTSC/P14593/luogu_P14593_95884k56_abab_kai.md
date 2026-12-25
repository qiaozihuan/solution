## [PROBLEM](https://www.luogu.com.cn/problem/P14593)

## 题目大意
题目描述已经很清楚了。

## 解题思路
先用某种升序排序，然后按排完的顺序依次进行下去，求出它最多可以进行多少场比赛。

那么如何排序呢？分为三点讨论

- 因为猫猫虫会选择大于其能力值，并且重置能力值，所以我们优先考虑两者都比较小的一个，即 $\max(a_{i},b_{i}) < \max(a_{j},b_{j})$。
- 若 $\max(a_{i},b_{i}) = \max(a_{j},b_{j})$，则考虑优先解决难度小的题，即 $a_{i} < a_{j}$.
- 若两者都相等，那么按隐藏分从小到大，即 $b_{i} < b_{j}$。

## [AC代码](https://www.luogu.com.cn/record/249287066)
```cpp
#include<bits/stdc++.h>
using namespace std;
using ll=long long;

const int N=1e6+10;

struct nd
{
    ll a,b;
}p[N];
ll x;
ll n;
ll as;

bool cmp(nd x,nd y)
{
    if(max(x.a,x.b)!=max(y.a,y.b))return max(x.a,x.b)<max(y.a,y.b);
    else if(x.a!=y.a)return x.a<y.a;
    else return x.b<y.b;
}

int main()
{
    ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);

    cin>>n;
    for(int i=1;i<=n;i++)cin>>p[i].a>>p[i].b;

    sort(p+1,p+1+n,cmp);
    for(int i=1;i<=n;i++)
    {
        if(x<=p[i].a)as++,x=max(x,p[i].b);
    }

    cout<<as;

    return 0;
}
```
